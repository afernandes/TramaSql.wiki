O modo compatível é o padrão. Ative o estrito quando uma mudança no `SELECT` puder deixar o objeto em um estado incorreto sem sinalizar erro.

## Experimente sem retornar linhas

No [catálogo do início rápido](https://github.com/afernandes/TramaSql/wiki/Primeira-consulta), adicione `ProdutoResumo.cs` ao projeto.

```csharp
public sealed class ProdutoResumo
{
    public long Id { get; set; }
    public string Nome { get; set; } = string.Empty;
}
```

Em `Program.cs`, antes do record, execute a mesma projeção nos dois modos.

```csharp
var parcial = Sql.Text("SELECT id FROM produto WHERE 1 = 0");
var lista = await db.QueryAsync<ProdutoResumo>(parcial);
Console.WriteLine(lista.Count);

try
{
    await db.QueryAsync<ProdutoResumo>(parcial, new QueryOptions { StrictMapping = true });
}
catch (TramaSqlException erro)
{
    Console.WriteLine(erro.Message);
}
```

A primeira chamada imprime `0`. A segunda identifica a coluna ausente `Nome`. O esquema já está disponível no leitor antes da primeira linha. Para corrigir, projete `nome` ou use um DTO que represente o resultado parcial.

## Regras do contrato

| Situação | Modo estrito |
|---|---|
| Membro obrigatório ausente ou argumento obrigatório do construtor sem coluna | Falha ao validar a projeção |
| `NULL` para membro que não admite nulo | Falha na linha, com contexto da coluna e do membro |
| Nome duplicado na projeção | Falha. Use aliases distintos. |
| Coluna extra com nome distinto | Aceita |
| Nome com capitalização diferente | Faz a associação sem distinguir maiúsculas de minúsculas |
| Valor conversível para o tipo de destino | Mantém a conversão |

A nulabilidade de escrita e `required` participam da validação. Em um record, `[property: Column("nome_sql")]` associa um alias ao argumento. `[NotMapped]` exclui a propriedade. Ambos os atributos pertencem a `System.ComponentModel.DataAnnotations.Schema`.

## Escopo da configuração

Defina `SessionOptions.StrictMapping` como padrão da sessão. `QueryOptions.StrictMapping = false` abre uma exceção explícita para uma consulta. Configurar apenas o timeout ou `OperationName` preserva o padrão da sessão.

Este contrato verifica a projeção de leitura. A validação da chave no [UPSERT](https://github.com/afernandes/TramaSql/wiki/UPSERT) e `WriteOptions.ValidateSchema` nas escritas têm finalidades próprias.

[Comparação executável com o Dapper](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/tests/TramaSql.PerformanceTests/MappingExperiment.cs)
