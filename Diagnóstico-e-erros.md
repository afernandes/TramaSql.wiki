Comece pela etapa da falha. Um erro de compilação pode indicar versão ou referência incorreta. Uma exceção em execução pode vir da projeção, da sessão ou do próprio driver.

## Diagnóstico rápido

| Sintoma | O que verificar |
|---|---|
| `BulkMap` ou `UpsertAsync` não aparece | A prévia 7 do NuGet não inclui essas APIs. Use o [projeto da prévia 8](https://github.com/afernandes/TramaSql/wiki/Batch-e-bulk) com `using TramaSql;`. |
| `AddTramaSql` não aparece | Instale o pacote opcional de DI e importe `Microsoft.Extensions.DependencyInjection`. |
| `TRAMASQL0001` | O analisador encontrou interpolação passada como SQL bruto. Passe o literal diretamente a `Sql.Interpolated`. |
| `TRAMASQL0002` | Uma coleção de registros foi passada a uma execução individual. Escolha `ExecuteMany` ou `ExecuteBatch`. Para filtro, use `Sql.List`. |
| Coluna ausente com resultado vazio | Confira alias, construtor, `required` e nulabilidade do destino. O modo estrito inspeciona o esquema. |
| `QuerySingle` falha apesar de haver dados | Verifique se o filtro ou o JOIN produziu duas linhas. Use `First` só se descartar as demais for intencional. |
| Leitor ocupado ou sessão indisponível | Conclua o streaming ou descarte `QueryMultiple`. Abra outra sessão para o fluxo paralelo. |
| Tabela SQLite em memória desapareceu | O fechamento da conexão encerra o banco `:memory:`. Reutilize a mesma conexão aberta. |
| UPSERT rejeita a chave | Compare as colunas de `Key` com as de um índice único válido. Verifique filtros, índice desabilitado e mudanças no esquema. |
| `DBConcurrencyException` em escrita | Confira `RequireOneRow`, `Match`, existência do registro e contagem retornada pelo driver. |

## Rastrear a operação

Use um nome estável em `QueryOptions.OperationName`. Em OpenTelemetry, inscreva a fonte `TramaSql`. A instrumentação informa duração e tipo de falha sem incluir SQL ou valores de parâmetros. A própria exceção do driver pode conter detalhes sensíveis.

Na exceção de mapeamento, examine `Data["TramaSql.Operation"]`, coluna, ordinal e membro quando disponíveis. Em uma falha de recuperação do UPSERT do PostgreSQL, verifique `Data["TramaSql.RollbackError"]`. Se a conexão foi perdida durante o commit, confirme no banco se a operação foi aplicada antes de tentar novamente.

## Reportar um problema

Envie a versão do pacote ou commit, runtime, driver, banco, SQL mínimo com dados fictícios, definição da tabela e do índice, DTO, modo de mapeamento, resultado esperado e observado. Remova credenciais, strings de conexão, dados pessoais e valores de produção. Para erro intermitente, informe se há paralelismo, cancelamento ou transação externa.

[Abrir uma issue](https://github.com/afernandes/TramaSql/issues/new) · [Reproduzir com os testes](https://github.com/afernandes/TramaSql/wiki/Contribui%C3%A7%C3%A3o-e-testes)
