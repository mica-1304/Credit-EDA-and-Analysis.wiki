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

Obs: Nos campos escolaridade, estado_civil e salario_anual, observou-se a existência de valores nulos, que serão tratados na análise de dados. 

* Quais são os tipos de cartão disponíveis no dataset?
  Query: SELECT DISTINCT tipo_cartao FROM credito

![tipo_cartao](https://user-images.githubusercontent.com/114485168/192611088-68896df5-8ddb-4409-8adb-dba4fa2ac8fe.PNG)

# *Análise de Dados*

Após a realização da exploração dos dados, será iniciado a análise dos dados e apresentação de insights a partir das informações pertencentes a esse dataset. O primeiro dado a ser explorado, refere-se a comparação das informações dos clientes entre sexo.

Primeiramente, vamos buscar o quantitativo de clientes masculinos e femininos.
Query: select count(*), sexo from credito group by sexo

![clientes por sexo](https://user-images.githubusercontent.com/114485168/192615353-c8d1d907-fd42-43c0-9d6e-9fdc491ef532.PNG)
 Através desta primeira consulta, é possível identificar que maioria dos clientes são do sexo masculino. 

No que diz a respeito da idade deles, podemos identificar a média de idade, e a menor e maior idade dos clientes deste dataset. Vamos utilizar a query:select avg(idade) as media_idade, min(idade) as min_idade, max(idade) as max_idade, sexo from credito group by sexo
 
![média por idade](https://user-images.githubusercontent.com/114485168/192616350-7c33eaaf-7477-4286-ad8c-6c211c4cf4a2.PNG)

Através desta consulta,  foi possível identificar pouca diferença entre a média e a mínima de idade. No que diz a respeito da idade máxima entre os sexos, a diferença foi de apenas 6 anos. 

Para identificar a média de limite por sexo e faixa etária, foi utilizada a seguinte query:select  avg(limite_credito) as media_limite, sexo, salario_anual from credito where salario_anual != 'na' group by sexo, salario_anual order by media_limite desc

![MEDIA DE LIMITE](https://user-images.githubusercontent.com/114485168/192620787-90843e22-fb70-40a5-97a8-559fe4257946.PNG)

Com isso, temos a informação que o sexo feminino são que possui menor salário anual e consequentemente, os menores limites. 

Sobre a média de idade a partir do sexo e salário anual, foi elaborada a seguinte query: select avg(idade) as media_idade, sexo, salario_anual from credito where salario_anual != 'na' group by sexo, salario_anual order by avg(idade) desc

A partir desta query tivemos o seguinte resultado: 

![media idade e salario anual](https://user-images.githubusercontent.com/114485168/192623378-ae55136b-eedc-4812-a604-ad510001b4d6.PNG)

Através deste resultado observou que:
* Mulheres com a mesma média de idade dos homens, possuem salário anual menor que dos homens;
* A menor média de idade é do sexo masculino;
* Faixas salariais maiores($80k-$120k e +$120K) são correspondentes ao sexo masculino;
* Mulheres possuem maior média de idade(47) e máximo de $40k-$60K de salário anual;
* Homens com a média de idade = 47, possui salario anual o dobro do valor que o sexo feminino.

Outro dado que comprova a divergência de valores do salario anual, refere-se a escolaridade. Por meio da query: select  escolaridade, sexo, salario_anual 
from credito where escolaridade != 'na' and salario_anual != 'na' and escolaridade in('doutorado','mestrado')
group by sexo, escolaridade, salario_anual nos revelou o seguinte cenário:

![escolaridade e salario](https://user-images.githubusercontent.com/114485168/192629684-2124c5fb-4957-4981-bd9e-116fab437cf5.PNG)

A partir destes dados, observou-se que as mulheres mesmo tendo formação igual a do sexo masculino, recebe valores de salários muito inferiores que do sexo masculino. 

#  Conclusões

Essas foram algumas análises extraídas do dataset de crédito.
 Observou alguns insights interessantes:
* As mulheres mesmo com escolaridade igual, recebem salários menores que os homens;
* O público masculino é predominante neste dataset de clientes;
* Homens recebem salários maiores que as mulheres em menor idade;
* As mulheres possuem menores limites;
* As  médias de idades entre sexos são próxima ou similares;
* Não existe salário maior que $60K para o sexo feminino;
* Os limites não possuem relação com escolaridade e idade.

* **Através desta análise de dados desvelou que ainda há desigualdade salariais entre sexos, e um estudo mais aprofundado poderia apresentar mais elementos que comprovem que essa ação ainda é muito presente nos dias atuais**.




 

