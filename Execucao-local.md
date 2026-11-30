# Execução local

## Pré-requisitos

- Git, Docker e Docker Compose V2.
- Node.js compatível com `engines` do `package.json`: `^22.22.3`, `^24.15.0` ou
  `>=26.0.0`. A linha 24 a partir de 24.15.0 é a utilizada no pipeline.
- npm 12.2.x, como no pipeline. PostgreSQL 17 é iniciado pelo Compose.

## Instalação

```bash
git clone https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios.git
cd sistema-apoio-decisao-pequenos-negocios
test -f .env || cp .env.example .env
```

Edite `.env`: substitua os dois marcadores de senha pela mesma senha aleatória
hexadecimal e habilite `LOCAL_PRODUCTS_ENABLED=true` somente no ambiente local.
Preserve os nomes de variáveis do modelo. A conexão local usa `127.0.0.1:5433`.
Não publique `.env`, credenciais, backups ou dados empresariais reais.

```bash
npm ci
docker compose up -d --wait db
npm run db:validate
npm run db:generate
npm run db:migrate:deploy
npm run db:status
npm run build
npm run preview -- --port 3000
```

Abra `http://127.0.0.1:3000/`. Não é necessário login. O banco principal começa
sem dados fictícios automáticos e persiste no volume Docker. Cadastre registros
pela interface ou use a demonstração isolada abaixo.

`db:validate` verifica o schema, `db:generate` gera o cliente Prisma e
`db:migrate:deploy` aplica as migrações pendentes. Gerar o cliente não cria as
tabelas. Migrações já aplicadas não precisam ser recriadas a cada execução.

Use build/preview nos fluxos completos: o proxy interno do modo `dev` é
rejeitado pelas proteções locais atuais. Não desabilite o guard para contornar.

## Demonstração isolada

Com PostgreSQL disponível e build pronto:

```bash
npm run demo
```

Mantenha a porta 3001 livre e abra **o endereço com a data informado no terminal**.
O comando aplica migrações e carrega dados fictícios em um schema temporário,
separado do banco principal. Não execute `db:seed` no banco principal para usar
essa demonstração. A data final é ontem em São Paulo, recalculada a cada execução.
O catálogo usa nomes naturais, com preços e custos variados.

Na mesma aba, confira os dois períodos, marque a confirmação e clique em
**Atualizar análise**. O cenário principal permite demonstrar:

| Ação                                                            | Resultado esperado após nova consulta confirmada                                                      |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Consultar o cenário original                                    | Quatro sugestões: margem de 20%, despesas/receita de 65%, queda de receita de 25% e aviso do cadastro |
| Corrigir a despesa de R$ 487,50 para R$ 300                     | Despesas/receita de 40%; restam três sugestões                                                        |
| Corrigir uma venda de 25 unidades, preço unitário R$ 10 → R$ 20 | Receita R$ 1.000, margem de 40%, despesas/receita de 30% e variação de 0%; resta o aviso do cadastro  |
| Corrigir o cadastro para preço R$ 10 e custo R$ 8               | O aviso do cadastro desaparece; vendas antigas permanecem com seus valores                            |

Volte pelos atalhos para manter o período. Corrigir a própria venda é diferente
de editar o cadastro do produto. O Antes/Agora requer a referência válida na mesma
aba e uma nova confirmação. Uma nova análise não significa ganho financeiro real.

Também é possível cadastrar e editar produtos e operações, testar busca e
desativação/reativação e remover despesas com confirmação. Os dados são fictícios.
Trocar a data e retirar a confirmação permite observar a proteção contra análises
históricas sem a base declarada. O terminal também informa links para:

- Critérios históricos não atingidos.
- Margem com análise parcial por falta de vendas de um produto.
- Receita anterior abaixo de R$ 100.
- Vendas com receita zero.
- Semana sem registros.
- Período ainda aberto.

A carga contém 27 produtos, 31 vendas e 26 despesas. O aviso do cadastro atual
independe da semana e pode continuar aparecendo nos cenários auxiliares até
você corrigir o produto. Busca, paginação e um produto inativo também podem ser
demonstrados; amplie o filtro de registros para percorrer as semanas auxiliares.

Se a porta padrão estiver ocupada, escolha outra porta local:

```bash
npm run demo -- --port 3002
```

Encerre a demonstração com **Ctrl+C** para remover seu schema temporário. Encerrar
abruptamente pode impedir a limpeza. Não remova schemas preexistentes nem use
`docker compose down -v` como rotina: isso pode destruir dados persistidos.

## Verificação e problemas comuns

```bash
curl --fail http://127.0.0.1:3000/api/health
```

| Situação                                  | Conferência                                                                                     |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------- |
| HTTP 403                                  | Habilitação local, acesso direto por loopback e ausência de proxy/túnel                         |
| HTTP 503                                  | PostgreSQL iniciado, conexão configurada e migrações aplicadas                                  |
| Porta ocupada                             | Encerrar apenas o processo conhecido que a utiliza; não finalizar processos indiscriminadamente |
| Sugestões históricas ausentes             | Período encerrado, confirmação e dados mínimos de cada regra                                    |
| Aviso de cadastro aparece em semana vazia | Comportamento esperado: preço/custo atual independe do período                                  |

Para encerrar o ambiente normal, use Ctrl+C no preview e `docker compose stop db`
quando não houver outras tarefas utilizando o banco. Esta versão não tem deploy
automático e não deve ser exposta publicamente.

[Modelo de configuração](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/blob/main/.env.example) · [README](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/blob/main/README.md) · [Início](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Home)
