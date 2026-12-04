Migre uma consulta por vez. Comece com um SQL de resultado conhecido, preserve a conexão e a transação e compare o comportamento antes de ativar validações adicionais.

## Correspondências práticas

| Uso no Dapper | Caminho no TramaSql |
|---|---|
| `connection.Query<T>(sql, args)` | `sessao.Query<T>(Sql.Text(sql, args))` |
| `QuerySingleOrDefaultAsync<T>` | Mesma regra de cardinalidade. Use destino anulável se `default(T)` for ambíguo. |
| `Execute(sql, objetos)` para repetir uma instrução | `ExecuteMany`. Para batch transacional, veja a prévia 8. |
| `IN @Ids` com coleção | Use `Sql.Interpolated` com `Sql.List(ids)`. Os parênteses são gerados. |
| Consulta sem buffer | `StreamAsync<T>` com `await foreach` |
| `QueryMultiple` | Consuma os conjuntos em ordem e descarte o leitor. |
| Multi-mapping com `splitOn` | Projete aliases distintos em um DTO e monte os objetos na aplicação. Não há equivalente direto de `splitOn`. |
| Tipo personalizado | Avalie um conversor por sessão ou uma fábrica de parâmetros nativos. |

## Preservar uma transação existente

Na fronteira do repositório, use `TramaSqlConnection.FromTransaction(conexao, transacao)`. Mantenha o commit com o código que já controla a transação. Conclua o leitor de uma biblioteca antes de executar comandos da outra. Para emprestar só a conexão, veja [propriedade e descarte](https://github.com/afernandes/TramaSql/wiki/Conex%C3%B5es-e-transa%C3%A7%C3%B5es).

## Critérios para migrar com segurança

1. Compare valores, tipos, ordem e ausência de resultados. Inclua duplicidades, `NULL` e dados fora do intervalo.
2. Use o modo compatível para a primeira comparação. Ele preserva padrões comuns de DTOs. Não pressupõe equivalência em todos os tipos, construtores ou extensões do Dapper.
3. Ative o [mapeamento estrito](https://github.com/afernandes/TramaSql/wiki/Mapeamento-estrito) em projeções cujo contrato deve ser verificado. Cubra também resultados vazios.
4. Nas escritas, valide contagem, saídas, comportamento após falha e fronteira da transação.
5. [Meça a operação real](https://github.com/afernandes/TramaSql/wiki/Desempenho) com o mesmo driver, SQL, dados, modo de consumo e garantias de validação.

Se o projeto depende de extensões de terceiros, SQL gerado ou mapeamento de vários objetos por linha, avalie o custo da adaptação antes de substituir essa parte. Os dois micro-ORMs podem coexistir.

[Comparação de recursos](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/README.md#comparação-de-funcionalidades) · [Migração de versões anteriores do próprio projeto](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/migracao-v2.md)
