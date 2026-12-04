Crie um catálogo em memória, grave dois produtos e leia um deles como record. Você precisa do SDK .NET 10 e de acesso ao NuGet. O exemplo usa o núcleo publicado e o driver SQLite.

## 1. Crie o aplicativo

```sh
dotnet new console -n Catalogo -f net10.0
cd Catalogo
dotnet add package TramaSql --version 2.0.0-preview.7
dotnet add package Microsoft.Data.Sqlite --version 10.0.14
```

## 2. Substitua o conteúdo de Program.cs

```csharp
using Microsoft.Data.Sqlite;
using TramaSql;

await using var db = new TramaSqlConnection(new SqliteConnection("Data Source=:memory:"));

await db.ExecuteAsync("CREATE TABLE produto (id INTEGER PRIMARY KEY, nome TEXT NOT NULL)");
Produto[] produtos = [new(1, "Café"), new(2, "Chá")];
await db.ExecuteManyAsync("INSERT INTO produto (id, nome) VALUES (@Id, @Nome)", produtos);

long codigo = 2;
var sql = Sql.Interpolated($"SELECT id, nome FROM produto WHERE id = {codigo}");
var produto = await db.QuerySingleAsync<Produto>(sql, new QueryOptions { StrictMapping = true });
Console.WriteLine($"{produto.Id} — {produto.Nome}");

record Produto(long Id, string Nome);
```

## 3. Confira o resultado

Execute `dotnet run`. A saída esperada é **2 — Chá**. O banco deixa de existir ao fechar a conexão. Cada execução começa com uma tabela vazia.

- `Sql.Interpolated` transforma o valor de `codigo` em parâmetro.
- `QuerySingleAsync` exige exatamente uma linha. Troque `codigo` por `3` para testar a ausência.
- `StrictMapping` exige uma projeção compatível com `Produto`. Retire `nome` do `SELECT` para testar o contrato.

Os próximos guias reutilizam este catálogo. Insira os trechos antes da declaração de `record Produto`. Execute cada experiência a partir do exemplo original.

[Escolher o método de consulta](https://github.com/afernandes/TramaSql/wiki/Consultas-e-par%C3%A2metros) · [Usar outro banco](https://github.com/afernandes/TramaSql/wiki/Bancos-e-provedores) · [Exemplo completo no repositório](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/samples/Playground/Program.cs)
