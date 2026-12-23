# Análise de Churn – Telco Customer Churn

## Sobre o projeto

Este projeto tem como objetivo analisar o cancelamento de clientes (*Customer Churn*) de uma empresa de telecomunicações, utilizando o Power BI para explorar o perfil dos consumidores, as características dos contratos, as modalidades de pagamento e os serviços contratados.

A análise busca identificar padrões associados ao cancelamento e compreender quais grupos de clientes apresentam maior propensão a encerrar seus contratos.

## Base de dados

A base utilizada foi **Telco Customer Churn**, disponibilizada no Kaggle:

[Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

O conjunto de dados contém informações sobre clientes, tempo de relacionamento com a empresa, valores cobrados, modalidades de contrato, formas de pagamento e serviços de telecomunicações contratados.

## Principais resultados

### 1. Visão geral do cancelamento

A taxa geral de cancelamento identificada na base foi de **26,54%**, indicando que aproximadamente um em cada quatro clientes encerrou seu relacionamento com a empresa.

Outro resultado relevante é que os clientes que cancelaram apresentaram mensalidades médias superiores às dos clientes ativos em todas as modalidades de contrato. Essa diferença aumenta conforme o prazo contratual se torna maior:

- **Contrato mensal:** diferença de 18,80%.
- **Contrato de um ano:** diferença intermediária.
- **Contrato de dois anos:** diferença de 44,60%.

Esse resultado indica uma associação entre mensalidades mais elevadas e o cancelamento, observada em todas as modalidades contratuais.

### 2. Perfil dos clientes

A análise das características dos consumidores mostrou que os clientes idosos e aqueles que não possuem dependentes apresentam maiores taxas de cancelamento.

Esses resultados ajudam a identificar segmentos que merecem atenção em estratégias de retenção, embora não permitam afirmar que essas características, isoladamente, provoquem o cancelamento.

### 3. Tempo de relacionamento

O tempo de permanência do cliente na empresa apresenta uma relação inversa com a taxa de cancelamento: quanto maior o tempo de relacionamento, menor a taxa observada.

- **Clientes com até 1 ano de relacionamento:** taxa de cancelamento de 47,44%.
- **Clientes com 5 a 6 anos de relacionamento:** taxa de cancelamento de 6,61%.

Também foi identificada uma concentração expressiva de cancelamentos entre clientes recentes e com contratos mensais. Esse grupo representa **51,35% do total de clientes que cancelaram**, evidenciando a importância do período inicial do relacionamento e da modalidade contratual na análise do churn.

### 4. Modalidade de pagamento

A modalidade **Electronic Check** apresentou a maior taxa de cancelamento, de **45,29%**, destacando-se em relação às demais formas de pagamento.

Esse resultado aponta uma associação relevante entre a modalidade de pagamento utilizada e o comportamento de cancelamento dos clientes.

### 5. Serviços contratados

A quantidade de serviços adicionais contratados também apresentou uma relação importante com o cancelamento: clientes que possuem mais serviços adicionais tendem a apresentar menores taxas de churn.

Esse padrão sugere que um maior nível de utilização dos serviços da empresa pode estar associado a um relacionamento mais duradouro com os clientes.

Entretanto, os clientes que contratam serviços de streaming apresentaram taxas de cancelamento mais elevadas, próximas de **38%**, tanto para Streaming TV quanto para Streaming Movies.

Além disso, aproximadamente **78% dos clientes possuem algum plano de internet**, demonstrando a ampla participação desse serviço na base analisada.

## Conclusão

A análise evidencia que o cancelamento de clientes não está distribuído de maneira uniforme entre os segmentos avaliados. Os maiores índices estão associados a clientes com pouco tempo de relacionamento, contratos mensais, mensalidades mais elevadas e pagamento por Electronic Check.

Por outro lado, clientes com maior tempo de permanência e que contratam mais serviços adicionais apresentam menores taxas de cancelamento.

Os resultados reforçam a importância de acompanhar especialmente os clientes nos primeiros meses de relacionamento, além de investigar as características dos contratos, os valores cobrados e os serviços utilizados.

## Ferramentas utilizadas

- **Power BI:** tratamento, modelagem e visualização dos dados.
- **DAX:** criação de medidas e indicadores para análise do churn.
- **Power Query:** preparação e transformação dos dados.

## Relatório

O dashboard desenvolvido está disponível no arquivo PDF deste repositório, contendo três páginas de análise:

1. Visão geral do cancelamento.
2. Perfil dos clientes.
3. Análise dos serviços contratados.