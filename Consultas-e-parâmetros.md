Escolha o método pelo número de linhas que o seu código aceita. Essa decisão é independente do [contrato das colunas](https://github.com/afernandes/TramaSql/wiki/Mapeamento-estrito).

| Operação | Nenhuma linha | Uma | Duas ou mais |
|---|---|---|---|
| `Query<T>` | Lista vazia | Lista | Lista |
| `QueryFirst<T>` | Erro | Item | Primeiro |
| `QueryFirstOrDefault<T>` | `default(T)` | Item | Primeiro |
| `QuerySingle<T>` | Erro | Item | Erro |
| `QuerySingleOrDefault<T>` | `default(T)` | Item | Erro |

Há variantes assíncronas. Use `ORDER BY` quando a ordem importar. Para um escalar, a leitura usa a primeira coluna. Escolha `long?` para distinguir ausência de zero.

## Compor um filtro opcional

Acrescente ao [catálogo do início rápido](https://github.com/afernandes/TramaSql/wiki/Primeira-consulta) antes do record.

```csharp
long[] ids = [1, 2];
string? busca = "Chá";
var filtro = Sql.Interpolated($"id IN {Sql.List(ids)}");
if (busca is not null)
    filtro = Sql.Interpolated($"{filtro} AND nome = {busca}");

var consulta = Sql.Interpolated($"SELECT id, nome FROM produto WHERE {filtro} ORDER BY id");
foreach (var item in await db.QueryAsync<Produto>(consulta))
    Console.WriteLine(item.Nome);
```

Com `busca = null`, a consulta devolve ambos os nomes. Com `ids = []`, não devolve nenhum. `Sql.List` acrescenta os parênteses e um parâmetro por valor. A lista vazia representa um conjunto vazio também em `NOT IN`. Para listas extensas, verifique o limite de parâmetros do driver.

## Reutilizar SQL com marcadores

```csharp
var porNome = Sql.Text("SELECT id FROM produto WHERE nome = @Nome", new { Nome = "Mate" });
long? encontrado = await db.QuerySingleOrDefaultAsync<long?>(porNome);
Console.WriteLine(encontrado?.ToString() ?? "Ausente");
```

Use `Sql.Text` com texto fixo e parâmetros separados. Para interpolação, passe o literal diretamente a `Sql.Interpolated`. Converter primeiro para `string` perde a separação entre instrução e valores. Nomes de tabela, coluna e direção de ordenação são estrutura SQL. Escolha-os entre alternativas fixas da aplicação.

Em um `JOIN`, dê aliases distintos às colunas de mesmo nome e projete o resultado em um DTO. Para vários conjuntos separados, veja [QueryMultiple](https://github.com/afernandes/TramaSql/wiki/Streaming-e-m%C3%BAltiplos-resultados).
