<img align="left" width="64" height="64" alt="TramaSql" src="https://raw.githubusercontent.com/afernandes/TramaSql/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/marca/tramasql/logo/tramasql-nuget-128.png">

**TramaSql · Seu SQL, seu contrato.**

Micro-ORM para .NET. Você escreve o SQL, define o tipo do resultado e escolhe quais consultas devem validar o contrato do DTO.

[Executar a primeira consulta](https://github.com/afernandes/TramaSql/wiki/Primeira-consulta) · [Migrar do Dapper](https://github.com/afernandes/TramaSql/wiki/Migra%C3%A7%C3%A3o-do-Dapper) · [Comparar desempenho](https://github.com/afernandes/TramaSql/wiki/Desempenho)

## Qual versão devo usar?

| Se você precisa de… | Comece por |
|---|---|
| Consultas tipadas, modo estrito, streaming, transações e `ExecuteMany` | [TramaSql 2.0.0-preview.7 no NuGet](https://www.nuget.org/packages/TramaSql/2.0.0-preview.7) |
| Sessões por escopo e bancos por chave | [TramaSql.DependencyInjection 2.0.0-preview.7](https://www.nuget.org/packages/TramaSql.DependencyInjection/2.0.0-preview.7), pacote opcional |
| `ExecuteBatch`, `BulkInsert`, `BulkUpdate`, `BulkDelete`, `Upsert` e `BulkUpsert` | [Prévia 8 pelo código-fonte](https://github.com/afernandes/TramaSql/wiki/Batch-e-bulk). Essas APIs ainda não fazem parte da prévia 7. |

## Encontre o guia pela tarefa

| Quero… | Guia |
|---|---|
| Rodar um exemplo sem instalar um servidor | [Primeira consulta em SQLite](https://github.com/afernandes/TramaSql/wiki/Primeira-consulta) |
| Filtrar por lista e distinguir zero, uma ou várias linhas | [Consultas e parâmetros](https://github.com/afernandes/TramaSql/wiki/Consultas-e-par%C3%A2metros) |
| Detectar uma coluna ausente mesmo com resultado vazio | [Mapeamento estrito](https://github.com/afernandes/TramaSql/wiki/Mapeamento-estrito) |
| Exportar dados ou ler cabeçalho e itens na mesma chamada | [Streaming e múltiplos resultados](https://github.com/afernandes/TramaSql/wiki/Streaming-e-m%C3%BAltiplos-resultados) |
| Reutilizar uma conexão do sistema e manter o controle do commit | [Conexões e transações](https://github.com/afernandes/TramaSql/wiki/Conex%C3%B5es-e-transa%C3%A7%C3%B5es) |
| Injetar sessões de bancos diferentes | [DI e múltiplos bancos](https://github.com/afernandes/TramaSql/wiki/DI-e-m%C3%BAltiplos-bancos) |
| Importar um arquivo ou sincronizar registros pela chave | [Batch e bulk](https://github.com/afernandes/TramaSql/wiki/Batch-e-bulk) · [UPSERT](https://github.com/afernandes/TramaSql/wiki/UPSERT) |
| Escolher um driver ou criar um adaptador em outra DLL | [Bancos e provedores](https://github.com/afernandes/TramaSql/wiki/Bancos-e-provedores) · [Arquitetura e extensibilidade](https://github.com/afernandes/TramaSql/wiki/Arquitetura-e-extensibilidade) |
| Entender uma falha ou enviar uma correção | [Diagnóstico e erros](https://github.com/afernandes/TramaSql/wiki/Diagn%C3%B3stico-e-erros) · [Contribuição e testes](https://github.com/afernandes/TramaSql/wiki/Contribui%C3%A7%C3%A3o-e-testes) |

## De onde veio o projeto?

O TramaSql nasceu da experiência de Anderson Fernandes com sistemas .NET que mantinham consultas iBATIS em XML. O objetivo era escrever SQL perto do código, obter DTOs preenchidos e conservar a liberdade de usar os recursos de cada banco. Hoje a biblioteca oferece esse modelo sobre ADO.NET, com validação opcional das projeções.

Os exemplos desta edição usam .NET 10. Os links para código e medições apontam para a revisão documentada. Veja [versões e testes](https://github.com/afernandes/TramaSql/wiki/Contribui%C3%A7%C3%A3o-e-testes) para reproduzir os exemplos.
