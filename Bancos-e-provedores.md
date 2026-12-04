Instale o driver ADO.NET no aplicativo. O núcleo recebe uma `DbConnection` e a aplicação continua responsável pela sintaxe SQL, pelo esquema e pelo pool. O adaptador de carga da prévia 8 é opcional para consultas e UPSERTs comuns.

## Escolha pelo recurso

| Banco | Driver | Atenção ao portar SQL |
|---|---|---|
| SQL Server | `Microsoft.Data.SqlClient` | Use `OUTPUT INSERTED.id` para chaves. Para `varchar`, confira `DbType.AnsiString` e `Size`. |
| PostgreSQL | `Npgsql` | Use `RETURNING id`. Preserve o tipo das listas vazias, como `Array.Empty<Guid>()` para `uuid`. |
| SQLite | `Microsoft.Data.Sqlite` | O I/O do driver é síncrono. Mantenha aberta a conexão do banco em memória. |
| MySQL e MariaDB | `MySqlConnector` | Leia `LAST_INSERT_ID()` na mesma conexão. Escolha tabelas transacionais. |
| Oracle | `Oracle.ManagedDataAccess.Core` | Use marcadores `:nome` em SQL explícito. Respeite os nomes do catálogo e a vinculação por nome. |
| Firebird, DuckDB e SQL Server Compact | Driver específico | Verifique marcadores, conjuntos vazios, tipos e isolamento. Consulte a matriz histórica antes de escolher a versão. |

O [CI](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/.github/workflows) exercita SQLite, SQL Server e PostgreSQL. A [matriz da prévia 4](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/paridade-provedores.md) registra testes de dez operações em dez configurações reais. A cobertura histórica de consultas não garante todas as operações de carga nem todas as versões de um driver.

## PostgreSQL e SQL Server

No PostgreSQL, compartilhe um `NpgsqlDataSource` por configuração e crie a sessão com `new TramaSqlConnection(dataSource.CreateConnection())`. Para `timestamptz` use instantes UTC. Para `numeric` monetário, use `decimal`. Há um [aplicativo de exemplo](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/samples/PostgreSql) e um [guia de tipos e cancelamento](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/postgresql.md).

No SQL Server, passe uma `Microsoft.Data.SqlClient.SqlConnection` à sessão. Para chamar uma procedure, use `Sql.Procedure` e `TramaSqlParameter` com direção, tipo, tamanho e escala apropriados. Na leitura em múltiplos conjuntos, conclua ou descarte o leitor antes de consultar `ParamValue`. Veja [exemplos de saída e identidade](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/README.md#conexões-transações-e-diagnóstico).

## Carga nativa na prévia 8

Referencie o projeto do seu provedor além do núcleo. Configure `SessionOptions.BulkInsertProvider`. A carga nativa insere linhas. O UPSERT tem [regras próprias](https://github.com/afernandes/TramaSql/wiki/UPSERT).

| Projeto | Implementação | Pré-requisito ou limite |
|---|---|---|
| [TramaSql.SqlServer](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/src/TramaSql.SqlServer) | `SqlServerBulkInsertProvider` | Usa `SqlBulkCopy`. Confira permissões, gatilhos e identidades. |
| [TramaSql.PostgreSql](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/src/TramaSql.PostgreSql) | `PostgreSqlBulkInsertProvider` | Usa COPY binário e precisa ler os tipos das colunas de destino. |
| [TramaSql.MySql](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/src/TramaSql.MySql) | `MySqlBulkInsertProvider` | Habilite carga local somente para servidor confiável. No UPSERT, outro índice único pode tornar o conflito ambíguo. |
| [TramaSql.Oracle](https://github.com/afernandes/TramaSql/tree/02f9a7f02f165bc8acb7a3aae052a9228088c479/src/TramaSql.Oracle) | `OracleBulkInsertProvider` | Usa array binding. Uma inserção concorrente com MERGE pode terminar em violação de unicidade. |

O SQLite opera com comandos reutilizados no núcleo. Para outro driver, comece pelo [contrato de extensibilidade](https://github.com/afernandes/TramaSql/wiki/Arquitetura-e-extensibilidade).
