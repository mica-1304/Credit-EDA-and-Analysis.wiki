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
![Exploracao dados](https://user-images.githubusercontent.com/114485168/192608418-89000341-0c9d-4be9-bc01-a3275e12c12d.PNG)
Obs: É possível observar a existência de de dados nulosno conjunto de dados, representado pelo valor "na".

* Quais os tipo de cada dado?
  Query: DESCRIBE credito

![decrição de dados](https://user-images.githubusercontent.com/114485168/192608784-c4ec3ac1-c515-4965-85bc-d5a682b58f95.PNG)

    
