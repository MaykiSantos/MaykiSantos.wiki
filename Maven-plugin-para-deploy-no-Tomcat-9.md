Normalmente para realizar o deploy de uma aplicação no Tomcat, temos que entrar em seu painel e realizar o upload manualmente do arquivo .war, esse processo é um pouco custoso e nem sempre temos acesso a esse painel em um ambiente de produção, para isso a própria Apache desenvolveu um plugin para automatizar o processo de deploy.

O plugin é o Tomcat 7 porém é possível utiliza-lo normalmente com o Tomcat 9.

## Configurando o Plugin

Para adicionar o plugin basta adicionar o bloco de código abaixo no arquivo pom.xml do seu projeto.
```
<build>
	<plugins>
		<plugin>
			<groupId>org.apache.tomcat.maven</groupId>
			<artifactId>tomcat7-maven-plugin</artifactId>
			<version>2.2</version>
			<configuration>
				<url>http://localhost:8080/manager/text</url>
				<server>servidor_teste</server>
				<path>/SIAP-WEB</path>
			</configuration>
		</plugin>
	</plugins>
</build>
```
> *`<url>`* = Endereço do servidor Tomcat, o path /manager/text é padrão para o processo de deploy.
>
> *`<server>`* = É o ID do servidor que vamos configurar a seguir no arquivo settings.xml do Maven.
>
> *`<path>`* = Path de deploy do projeto, normalmente utilizamos o mesmo nome do artifactId

## Configurando credenciais do tomcat

Primeiramente é necessário configurar a instalação do Maven informando as credenciais de acesso do Tomcat para que o deploy seja possível. Isso é feito no arquivo settings.xml dentro da pasta do Maven oculta .m2. A localização varia dependendo do sistema operacional:

* No Windows: C:\Users\usuario\.m2
* No Linux: /home/usuario/.m2

Dentro desta pasta, se não existir, crie o arquivo settings.xml conforme abaixo:

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
https://maven.apache.org/xsd/settings-1.0.0.xsd">
                      
    <servers>
      <server>
        <id>servidor_producao</id>
        <username>admin</username>
        <password>123456</password>
      </server>
    </servers>
</settings>
```
> *`<id>`* = nome qualquer que será utilizado para referenciar a configuração posteriormente.
>
> *`<username>`* = usuário de acesso do tomcat.
>
> *`<password>`* = senha de acesso do tomcat.

**Importante: o usuário deve estar configurado com a role manager-script no arquivo tomcat-users.xml**

## configurando usuários do tomcat

Acesse a pasta de instalação do tomcat e abra o arquivo "conf\tomcat-users.xml". Dentro da tag <tomcat-users> adicione o seguinte código.
```
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <user username="admin" password="123456" roles="manager-gui,manager-script"/>
```
## Tomcat executado em máquina externa da rede
Caso o servidor do tomcat esteja sendo executado em outra máquina é necessário alterar o arquivo "webapps/manager/META-INF/context.xml". Este arquivo contém uma expressão regular que determina quais endereços IP têm permissão para realizar o deploy remoto e, por padrão, somente localhost é permitido

```
<Context antiResourceLocking="false" privileged="true" >
  <CookieProcessor className="org.apache.tomcat.util.http.Rfc6265CookieProcessor"
                   sameSiteCookies="strict" />
  <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
  <Manager sessionAttributeValueClassNameFilter="java\.lang\.(?:Boolean|Integer|Long|Number|String)|org\.apache\.catalina\.filters\.CsrfPreventionFilter\$LruCache(?:\$1)?|java\.util\.(?:Linked)?HashMap"/>
</Context>
```
Altere o atributo **allow** para que ele corresponda a algo similar a isto:

`allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1|192.168.1.16"`

onde o valor de 192.168.1.16 deve ser substituído pelo IP da máquina que terá permissão de realizar o deploy.

|   Comando            |     Descrição       |
|----------------------|---------------------|
| mvn tomcat7:deploy   | Implante um WAR no Tomcat.      |
| mvn tomcat7:redeploy | Reimplante um WAR no Tomcat.      |
| mvn tomcat7:undeploy | Remova a implantação de um WAR do Tomcat.      |

documentação do plugin [AQUI](https://tomcat.apache.org/maven-plugin-2.1/tomcat7-maven-plugin/plugin-info.html)


***fontes:***
* https://medium.com/dev-log/da-ide-direto-para-o-servidor-deploy-autom%C3%A1tico-no-tomcat-atrav%C3%A9s-do-maven-9845d7f49272
* https://www.ti-enxame.com/pt/eclipse/eclipse-ao-implantar-no-tomcat-remoto/1072953527/
* https://helpdev.com.br/2019/07/09/tomcat-maven-maven-plugin-para-deploy-no-tomcat-9/
 
