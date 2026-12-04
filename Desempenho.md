Os ensaios de listas e de escrita medem operações diferentes. Compare as bibliotecas **dentro da mesma linha**. O negrito marca o menor tempo observado em cada comparação. As tabelas reproduzem medições locais do projeto.

## Listas tipadas com 1.000 linhas

Médias do BenchmarkDotNet em .NET 10. O ensaio frio está em **milissegundos** e o aquecido em **microssegundos**. O tempo inclui a materialização da lista.

| Banco | DTO | Linhas | Cache | Dapper | TramaSql compatível | TramaSql estrito |
|---|---|---:|---|---:|---:|---:|
| SQLite | Pedido | 1.000 | Frio (ms) | 39,83 | 16,28 | **15,78** |
| SQLite | Pedido | 1.000 | Aquecido (µs) | 431,50 | **376,59** | 379,51 |
| SQL Server | Pedido | 1.000 | Frio (ms) | 41,03 | **18,45** | 19,00 |
| SQL Server | Pedido | 1.000 | Aquecido (µs) | 254,63 | 247,44 | **218,66** |

Na consulta aquecida no SQL Server, os dois modos do TramaSql alocaram 98.417 B, contra 122.624 B no Dapper. Para avaliar diferenças pequenas, veja [dispersão e intervalos](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/benchmarks/modo-compativel-aquecido.md) e [CSV com alocações](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/benchmarks/modo-compativel-aquecido.csv).

## UPSERT individual aquecido com transação externa

**Medianas em µs**, com commit, em 2.400 amostras por combinação. Cada linha compara inserção de chave nova e atualização de chave existente. O Dapper executa SQL sem checagem adicional no catálogo e sem savepoint.

| Banco e modo | Nova · TramaSql | Nova · Dapper | Existente · TramaSql | Existente · Dapper |
|---|---:|---:|---:|---:|
| PostgreSQL · assíncrono | **463,20** | 527,35 | **500,35** | 563,10 |
| PostgreSQL · síncrono, 1ª rodada | 1.262,70 | **486,15** | 1.562,00 | **473,20** |
| PostgreSQL · síncrono, repetição | 489,00 | **485,50** | 504,15 | **483,90** |
| SQL Server · temporária, síncrono | 220,20 | **205,80** | 219,95 | **204,50** |
| SQL Server · permanente, síncrono | 323,60 | **288,55** | 307,90 | **266,65** |
| SQL Server · temporária, assíncrono | 320,50 | **301,35** | 282,20 | **260,45** |
| SQLite · síncrono | **22,50** | 40,00 | **24,50** | 43,50 |

- **PostgreSQL.** Prefira `UpsertAsync` com transação externa. A latência pareada caiu cerca de 12% frente ao Dapper. No síncrono, o p95 na repetição foi de 1.230 µs para chave nova e 1.798 µs para existente. A causa dos picos ainda não foi isolada.
- **SQL Server.** O Dapper sem checagem teve menor latência. Em um controle com o mesmo MERGE preparado, verificar o índice acrescentou 35,75 µs para chave nova e 33,20 µs para existente. Na tabela temporária com chave nova, o TramaSql alocou 312 B e o Dapper 2.048 B na thread chamadora.
- **SQLite.** O TramaSql teve a menor mediana nos quatro casos síncronos, incluindo as duas medições sem transação externa.

Nos lotes de 100 e 1.000 linhas, a comparação com a implementação anterior do TramaSql não detectou regressão nos dez casos avaliados. Os intervalos ainda admitem diferenças pequenas.

## Como reproduzir e interpretar

O ensaio de escrita usa `Stopwatch`, conexão já aberta e servidor local. *Frio* significa processo novo com caches do banco e do sistema preservados. O cronômetro exclui início da transação, preparação dos dados e conferência do resultado. Dapper 2.1.79 foi a referência da rodada de escrita. A versão dos drivers de teste do repositório pode diferir da rodada registrada.

Para medir no seu ambiente, registre hardware, versões, latência de rede, concorrência, volume, índices e política de commit. Compare média, mediana, p95, alocações e garantias. Separe tabelas temporárias e permanentes.

[UPSERT sem transação externa, lotes e comandos de reprodução](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/upsert-nativo.md) · [Dados de escrita e leitura](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/benchmarks) · [Suíte comparativa de micro-ORMs](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/README.md#recorte-da-suíte-oficial-do-dapper)
