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

<img width="1507" height="337" alt="image" src="https://github.com/user-attachments/assets/5f7066a7-7371-4c91-9d14-636ee68968c9" />

Dados limpos:

<img width="1517" height="334" alt="image" src="https://github.com/user-attachments/assets/26b28553-4080-415d-994a-79ad6afcde8a" />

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




