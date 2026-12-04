## Referências desta edição

- **NuGet** — [TramaSql](https://www.nuget.org/packages/TramaSql/2.0.0-preview.7) e [TramaSql.DependencyInjection](https://www.nuget.org/packages/TramaSql.DependencyInjection/2.0.0-preview.7), versão `2.0.0-preview.7`. [Código da tag](https://github.com/afernandes/TramaSql/tree/v2.0.0-preview.7).
- **Desenvolvimento** — [revisão 02f9a7f da prévia 8](https://github.com/afernandes/TramaSql/commit/02f9a7f02f165bc8acb7a3aae052a9228088c479), com batch, bulk, UPSERT e adaptadores. [CI dessa revisão](https://github.com/afernandes/TramaSql/actions/runs/47248771270).
- **Frameworks** — o núcleo inclui assemblies para .NET 8, 9 e 10. O consumidor .NET 11 usa um assembly compatível. Para reproduzir o CI completo, consulte os SDKs e runtimes no [workflow](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/.github/workflows/ci.yml).

## Executar a suíte

No diretório do repositório, use a revisão desejada e um banco descartável. Não use credenciais de produção. Com SDK .NET 10, comece por estes comandos.

```sh
dotnet build TramaSql.sln -c Release
dotnet test tests/TramaSql.Tests -c Release --no-build
dotnet run --project samples/Playground -c Release
```

O número de testes ignorados depende dos serviços disponíveis. Confira quais provedores realmente executaram.

| Ambiente | Configuração |
|---|---|
| SQLite | Executa em memória |
| SQL Server | `TRAMASQL_TEST_SQLSERVER`, apontando para uma instância de teste |
| PostgreSQL | `TRAMASQL_TEST_POSTGRESQL` ou `TRAMASQL_TEST_TESTCONTAINERS=true` com Docker |
| Carga nativa em outros servidores | `TRAMASQL_TEST_MYSQL`, `TRAMASQL_TEST_MARIADB` e `TRAMASQL_TEST_ORACLE` |

Para isolar a suíte PostgreSQL, por exemplo, execute `dotnet test tests/TramaSql.Tests -c Release --filter "Provider=PostgreSQL"`. Para os contratos da fachada, execute `dotnet test test/TramaSql.Legacy.Tests -c Release` com o runtime .NET 8.

## Preparar uma contribuição

1. Procure uma [issue existente](https://github.com/afernandes/TramaSql/issues) e reduza a falha a um exemplo.
2. Crie uma branch a partir da principal, `master`. Inclua um teste de regressão e cubra o comportamento do provedor afetado.
3. Se mudar uma API, atualize o exemplo correspondente. Para desempenho, guarde o protocolo, os dados e os cenários sem ganho.
4. Abra um [pull request](https://github.com/afernandes/TramaSql/pulls) com o que mudou, o que foi testado e o que depende de serviço externo.

## Manter a Wiki

As páginas vivem no repositório Git da [Wiki](https://github.com/afernandes/TramaSql/wiki), separado do código. Para atualizar esta edição, confirme primeiro as versões no NuGet. Execute os exemplos contra o pacote ou a revisão indicada, revise a navegação e confira a origem de cada métrica. Uma alteração na Wiki não gera uma versão do pacote.

[Licença](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/LICENSE) · [CI do projeto](https://github.com/afernandes/TramaSql/actions) · [Processo de publicação](https://github.com/afernandes/TramaSql/blob/02f9a7f02f165bc8acb7a3aae052a9228088c479/docs/publicacao-nuget.md)
