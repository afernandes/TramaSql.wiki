O núcleo funciona sem contêiner. Instale o pacote opcional em um host que use `Microsoft.Extensions.DependencyInjection`. A configuração por chave permite escolher o banco sem expor a string de conexão ao repositório.

## Duas sessões independentes

No [aplicativo de console](https://github.com/afernandes/TramaSql/wiki/Primeira-consulta), instale os pacotes abaixo. Em um host ASP.NET Core, o contêiner já está disponível.

```sh
dotnet add package TramaSql.DependencyInjection --version 2.0.0-preview.7
dotnet add package Microsoft.Extensions.DependencyInjection --version 10.0.0
```

Substitua `Program.cs` pelo exemplo. As duas conexões em memória representam bancos independentes. Em produção, leia as strings da configuração do host e crie a conexão do driver correspondente em cada registro.

```csharp
using Microsoft.Data.Sqlite;
using Microsoft.Extensions.DependencyInjection;
using TramaSql;

var servicos = new ServiceCollection();
servicos.AddTramaSql(
    _ => new SqliteConnection("Data Source=:memory:"),
    _ => new SessionOptions { StrictMapping = true });
servicos.AddKeyedTramaSql("auditoria",
    _ => new SqliteConnection("Data Source=:memory:"));

await using var provedor = servicos.BuildServiceProvider(validateScopes: true);
await using var escopo = provedor.CreateAsyncScope();
var sp = escopo.ServiceProvider;
var principal = sp.GetRequiredService<ITramaSqlConnection>();
var auditoria = sp.GetRequiredKeyedService<ITramaSqlConnection>("auditoria");

await principal.ExecuteAsync(Sql.Text("CREATE TABLE marcador (id INTEGER)"));
var tabelas = await auditoria.QuerySingleAsync<long>(
    Sql.Text("SELECT COUNT(*) FROM sqlite_master WHERE name = 'marcador'"));
Console.WriteLine(tabelas);
```

A saída é `0`. A tabela criada na sessão padrão não existe na outra conexão. No ASP.NET Core, registre no `builder.Services` e injete no construtor. Para selecionar o segundo banco, use `[FromKeyedServices("auditoria")] ITramaSqlConnection`. Deixe o host construir o provedor.

## Ciclo de vida e substituição

- O registro é por escopo. Para compartilhar uma transação, todos os participantes precisam da mesma sessão.
- A função de criação deve devolver uma **nova conexão**. Um data source com pool pode ser compartilhado.
- Para operações independentes, injete `ITramaSqlConnectionFactory` e use `await using var sessao = factory.CreateSession();`. Cada sessão tem sua própria transação.
- Não retenha uma sessão de escopo em singleton nem use a mesma instância em operações simultâneas.
- Uma implementação substituta pode oferecer `IMultipleResultSession` para múltiplos conjuntos e, na prévia 8, `IWriteSession` para escritas mapeadas.

[Guia de registros, substituição e testes](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/injecao-de-dependencias.md)
