# Requisitos e fluxos

Ator: responsável pelo pequeno negócio utilizando o ambiente local. Os critérios
abaixo descrevem comportamentos verificáveis do produto; não representam
entrevistas ou aceite de usuários reais.

## Requisitos funcionais

| ID   | Requisito                    | Comportamento                                                                                                   |
| ---- | ---------------------------- | --------------------------------------------------------------------------------------------------------------- |
| RF01 | Gerenciar produtos           | Cadastrar, buscar, editar, desativar e reativar produtos com nome, preço e custo válidos.                       |
| RF02 | Registrar vendas             | Informar produto, quantidade, data, preço e custo da operação; consultar e corrigir registros.                  |
| RF03 | Preservar valores históricos | Guardar nome, preço e custo unitário na venda. Edição do cadastro não recalcula vendas anteriores.              |
| RF04 | Registrar despesas           | Informar categoria, data e valor; consultar, corrigir e remover com confirmação.                                |
| RF05 | Calcular indicadores         | Apresentar receita, custo estimado das vendas, despesas, quantidade e margem bruta estimada por período.        |
| RF06 | Gerar sugestões explicadas   | Aplicar as quatro regras e apresentar motivo, evidências, ação sugerida e limitações.                           |
| RF07 | Informar a base da análise   | Diferenciar confirmação pendente, período aberto, dados insuficientes, análise parcial e critério não atingido. |
| RF08 | Comparar resultados          | Comparar receita entre semanas e mostrar Antes/Agora entre consultas confirmadas do mesmo contexto.             |

## Histórias de usuário

| ID   | História                                                                        | Critério de aceite funcional                                                                                    |
| ---- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| US01 | Como responsável, quero manter os preços e custos dos produtos atualizados.     | Posso cadastrar, consultar, editar e desativar um produto sem alterar os valores das vendas anteriores.         |
| US02 | Como responsável, quero registrar e corrigir vendas para analisar as operações. | A venda aparece no período correto, guarda os valores históricos e sua correção é refletida na próxima análise. |
| US03 | Como responsável, quero conhecer o peso das despesas na receita.                | Posso registrar e corrigir despesas e consultar seus valores nos indicadores e sugestões do período.            |
| US04 | Como responsável, quero entender os motivos de cada sugestão.                   | Cada alerta apresenta evidências, critério, ação e limitações; falta de dados fica explícita.                   |
| US05 | Como responsável, quero usar o sistema no computador ou celular.                | Formulários e cartões são responsivos e exibem feedback de carregamento, erros e estados vazios.                |
| US06 | Como responsável, quero conferir o que mudou após corrigir registros.           | Consultas confirmadas dos mesmos períodos mostram Antes/Agora enquanto a referência temporária for válida.      |

## Três fluxos de negócio

1. **Gerenciar produtos:** abrir Produtos → cadastrar com valores válidos → buscar
   e editar → desativar/reativar. Um produto inativo não pode receber novas vendas;
   seu histórico permanece disponível. Não há exclusão de produto.
2. **Registrar e corrigir operações:** abrir Vendas e despesas → lançar uma venda
   ou despesa → consultar o período → corrigir um lançamento ou remover uma
   despesa com confirmação. Não há exclusão de venda; existe correção explícita.
3. **Consultar e revisar sugestões:** selecionar a data final → conferir os dois
   períodos → confirmar os registros → atualizar a análise → consultar evidências
   e abrir os registros pelo cartão → corrigir → voltar à mesma análise,
   confirmar e atualizar → observar o recálculo e o comparativo Antes/Agora.

Nome, preço e custo gravados na venda são snapshots da operação. Corrigir a
própria venda pode mudar seus valores; preservar histórico não significa impedir
correções nem manter uma trilha de auditoria imutável.

Entradas são validadas também no servidor, mesmo quando a API é chamada sem a
interface. Os registros são persistidos em PostgreSQL; o comparativo de consultas
é temporário na aba e não é um histórico persistente no banco.

[Início](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Home) · [Regras e limites](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Motor-de-sugestoes)
