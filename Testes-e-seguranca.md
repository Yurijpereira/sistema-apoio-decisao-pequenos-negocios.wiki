## Tipos de teste

| Tipo                      | O que verifica                                                                                  | Local                                                        |
| ------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Unitário                  | Fórmulas, fronteiras, mínimos, datas, validações e regras do motor                              | `tests/server/`                                              |
| Componente                | Formulários, cartões, carregamento, confirmação e comparativo, com respostas controladas de API | `tests/components/`                                          |
| Integração com PostgreSQL | APIs Nitro, gravações, snapshots, sugestões, guard local, observabilidade e ciclo da demo       | `scripts/check-*.ts`, executados pelos scripts de integração |

Exemplos relevantes: margem de 25% não dispara alerta; alterar cadastro não
recalcula venda antiga; falta de confirmação impede regras históricas; corrigir
uma despesa altera a análise após nova consulta. Testes de componentes não
equivalem a testes em dispositivo real. Não há suíte automatizada de navegador
incluída nos comandos abaixo.

## Verificações

```bash
npm run format:check
npm run lint
npm run typecheck
npm run db:validate
npm run db:generate
npm run test:coverage
npm run build
```

Vitest separa servidor e componentes. A cobertura mínima é **75% no backend e
25% no frontend**, para statements, branches, funções e linhas. Os percentuais
são cobertura do código, não proporção de quantidade de testes, nem comprovação
de validade comercial dos limiares.

## Resultados dos testes

Resultado local de **05/12/2026**: **177 testes aprovados**, em 28 arquivos
(102 testes de servidor e 75 de componentes), sem falhas ou testes ignorados.
Os dados foram extraídos dos relatórios JSON do Vitest e da cobertura V8.

![Resultados dos testes: 177 aprovados; cobertura de linhas de 97% no backend e 92,95% no frontend.](https://raw.githubusercontent.com/wiki/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/assets/test-results.png)

| Métrica de cobertura | Backend — meta 75% | Frontend — meta 25% |
| -------------------- | ------------------ | ------------------- |
| Linhas               | 97,00%             | 92,95%              |
| Statements           | 97,10%             | 93,02%              |
| Funções              | 99,13%             | 89,58%              |
| Branches             | 93,76%             | 92,58%              |

O gráfico registra essa execução local de testes unitários e de componentes;
não inclui as integrações com PostgreSQL nem o audit de dependências e não
representa aprovação integral do pipeline. Para obter resultados atuais,
execute `npm run test:coverage`.

Com PostgreSQL disponível e build pronto:

```bash
npm run test:integration
```

As integrações usam schemas temporários. O teste do comando demo utiliza a porta
3116, que precisa estar livre; uma demonstração na porta 3001 pode continuar aberta.
Não use dados empresariais reais como fixtures. `npm test` executa unitários e
componentes; integrações são executadas pelo comando separado acima.

## Pipeline

O GitHub Actions executa qualidade e segurança em jobs separados. Qualidade inclui
formatação, lint, tipagem, Prisma, cobertura, build e integrações com PostgreSQL.
Segurança executa testes das regras Semgrep, análise estática e auditoria de
dependências. Relatórios ficam nos artefatos das execuções.

Existem pendências conhecidas na auditoria de dependências transitivas. Testes
aprovados não significam pipeline integralmente aprovado ou ausência de riscos.
Consulte o resultado da execução correspondente ao commit; os alertas variam com
o lockfile e a base de advisories.

```bash
npm run security:audit
```

Não há deploy automático configurado.

## Restrições de acesso

Não há login ou controle de identidade nesta versão. Páginas e APIs exigem modo
local explicitamente habilitado e acesso direto por loopback. São rejeitados
acessos por proxy/encaminhamento e requisições incompatíveis com as verificações
de origem. Escritas exigem JSON e respeitam o limite de corpo.

O servidor valida entradas mesmo quando o cliente ignora a interface. Erros são
sanitizados; credenciais, SQL e stack não devem aparecer na resposta. `.env`,
backups e dados reais permanecem fora do Git. Qualquer pessoa com acesso ao
ambiente local pode utilizar a aplicação; o guard não substitui autenticação
para uma futura versão pública. Não exponha por proxy ou túnel público.

## Observabilidade

`GET /api/health` também respeita o acesso local e consulta o banco: retorna
`status: ok` quando disponível e HTTP 503 em indisponibilidade. Logs JSON incluem
identificador da requisição, recurso, método, status e duração, sem corpo,
credenciais ou detalhes SQL.

```bash
npm run monitor:health
```

`scripts/check-observability.ts` verifica health, logs e monitoramento. Existem
também `backup:local`, `backup:verify` e `test:backup`; consulte os argumentos e
pré-requisitos dos scripts antes de utilizá-los. São recursos locais, não um
serviço externo permanente de monitoramento ou backup.

[Pipeline](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/blob/main/.github/workflows/ci.yml) · [Testes](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/tree/main/tests) · [Scripts](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/tree/main/scripts) · [Início](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Home)
