Documentação do projeto **sistema-apoio-decisao-pequenos-negocios**.

A aplicação **VisãoAtiva** é um sistema local de apoio à decisão para pequenos
negócios, com demonstração baseada em uma padaria fictícia. Reúne produtos,
vendas e despesas para apresentar
sugestões explicadas, com evidências numéricas e possíveis ações. A decisão final
permanece com o usuário.

## Documentação

| Página                                                                                                                  | Conteúdo                                                      |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [Requisitos e fluxos](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Requisitos-e-fluxos) | Funcionalidades, histórias de usuário e três fluxos completos |
| [Arquitetura](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Arquitetura)                 | Diagrama, camadas, banco e separação por funcionalidade       |
| [Motor de sugestões](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Motor-de-sugestoes)   | Quatro regras, cálculos, períodos e limites                   |
| [Execução local](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Execucao-local)           | Instalação, PostgreSQL e demonstração com dados fictícios     |
| [Testes e segurança](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Testes-e-seguranca)   | Testes, cobertura, pipeline, acesso e observabilidade         |

## O que o sistema entrega

- Cadastro, busca, edição, desativação e reativação de produtos.
- Registro, consulta e correção de vendas e despesas; remoção de despesas com confirmação.
- Quatro sugestões: preço igual ou abaixo do custo, margem bruta estimada baixa,
  peso das despesas na receita e queda de receita entre semanas.
- Indicadores, explicação dos cálculos, situação das análises e comparação
  Antes/Agora entre consultas dos mesmos períodos.
- Interface responsiva com formulários em modais, máscaras monetárias e estados
  de carregamento, erro e ausência de dados.

O motor é próprio, determinístico e executado no servidor. Não usa modelos
externos de IA ou previsões para decidir recomendações. Os critérios são
experimentais; não representam parâmetros validados para o setor.

O protótipo calcula **margem bruta estimada**, não lucro líquido. Não calcula
fluxo de caixa, sazonalidade ou desperdício e não comprova ganhos financeiros
reais. A execução desta versão é local, sem login e com restrições de acesso.

[Código-fonte](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios) · [README](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/blob/main/README.md)
