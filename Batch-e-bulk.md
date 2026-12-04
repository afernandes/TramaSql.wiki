**Prévia 8 pelo código-fonte.** `ExecuteMany` já existe na prévia 7. `ExecuteBatch` e as operações `Bulk` exigem a revisão de desenvolvimento desta Wiki.

## Preparar um aplicativo separado

Execute em uma pasta vazia com Git e SDK .NET 10. O exemplo referencia a revisão documentada. Não adicione o pacote TramaSql da prévia 7 ao mesmo aplicativo.

```sh
git clone https://github.com/afernandes/TramaSql.git
git -C TramaSql checkout --detach 02f9a7f02f165bc8acb7a3aae052a9228088c479
dotnet new console -n Importador -f net10.0
cd Importador
dotnet add reference ../TramaSql/src/TramaSql/TramaSql.csproj
dotnet add package Microsoft.Data.Sqlite --version 10.0.14
```

## Qual operação escolher?

| API | Entrada e uso |
|---|---|
| `ExecuteMany` | Um SQL por item, em ordem. Aceita parâmetros de saída. Use transação explícita para atomicidade. |
| `ExecuteBatch` | SQL com itens ou vários comandos `Sql` com parâmetros de entrada. |
| `BulkInsert` | Insere os campos mapeados. Pode usar uma carga nativa configurada. |
| `BulkUpdate` e `BulkDelete` | Localizam pela chave única. `Match` pode testar uma versão ou outra condição. |
| `Upsert` e `BulkUpsert` | Inserem ou atualizam pela chave. Veja o [exemplo com transação externa](https://github.com/afernandes/TramaSql/wiki/UPSERT). |

Todas têm versões `Async`. Os métodos bulk assíncronos aceitam `IEnumerable<T>` e `IAsyncEnumerable<T>`. O batch de comandos também aceita `IAsyncEnumerable<Sql>`.

## Importar e conferir o resultado

Substitua `Program.cs` e execute `dotnet run`.

```csharp
using Microsoft.Data.Sqlite;
using TramaSql;

await using var db = new TramaSqlConnection(new SqliteConnection("Data Source=:memory:"));
await db.ExecuteAsync("CREATE TABLE produto (id INTEGER PRIMARY KEY, nome TEXT NOT NULL)");
var mapa = BulkMap.For<Produto>().Table("produto")
    .Key(p => p.Id, "id")
    .Column(p => p.Nome, "nome");

Produto[] entrada = [new(1, "Café"), new(2, "Chá")];
var carga = await db.BulkInsertAsync(mapa, entrada, new WriteOptions { BatchSize = 100 });
Console.WriteLine(carga.Submitted);

Sql[] comandos = [
    Sql.Text("UPDATE produto SET nome = @Nome WHERE id = @Id", new { Nome = "Mate", Id = 2 }),
    Sql.Text("DELETE FROM produto WHERE id = @Id", new { Id = 1 })
];
await db.ExecuteBatchAsync(comandos, new WriteOptions { RequireOneRow = true });
Console.WriteLine(await db.QuerySingleAsync<string>(Sql.Text("SELECT nome FROM produto")));

record Produto(long Id, string Nome);
```

A saída é `2` e `Mate`. A carga e o batch são duas chamadas atômicas independentes. Abra uma transação se ambas precisarem ser confirmadas juntas. DDL com commit implícito e tabelas não transacionais podem invalidar essa garantia.

## Controlar a execução

- `Auto` pode escolher carga nativa para INSERT, `DbBatch` quando disponível ou comandos sequenciais. `Staged` exige escolha explícita. Uma estratégia explícita incompatível falha.
- `BatchSize` limita itens por bloco. `ParameterLimit` e `PayloadLimit` limitam parâmetros e volume. Um bloco pode ser menor do que o tamanho solicitado.
- `RequireOneRow` exige contagem conhecida de exatamente uma linha por item. Zero, múltiplas linhas ou contagem desconhecida geram `DBConcurrencyException`.
- `WriteResult` informa `Strategy`, `Submitted`, `Batches` e `Affected`. A contagem afetada pode ser nula. `Batches` conta blocos de dados, não viagens ao servidor.
- `ValidateSchema` confere os nomes projetados. Tipos, tamanhos, restrições e regras de negócio continuam sujeitos ao banco.

[Adaptadores por provedor](https://github.com/afernandes/TramaSql/wiki/Bancos-e-provedores) · [Opções e contratos completos](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/escritas.md)
