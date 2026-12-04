Uma sessão coordena a conexão, os comandos e a transação ativa. Use uma sessão por fluxo de execução e conclua a leitura antes de iniciar outro comando.

## Quem descarta o quê?

| Construção | Responsabilidade |
|---|---|
| `new TramaSqlConnection(conexao)` | A sessão assume a conexão e a descarta. |
| `new TramaSqlConnection(conexao, dialect: null, leaveOpen: true)` | A conexão pertence ao chamador. Se já estava aberta, permanece aberta. Se a sessão precisou abri-la, ela a fecha ao sair. |
| `TramaSqlConnection.FromTransaction(conexao, transacao)` | A conexão precisa estar aberta e associada à transação. O chamador confirma ou reverte e descarta ambas. |
| Sessão injetada pelo contêiner | O escopo a descarta. A aplicação descarta as sessões que criar pela fábrica. |

## Experimentar um rollback

No [catálogo SQLite](https://github.com/afernandes/TramaSql/wiki/Primeira-consulta), insira o trecho antes do record. A transação criada pela sessão é associada automaticamente aos comandos seguintes.

```csharp
await using (var tx = await db.BeginTransactionAsync())
{
    await db.ExecuteAsync(Sql.Text("DELETE FROM produto WHERE id = @Id", new { Id = 1L }));
    await tx.RollbackAsync();
}
Console.WriteLine(await db.QuerySingleAsync<long>(Sql.Text("SELECT COUNT(*) FROM produto")));
```

A contagem continua em `2`. Use `CommitAsync` apenas quando todas as etapas tiverem terminado com sucesso.

## Entrar em uma transação da aplicação

O trecho abaixo é independente do catálogo. Pode ser usado em um aplicativo que já executa ADO.NET ou Dapper.

```csharp
using Microsoft.Data.Sqlite;
using TramaSql;

await using var conexao = new SqliteConnection("Data Source=:memory:");
await conexao.OpenAsync();
await using var transacao = await conexao.BeginTransactionAsync();
await using (var sessao = TramaSqlConnection.FromTransaction(conexao, transacao))
{
    await sessao.ExecuteAsync("CREATE TABLE evento (id INTEGER PRIMARY KEY)");
    await sessao.ExecuteManyAsync("INSERT INTO evento VALUES (@Id)",
        new[] { new { Id = 1 }, new { Id = 2 } });
}
await transacao.CommitAsync();
```

O descarte da sessão emprestada deixa a transação pendente. Em `ExecuteMany` sem transação, uma falha pode deixar itens anteriores já gravados. Se a conexão cair durante o commit, confira o estado persistido antes de repetir a operação.

[Transações com UPSERT](https://github.com/afernandes/TramaSql/wiki/UPSERT) · [Sessões independentes com DI](https://github.com/afernandes/TramaSql/wiki/DI-e-m%C3%BAltiplos-bancos)
