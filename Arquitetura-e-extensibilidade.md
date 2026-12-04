Você pode distribuir um adaptador em outra DLL. A aplicação escolhe o dialeto e as opções quando cria a sessão. Duas sessões do mesmo driver podem ter políticas diferentes.

## Caminho de uma consulta

```mermaid
flowchart TD
    A["Aplicação e SQL"] --> B["ITramaSqlConnection"]
    B --> C["Dialeto e parâmetros"]
    C --> D["DbCommand e transação"]
    D --> E["DbDataReader"]
    E --> F["Projeção e conversores"]
    F --> G["DTO, escalar ou streaming"]
```

## Qual contrato implementar?

| Necessidade | Ponto de extensão |
|---|---|
| Alterar marcadores, nomes de parâmetros ou SQL de lista vazia | `ISqlDialect` ou uma subclasse de `GenericDialect` |
| Recuperar identidade no mesmo lote | `IIdentityDialect`, se o banco permitir |
| Criar parâmetro específico do driver | `IProviderParameterFactory` em `SessionOptions.ParameterFactory` |
| Reconhecer se a transação ainda está ativa | `ITransactionStateInspector` |
| Ajustar propriedades do comando após vincular os parâmetros | `SessionOptions.ConfigureCommand` |
| Converter um tipo de domínio em ambas as direções | `TypeConverters.Empty.With<T>` por sessão |
| Gerar SQL mapeado ou implementar carga nativa na prévia 8 | `IMappedWriteDialect` ou `IBulkInsertProvider` |

## Experimento com um dialeto externo

O SQLite aceita marcadores com dois-pontos. No [projeto de console](https://github.com/afernandes/TramaSql/wiki/Primeira-consulta), adicione `ColonDialect.cs`. A mesma classe pode morar em um projeto de biblioteca que referencia TramaSql.

```csharp
using TramaSql;

public sealed class ColonDialect : GenericDialect
{
    public override string ParameterPrefix => ":";
    public override string EmptySetSql => "(SELECT 1 WHERE 0)";
}
```

Substitua `Program.cs` pelo exemplo. Ele usa o dialeto e um conversor de domínio sem configuração global.

```csharp
using Microsoft.Data.Sqlite;
using TramaSql;

var conversores = TypeConverters.Empty.With<ProdutoId>(
    valor => new ProdutoId(Convert.ToInt64(valor)),
    id => id.Valor);

await using var sessao = new TramaSqlConnection(
    new SqliteConnection("Data Source=:memory:"), new ColonDialect(), leaveOpen: false)
{
    Options = new SessionOptions { Converters = conversores }
};

var codigo = new ProdutoId(42);
var sql = Sql.Interpolated($"SELECT {codigo} WHERE {1} NOT IN {Sql.List(Array.Empty<int>())}");
var resposta = await sessao.QuerySingleAsync<ProdutoId>(sql);
Console.WriteLine(resposta.Valor);

readonly record struct ProdutoId(long Valor);
```

A saída é `42`. O dialeto afeta o SQL gerado. Marcadores escritos em `Sql.Text` continuam sob responsabilidade da aplicação. Para tipos nativos como `jsonb`, veja o [adaptador PostgreSQL em projeto separado](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/samples/PostgreSql/Adapter).

## Validar um novo provedor

1. Teste ordem e nomes dos parâmetros, `NULL`, listas vazias e cheias e descarte antecipado do leitor.
2. Confirme a reutilização da sessão depois de commit, rollback, falha e cancelamento.
3. Em escrita mapeada, `BuildWrite` devolve um `MappedStatement` com SQL, consulta vazia de esquema e verificação de chave. Omita `KeyProbe` apenas se a própria instrução garantir a unicidade. Quando presente, devolva ao menos uma linha para chave válida.
4. Teste o pacote a partir de um aplicativo externo. Verifique o tipo recebido pelo servidor e a falha após mudança de índice.

[Contratos de provedores](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/adaptadores-de-provedor.md) · [Código de escrita](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/src/TramaSql/Writes)
