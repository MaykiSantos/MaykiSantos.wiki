Em alguns casos o desenvolvedor não pode ter acesso as informações de conexão com o banco de dados, como usuario e senha de acesso, ou por questões de segurança essas informações não devem ser expostas em linha de código da aplicação.

Neste tipo de cenário ao invés de utilizar as propriedades **spring.datasource.url**, **spring.datasource.username** e **spring.datasource.password** para realizar a conexão com o banco é possível utilizar o datasource do tomcat

A baixo vou especificar como configurar o datasources no Tomcat9 e como utiliza-lo na aplicação


## Configurar datasource

Acesse o local de instalação do Tomcat. Dentro da pasta acesse "conf\context.xml" e adicione o seguinte código no dentro da tag <Context></Context>


```
   <ResourceLink name="jdbc/NomeSuaConexao" 
                 global="jdbc/NomeSuaConexao" 
                 type="javax.sql.DataSource"/>
```

O resultado final será similar a isto:

![](https://raw.githubusercontent.com/MaykiSantos/MaykiSantos/main/img/image.png)

Acesse também o arquivo "conf\server.xml" e adicione o bloco de código a baixo dentro da tag <GlobalNamingResources></GlobalNamingResources>

```
	<Resource name="jdbc/NomeSuaConexao"
			  global="jdbc/NomeSuaConexao"
			  auth="Container"
			  type="javax.sql.DataSource" 
			  driverClassName="com.mysql.jdbc.Driver"
			  url="jdbc:mysql://localhost:3306/siap"
			  username="seuUsuarioBanco" 
			  password="suaSenhaBanco" 
			  maxTotal="20" 
			  maxIdle="10" 
			  maxWaitMillis="10000"/>
```
> #### Nota
> *maxTotal* - Número máximo de conexões de banco de dados no pool.
>
> *maxIdle* - Número máximo de conexões de banco de dados inativas para reter no pool. Defina como -1 para sem limite.
>
> *maxWaitMillis* - Tempo máximo de espera para que uma conexão de banco de dados fique disponível em ms. Defina como -1 para sem limite.
>
> *driverClassName* - Nome da Classe de conexão do driver. Pode mudar a depender do banco de dados ou de sua versão.
>
> *url* - url de conexão com o banco de dados.
>
> *name* - nome que identifica o resource.
>
> *global* - nome glocal que identifica o resource.
>
> *username* - usuário para conexão com o banco de dados.
>
> *password* - senha para conexão com o banco de dados.

O resultado final será similar a este:

![](https://raw.githubusercontent.com/MaykiSantos/MaykiSantos/main/img/image%20(1).png)

Após realizar essas configurações é preciso adicionar o driver de conexão com o banco dentro dentro da pasta "lib". No caso do siap é utilizado o banco de dados mysql 5.1 e seu driver pode ser encontrado [**aqui**](https://downloads.mysql.com/archives/c-j/) na versão 5.1.49.

Basta copiar a blioteca .jar e colar dentro da pasta

![](https://raw.githubusercontent.com/MaykiSantos/MaykiSantos/main/img/image%20(2).png)

## Utilizar datasource no siap

Acesse o arquivo "siap\API\src\main\resources\application-prod.properties", apague as propriedades **spring.datasource.url**, **spring.datasource.username** e **spring.datasource.password** e defina a propriedade **spring.datasource.jndi-name**.

|          propriedade           |                      descrição                                            |
|--------------------------------|---------------------------------------------------------------------------|
| spring.datasource.jndi-name    | permite especificar o datasource configurado no servidor da aplicação     |

o resultado final será similar a este:

![](https://raw.githubusercontent.com/MaykiSantos/MaykiSantos/main/img/image%20(3).png)




