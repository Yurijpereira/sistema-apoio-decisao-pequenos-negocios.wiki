# Motor de sugestões

O destaque do VisãoAtiva é transformar registros em sugestões compreensíveis.
O motor próprio fica em `server/decision/`: recebe dados preparados pelo serviço,
calcula indicadores e aplica regras determinísticas. Mesmos dados e mesma data
de referência produzem os mesmos resultados. Não utiliza um modelo externo de IA.

## Cálculos

| Indicador                 | Fórmula                                                     |
| ------------------------- | ----------------------------------------------------------- |
| Receita                   | Soma de quantidade × preço unitário histórico               |
| Custo estimado das vendas | Soma de quantidade × custo unitário histórico               |
| Margem bruta estimada     | (receita − custo estimado das vendas) ÷ receita × 100       |
| Despesas/receita          | despesas registradas ÷ receita × 100                        |
| Variação de receita       | (receita atual − receita anterior) ÷ receita anterior × 100 |

Valores monetários usam centavos inteiros, evitando imprecisões de ponto flutuante
nas operações básicas. Gatilhos percentuais usam comparações inteiras com `BigInt`;
arredondar o percentual para exibição não muda a decisão. Divisões sem base válida
ficam indisponíveis em vez de serem apresentadas como zero.

## Quatro regras

| Regra              | Quando gera sugestão                                                                                            | Base                                                      |
| ------------------ | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| `BELOW_COST`       | Preço atual menor ou igual ao custo unitário de produto ativo                                                   | Cadastro atual, sem depender de vendas ou período         |
| `LOW_MARGIN`       | Margem bruta estimada abaixo de 25%, receita positiva e pelo menos três registros de venda do produto na semana | Vendas históricas agrupadas por produto                   |
| `EXPENSE_PRESSURE` | Despesas iguais ou superiores a 60% da receita positiva, com venda e categoria de despesa registradas           | Totais da semana; identifica a categoria de maior despesa |
| `SALES_DROP`       | Receita cai pelo menos 20%, com três registros de venda em cada semana e receita anterior de pelo menos R$ 100  | Dois períodos consecutivos de sete dias                   |

Os limiares e mínimos são **experimentais**. Três registros não significam três
unidades nem garantem representatividade estatística. R$ 100 evita comparações
com uma base pequena no protótipo; não é uma necessidade matemática nem meta
comercial. Não há calibração setorial ou comprovação de utilidade em uso real.

Exemplos de fronteira: margem de 25% não gera `LOW_MARGIN`; despesas de 60% geram
`EXPENSE_PRESSURE`; queda de exatamente 20% gera `SALES_DROP`, se os demais
requisitos estiverem atendidos. Uma semana sem vendas não é automaticamente
classificada como queda de 100%: o mínimo de registros precisa ser atendido.

Cada sugestão apresenta motivo, evidências, ação sugerida e limitações. O aviso
de preço usa o cadastro atual; os cálculos históricos usam valores preservados
nas vendas. Alterar o cadastro pode remover `BELOW_COST` sem remover uma sugestão
de margem referente a vendas antigas.

Na tela Produtos há também um aviso demonstrativo de margem calculada com os
valores atuais do cadastro (`evaluateLowMargin`, em `server/decision/rules.ts`).
Ele não descreve vendas realizadas e não substitui a regra histórica da Visão geral.

## Por que o filtro usa dois períodos

A data escolhida é o último dia de sete dias consecutivos. Selecionar
14/10/2026 analisa 08–14/10 e compara com 01–07/10, com datas inclusivas. Não são
necessariamente semanas de segunda a domingo. O padrão é ontem em São Paulo.

A data atual da análise (`asOfDate`) é definida pelo servidor, não pelo usuário.
As três regras históricas exigem período encerrado e confirmação manual de que
os registros dos dois períodos foram conferidos, completos e comparáveis.
A confirmação não comprova completude, não é restaurada e não autoriza o motor
a inventar registros ausentes.

Sem confirmação ou com período aberto, os totais continuam visíveis, mas as regras
históricas aguardam. `BELOW_COST` pode continuar aparecendo porque não depende
dessas condições. Portanto, um aviso de cadastro com indicadores da semana
vazios não é uma contradição.

## Duas comparações diferentes

- **Entre semanas:** a regra de queda compara a semana selecionada com a anterior.
- **Entre consultas:** “O que mudou desde a última consulta” compara relatórios
  confirmados dos mesmos períodos e mesma data de referência do servidor.

O Antes/Agora usa `sessionStorage` da mesma aba e origem, por até duas horas.
A primeira consulta confirmada estabelece a referência; a próxima mostra as
diferenças. Mudar a data descarta a referência. Voltar dos registros mantém o
período pelos links, mas exige conferir e confirmar novamente. Não há armazenamento
de consultas no backend, e fechar a aba não desfaz as operações persistidas.

## Limites e interpretação

A situação da análise distingue atenção, critério não atingido, dados
insuficientes, análise parcial, confirmação pendente e período aberto. Ausência
de alerta não comprova saúde financeira; uma sugestão ausente no comparativo
não comprova que um problema real foi resolvido.

Custos unitários e despesas podem se sobrepor. O sistema não soma/subtrai ambos
para concluir lucro líquido ou prejuízo. Não identifica sazonalidade, desperdício,
causa da queda ou efeito causal de uma recomendação. Corrigir dados fictícios
mostra recálculo, não ganho financeiro real.

A análise admite até 100 produtos vendidos na semana e 100 avisos do cadastro.
Excesso ou totais fora dos limites seguros são rejeitados, sem relatório parcial
silencioso.

[Regras no código](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/blob/main/server/decision/period-rules.ts) · [Coordenador](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/blob/main/server/decision/suggestions.ts) · [Início](https://github.com/Yurijpereira/sistema-apoio-decisao-pequenos-negocios/wiki/Home)
