# ML-AbaloneAge
Aplicação de Scikit learning (Random Forest) para predição de idade das conchas de abalone baseado em suas medidas:

Bibliotecas utilizadas (análise dos dados):

<img width="426" height="221" alt="image" src="https://github.com/user-attachments/assets/e8c54a7d-9579-4a79-a8f8-98e2959c6793" />

Fonte de Dados: https://www.kaggle.com/datasets/rodolfomendes/abalone-dataset


Descrição dos dados:

<img width="990" height="351" alt="image" src="https://github.com/user-attachments/assets/f7124dfd-052e-4fbf-9ff3-b96d32a82b92" />

<img width="267" height="298" alt="image" src="https://github.com/user-attachments/assets/c30fd74d-ceca-477d-bb6f-2275ba2e0915" />

Como a variável "Sex" é um objeto, criei um encoder para converté-la para numérico primeiro:

<img width="854" height="764" alt="image" src="https://github.com/user-attachments/assets/badd62c9-ce0f-468e-8bfd-4e347b1a4fa7" />

Feito isso, vamos a análise de outlayers:

<img width="1507" height="337" alt="image" src="https://github.com/user-attachments/assets/5f7066a7-7371-4c91-9d14-636ee68968c9" />

O pairplot mostra que temos muitos dados a serem filtrados, então vamos ao processo de tratamento desses dados removendo esses outlayers primeiro. Repeti o processo abaixo toda vez que senti necessidade de remover algum dado excedente.

<img width="1213" height="831" alt="image" src="https://github.com/user-attachments/assets/da14ee28-f9a6-4f49-854e-6635e4daaa70" />

Ao final, temos o seguinte cenário:

Original:

<img width="1176" height="313" alt="image" src="https://github.com/user-attachments/assets/16b2b2c8-38bd-4c01-8d33-48ebfeead4f8" />

Dados limpos:

<img width="1179" height="316" alt="image" src="https://github.com/user-attachments/assets/c5cf0be8-aaf3-4998-8393-0789065b25ad" />


Ok, uma vez tratados os dados, vamos ao modelo.

Bibliotecas Utilizadas:

<img width="760" height="303" alt="image" src="https://github.com/user-attachments/assets/253f8c3f-d9d1-41e3-8046-8cc54645ba0c" />

Antes de tudo, montei o heatmap com essas variáveis para entender se elas seriam o suficiente para predizer o valor final de "Age", porém o resultado não me foi muito satisfatório:

<img width="830" height="798" alt="image" src="https://github.com/user-attachments/assets/55e9ebd6-baac-461e-8d6d-dad579f3d12d" />

Considerando o resultado do heatmap, quis aproveitar mais os recursos do Scikit Learn, então decidi criar um pipeline com 5 diferentes modelos que a biblioteca possui, para comparar seus resultados no fim:

Nesse pipe usei 20% dos dados como test size:

<img width="1273" height="690" alt="image" src="https://github.com/user-attachments/assets/74243d81-8ced-4a80-a837-fe8ea750add8" />

<img width="939" height="374" alt="image" src="https://github.com/user-attachments/assets/93c671c5-97d9-4157-a87b-d1498a0f7035" />

Uma vez que dei fit nos modelos, o RMSE dos 5 modelos ficou semelhante, então decidi seguir com o Random Forest mesmo.

Usei o predict pra medir o valor do erro quadrático do modelo R²:
<img width="990" height="161" alt="image" src="https://github.com/user-attachments/assets/fe2c8285-6c10-4826-a6b7-5f65f98f3333" />

Com os dados que possuo em mãos, não foi um resultado muito satisfatório, nem chegou a 60%. Tentei criar algumas variáveis personalizadas na tentativa de encontrar relações ocultas nas variáveis (engenharia de feature), porém o resultado não se alterou de maneira satisfatória:

<img width="1190" height="328" alt="image" src="https://github.com/user-attachments/assets/c34df1b8-a508-4135-a9d2-1b73aa469f67" />

<img width="1364" height="852" alt="image" src="https://github.com/user-attachments/assets/9f777a57-d23b-45ac-8a34-261216e938fa" />

Ainda sim insisti em passar o modelo por todo o pipeline, dessa vez fazendo a predição usando o modelo de regressão linear e o Random Forest que tinha utilizado anteriormente. Resultado final, certa de 2~3% de melhora no resultado do nosso modelo.

<img width="1020" height="370" alt="image" src="https://github.com/user-attachments/assets/11787c8d-8839-4d15-84f9-cc4251366f19" />








