# *Análise exploratória de dados de Crédito com SQL*

# *Os dados*

Estes dados correspondem a dados de clientes de uma banco e possui as seguintes colunas: 
    
* idade = idade do cliente
* sexo = sexo do cliente (F ou M)
* dependentes = número de dependentes do cliente
* escolaridade = nível de escolaridade do clientes
* salario_anual = faixa salarial do cliente
* tipo_cartao = tipo de cartao do cliente
* qtd_produtos = quantidade de produtos comprados nos últimos 12 meses
* iteracoes_12m = quantidade de iterações/transacoes nos ultimos 12 meses
* meses_inativo_12m = quantidade de meses que o cliente ficou inativo
* limite_credito = limite de credito do cliente
* valor_transacoes_12m = valor das transações dos ultimos 12 meses
* qtd_transacoes_12m = quantidade de transacoes dos ultimos 12 meses

#A Tabela foi criada no AWS Athena junto com S3 Bucket, com uma amostra dos dados disponibilizados em: 
https://github.com/andre-marcos-perez/ebac-course-utils/tree/main/dataset
    
    **Exploraração dos dados**
    
    Para compreender os conjunto ed dados presentes nesta amostragem, iniciou-se as seguintes consultas:
        
        * Quantidade de informações na base de dados?
        
          Query: SELECT count(*) FROM credito 
                
          Reposta: 2564 linhas     
            
Obs: Essa quantidade de linhas não corresponde a quantidade total presente na Base de Dados original. Optou-se or uma partição dos dados, tendo em vista 
    a plataforma de análise de dados, possui encargos financeiro para grandes conjuntos de dados. 
    
    * Quais os dados existente na base de dados?
      Query: SELECT * FROM credito LIMIT 10;
![Exploração dados](https://user-images.githubusercontent.com/114485168/192608418-89000341-0c9d-4be9-bc01-a3275e12c12d.PNG)
Obs: É possível observar a existência de de dados nulos no conjunto de dados, representado pelo valor "na".

* Quais os tipo de cada dado?
  Query: DESCRIBE credito

![decrição de dados](https://user-images.githubusercontent.com/114485168/192608784-c4ec3ac1-c515-4965-85bc-d5a682b58f95.PNG)

 * Quais os tipos de escolaridade presente no dataset?
   Query: SELECT DISTINCT escolaridade FROM credito

![escolaridade](https://user-images.githubusercontent.com/114485168/192609686-e8b2f993-7b09-4af6-ba99-3f95177be1c6.PNG)

* Quais são os tipos de estado_civil presente no dataset?
  Query: SELECT DISTINCT estado_civil FROM credito

![estado_civil](https://user-images.githubusercontent.com/114485168/192610337-2c95843a-57f7-4019-b4e7-967afaee345d.PNG)

* Quais são os valores correspondentes de salario_anual disponíveis no dataset?
Query: SELECT DISTINCT salario_anual FROM credito

![slario anual](https://user-images.githubusercontent.com/114485168/192610728-d6b1c6b8-ad25-4d02-b1c4-dfe669a31a49.PNG)

* Quais são os tipos de cartão disponíveis no dataset?
  Query: SELECT DISTINCT tipo_cartao FROM credito

![tipo_cartao](https://user-images.githubusercontent.com/114485168/192611088-68896df5-8ddb-4409-8adb-dba4fa2ac8fe.PNG)

