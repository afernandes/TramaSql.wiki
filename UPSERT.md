**Prévia 8 pelo código-fonte.** Prepare o [aplicativo Importador](https://github.com/afernandes/TramaSql/wiki/Batch-e-bulk). Use `Upsert` para um registro ou `BulkUpsert` para uma sequência. Existe uma versão `Async` de cada método.

## Sincronizar estoque por loja e produto

A mesma mercadoria pode existir em lojas diferentes. Declare a chave composta tanto na tabela quanto no mapa. Substitua `Program.cs` pelo exemplo e execute `dotnet run`.

```csharp
using Microsoft.Data.Sqlite;
using TramaSql;

await using var conexao = new SqliteConnection("Data Source=:memory:");
await conexao.OpenAsync();
await using var tx = await conexao.BeginTransactionAsync();
await using var db = TramaSqlConnection.FromTransaction(conexao, tx);

await db.ExecuteAsync("""
    CREATE TABLE estoque (
        loja INTEGER NOT NULL, produto INTEGER NOT NULL,
        origem TEXT NOT NULL, unidades INTEGER NOT NULL,
        PRIMARY KEY (loja, produto)
    )
    """);
var mapa = BulkMap.For<Saldo>().Table("estoque")
    .Key(x => x.Loja, "loja")
    .Key(x => x.Produto, "produto")
    .InsertOnly(x => x.Origem, "origem")
    .Column(x => x.Unidades, "unidades");

await db.UpsertAsync(mapa, new Saldo(1, 42, "abertura", 10));
Saldo[] saldos = [new(1, 42, "inventário", 8), new(2, 42, "inventário", 3)];
await db.BulkUpsertAsync(mapa, saldos);

var linhas = await db.QueryAsync<Saldo>(
    Sql.Text("SELECT loja, produto, origem, unidades FROM estoque ORDER BY loja"));
await tx.CommitAsync();
foreach (var linha in linhas)
    Console.WriteLine($"{linha.Loja} | {linha.Origem} | {linha.Unidades}");

record Saldo(int Loja, int Produto, string Origem, int Unidades);
```

```text
1 | abertura | 8
2 | inventário | 3
```

`InsertOnly` preservou a origem da loja 1. `Column` atualizou a quantidade. A operação exige chave não nula e ao menos uma coluna mutável. Para obter valores gerados em SQL Server, PostgreSQL e SQLite compatível, use o novo mapa devolvido por `mapa.Returning("coluna")` e leia `ReturnedKeys` na ordem da entrada. Isso usa execução individual. `Affected` não distingue inserção de atualização.

## O que acontece se o índice mudar?

| Banco | UPSERT individual padrão |
|---|---|
| SQL Server | Verifica o índice único ativo, completo e correspondente antes do `MERGE WITH (HOLDLOCK)`. Rejeita uma chave incompatível antes de gravar. |
| PostgreSQL | `ON CONFLICT` exige chave compatível. Em transação vinculada, um savepoint interno permite reverter a chamada rejeitada e preservar operações anteriores. |
| SQLite | O comando reutilizado depende da validação de `ON CONFLICT` pelo banco, inclusive após mudança de esquema. |

O caminho padrão dispensa Change Tracking. O contrato cobre alterações **entre chamadas**. No SQL Server, evite DDL concorrente entre a checagem e a escrita. Uma desconexão pode impedir a recuperação da transação ou deixar o resultado do commit desconhecido.

## Chaves repetidas no lote

Em `Auto`, as ocorrências são processadas em ordem. A última atualização prevalece nas colunas mutáveis. Em SQL Server e PostgreSQL, `new WriteOptions { Strategy = WriteStrategy.Staged }` carrega uma tabela temporária e rejeita duplicatas antes de alterar o destino, inclusive entre blocos. Verifique permissões, espaço e o comportamento de gatilhos com operações em conjunto.

[Desempenho por banco e modo](https://github.com/afernandes/TramaSql/wiki/Desempenho) · [Testes de mudança de índice e transações](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/tests/TramaSql.Tests/Writes)
