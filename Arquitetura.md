# Arquitetura

Uma aplicação Nuxt 4 com Vue 3 e TypeScript, organizada em camadas. O navegador
executa a interface Vue; Nitro/H3 executa as APIs em Node.js. Prisma acessa o
PostgreSQL local. Não há um segundo projeto de backend ou microserviços.

## Diagrama

![Arquitetura do VisãoAtiva: Interface Vue, API Nitro, Serviços, Prisma ORM, PostgreSQL e Motor de Sugestões.](https://raw.githubusercontent.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/main/.github/assets/architecture.png)

## Fluxo por método e operação

Na tabela, **Banco** representa o PostgreSQL, acessado pelo Prisma ORM.

| Método e operação           | Fluxo                                               |
| --------------------------- | --------------------------------------------------- |
| GET — consulta de registros | Interface → API → Serviço → Banco                   |
| POST — cadastro             | Interface → API → Serviço → Banco                   |
| PUT — atualização           | Interface → API → Serviço → Banco                   |
| GET — sugestões             | Interface → API → Serviço → Banco → Serviço → Motor |

Após o processamento, as respostas retornam à interface através do serviço e da
API. Nas sugestões, o retorno é **Motor → Serviço → API → Interface**.

## Quem faz o quê

| Local                    | Responsabilidade                                                    |
| ------------------------ | ------------------------------------------------------------------- |
| `app/pages/`             | Páginas e coordenação das consultas na interface                    |
| `app/components/`        | Formulários, modais, indicadores e cartões                          |
| `server/api/`            | Rotas HTTP, verificação de acesso e entrada dos pedidos             |
| `server/validation/`     | Validação de parâmetros e dados recebidos                           |
| `server/services/`       | Coordenação das consultas, agregações, gravações e chamada do motor |
| `server/decision/`       | Funções puras de indicadores, regras e situação das análises        |
| `server/utils/prisma.ts` | Criação e reutilização da conexão Prisma/PostgreSQL                 |
| `shared/`                | Contratos TypeScript e utilitários compartilhados                   |
| `prisma/schema.prisma`   | Modelos e relacionamentos do banco                                  |
| `prisma/migrations/`     | Histórico de alterações da estrutura do PostgreSQL                  |

## Separação por funcionalidade

| Funcionalidade | Interface                                                    | API                             | Serviço e dados                                    |
| -------------- | ------------------------------------------------------------ | ------------------------------- | -------------------------------------------------- |
| Produtos       | `produtos.vue`, `ProductForm.vue`                            | `server/api/products/`          | `products.ts` → `Product`                          |
| Vendas         | `registros.vue`, `SaleForm.vue`                              | `server/api/sales/`             | `operations.ts` → `Sale`                           |
| Despesas       | `registros.vue`, `ExpenseForm.vue`                           | `server/api/expenses/`          | `operations.ts` → `Expense`                        |
| Sugestões      | `sugestoes.vue`, `SuggestionCard.vue`, `AnalysisStatus.vue`  | `server/api/suggestions.get.ts` | `suggestions.ts` → agregados e motor               |
| Antes/Agora    | `AnalysisComparison.vue`, `app/utils/analysis-comparison.ts` | Relatórios da API de sugestões  | Referência no `sessionStorage`, sem tabela própria |

Páginas ficam em `app/pages/`, componentes em `app/components/` e serviços em
`server/services/`. Os contratos compartilhados ficam em `shared/types/`.

## Fluxo de uma consulta de sugestões

1. `app/pages/sugestoes.vue` chama `GET /api/suggestions` com `to` e `recordsComplete`.
2. O endpoint verifica acesso local, define a data de referência do servidor e
   valida a consulta. O nome `suggestions.get.ts` define a rota e o método no Nitro.
3. `server/services/suggestions.ts` consulta o PostgreSQL pelo Prisma e prepara
   os agregados. Uma transação `RepeatableRead` mantém as leituras consistentes.
4. O serviço chama `analyzeSuggestions` em `server/decision/suggestions.ts`.
   O motor recebe dados e datas explícitos; não consulta o banco.
5. O motor devolve o relatório ao serviço, que retorna ao endpoint e à interface.
   A página distribui os resultados aos componentes, sem decidir os gatilhos.

O serviço recebe o retorno porque foi ele que chamou o motor. Isso não significa
consultar o banco novamente ou gravar as sugestões automaticamente.

Em um cadastro ou edição, o caminho habitual é **interface → API → serviço →
Prisma → PostgreSQL**, com a resposta no sentido inverso. Nem todo GET, POST ou
PUT passa pelo motor de sugestões. Uma nova consulta de análise utiliza os dados
persistidos mais recentes.

## Conexão e persistência

`getPrisma()` em `server/utils/prisma.ts` lê `DATABASE_URL`, cria `PrismaPg` e
reutiliza um `PrismaClient`. A configuração real fica fora do Git. O schema define
modelos; as migrações criam/atualizam a estrutura, e `prisma generate` gera o
cliente tipado, sem substituir as migrações.

`Sale` mantém a referência ao produto e nome, preço e custo históricos. O banco
preserva registros com chave estrangeira; desativação substitui exclusão de
produto. Modelos administrativos legados permanecem nas migrações por
compatibilidade, mas não são utilizados pelo runtime atual.

[Código das camadas](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/tree/main/server) · [Schema](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/blob/main/prisma/schema.prisma) · [Início](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Home)
