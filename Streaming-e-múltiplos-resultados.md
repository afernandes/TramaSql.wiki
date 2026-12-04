`QueryAsync` carrega a lista inteira. `StreamAsync` entrega uma linha por vez e mantém a conexão ocupada enquanto o consumidor processa os dados. Use uma sessão independente se precisar iniciar outro comando antes de terminar a leitura.

## Exportar sem acumular a lista

Adicione ao [início rápido](https://github.com/afernandes/TramaSql/wiki/Primeira-consulta) antes do record.

```csharp
using var prazo = new CancellationTokenSource(TimeSpan.FromSeconds(30));
var exportacao = Sql.Text("SELECT id, nome FROM produto ORDER BY id");
await foreach (var item in db.StreamAsync<Produto>(exportacao, cancellationToken: prazo.Token))
{
    Console.WriteLine($"{item.Id} — {item.Nome}");
}
```

O `await foreach` descarta o enumerador ao terminar, sair com `break` ou propagar uma falha. O cancelamento efetivo depende do driver. O Microsoft.Data.Sqlite executa I/O de forma síncrona.

## Ler a contagem e os produtos na mesma chamada

```csharp
var relatorio = Sql.Text("SELECT COUNT(*) FROM produto; SELECT id, nome FROM produto ORDER BY id");
await using var resultados = await db.QueryMultipleAsync(relatorio);
long quantidade = await resultados.ReadSingleAsync<long>();
Console.WriteLine(quantidade);
await foreach (var item in resultados.StreamAsync<Produto>())
    Console.WriteLine(item.Nome);
```

O primeiro conjunto contém `2`. O segundo contém `Café` e `Chá`. O driver precisa aceitar os comandos e expor os conjuntos na ordem esperada.

- Consuma cada conjunto uma vez. `ReadAsync<T>` materializa as linhas do conjunto atual.
- Ao interromper o streaming de **um conjunto** com `break`, o leitor descarta as linhas restantes e avança para o próximo.
- Ao abandonar **a operação**, descarte o objeto de resultados. Um erro de leitura, mapeamento ou cardinalidade encerra o leitor.
- Parâmetros de saída podem depender da conclusão ou do descarte do leitor.

[Propriedade da conexão](https://github.com/afernandes/TramaSql/wiki/Conex%C3%B5es-e-transa%C3%A7%C3%B5es) · [Solução de erros](https://github.com/afernandes/TramaSql/wiki/Diagn%C3%B3stico-e-erros)
