📊 **Projeto de Análise de Churn com Power BI**

Finalizei mais um projeto do meu portfólio de análise de dados: um dashboard desenvolvido no Power BI para investigar o cancelamento de clientes (*Customer Churn*) em uma empresa de telecomunicações.

Utilizando a base **Telco Customer Churn**, disponibilizada no Kaggle, busquei identificar padrões de comportamento associados ao cancelamento, explorando características dos clientes, tempo de relacionamento, modalidades de contrato, formas de pagamento e serviços contratados.

A análise identificou uma taxa geral de cancelamento de **26,54%**. Ao investigar esse resultado, observei que o churn está mais concentrado entre clientes com menor tempo de relacionamento. Aqueles com até um ano de contrato apresentam uma taxa de cancelamento de **47,44%**, enquanto entre os clientes com cinco a seis anos de relacionamento esse percentual cai para **6,61%**.

Esse comportamento também aparece na análise conjunta do tempo de relacionamento e da modalidade contratual: clientes recentes com contratos mensais representam **51,35% do total de cancelamentos**. O resultado evidencia uma concentração de churn entre consumidores que ainda não estabeleceram um relacionamento de longo prazo com a empresa.

Outro achado relevante está relacionado aos valores cobrados. Em todas as modalidades de contrato, os clientes que cancelaram apresentaram mensalidades médias superiores às dos clientes ativos. Essa diferença aumenta conforme o prazo contratual: parte de **18,80% nos contratos mensais** e chega a **44,60% nos contratos de dois anos**.

Na análise do perfil dos consumidores, os clientes idosos e aqueles que não possuem dependentes apresentaram maiores taxas de cancelamento. Quanto às formas de pagamento, o *Electronic Check* se destacou com uma taxa de churn de **45,29%**, consideravelmente superior à taxa geral.

Por fim, a análise dos serviços contratados revelou que clientes com maior quantidade de serviços adicionais tendem a apresentar menores taxas de cancelamento. Entretanto, os consumidores que contratam serviços de streaming apresentam taxas próximas de **38%**, tanto para Streaming TV quanto para Streaming Movies. Também foi observado que aproximadamente **78% dos clientes possuem algum plano de internet**.

Em conjunto, os resultados apontam que o cancelamento está especialmente concentrado entre clientes recentes, com contratos mensais e determinadas características de consumo e pagamento. Também sugerem que o maior tempo de relacionamento e a contratação de mais serviços adicionais estão associados a uma menor ocorrência de churn.

**🛠️ Ferramentas utilizadas:**
- Power BI
- DAX
- Power Query

**🔗 Acesse o projeto:**

📊 **Dashboard interativo:**  
https://app.powerbi.com/view?r=eyJrIjoiZjMwNWRiOGMtYmRiZS00YzM2LWIxNzgtODM3YTM2NGMwMGMxIiwidCI6IjEzYTFmMjU2LWVlODQtNGFkNi04NjAyLTM2M2ZkYzIzN2JkNyJ9

💻 **Repositório no GitHub:**  
https://github.com/charlitonSN/telco-customer-churn

📁 **Base de dados (Kaggle):**  
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

O desenvolvimento desse projeto contribuiu para aprofundar meus conhecimentos em análise exploratória, modelagem de dados, criação de indicadores e visualização de informações, reforçando a importância de investigar os dados antes de apresentar conclusões.

#PowerBI #AnaliseDeDados #DataAnalytics #BusinessIntelligence #DAX #PowerQuery #GitHub #Portfolio