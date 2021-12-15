Para rodar uma aplicação feita utilizando Spring em uma VPS é necessário fazer algumas configurações. As etapas para configurar a sua aplicação podem ser encontradas [AQUI](https://docs.spring.io/spring-boot/docs/current/reference/html/deployment.html#deployment.installing.nix-services.script-customization.when-running.conf-file), na documentação do spring, porem algumas etapas não são claras.

Antes de compilar o projeto é necessário modificar uma dependência no arquivo pom.xml
~~~
<plugins>
	<plugin>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-maven-plugin</artifactId>
		<configuration>
			<executable>true</executable>
		</configuration>
	</plugin>
</plugins>
~~~~
o bloco <executable>true</executable> informa ao spring que ele deve gerar um arquivo executável para sistemas Unix.

Agora você pode compilar o seu projeto. Para execute o terminal e navegue até a pasta raiz do projeto dentro da pasta raiz execute o seguinte comando

~~~
mvn clean package
~~~
quando o comando terminar de rodar você terá a seguinte tela de sucesso.

![](https://raw.githubusercontent.com/MaykiSantos/MaykiSantos/main/img/sucesso-cmd.png)

dentro do seu projeto existe uma parta chamada "target" dentro dela é possível encontrar o projeto compilado, o único arquivo que vai nos importar é o arquivo .jar. Faça o upload deste arquivo para o seu servidor VPS. Dê permissão para que o usuário possa executa o arquivo.

~~~
chmod u+x meuProjeto.jar
~~~

Agora vamos configurar o nosso .service usando o systemd. Já dentro do sistema de arquivos da VPS navegue até a pasta /etc/systemd/system e crie um arquivo com a extensão .service, no meu caso criei o arquivo ApiAluraChallenge.service, o ideal é colocar o mesmo nome da sua aplicação para facilitar a identificação.

![](https://raw.githubusercontent.com/MaykiSantos/MaykiSantos/main/img/diretorio-do-service.png)

Dentro do arquivo .service criado cole o seguinte código.

~~~
[Unit]
Description=API_alura_challenge-V1
After=syslog.target

[Service]
User=root
ExecStart=/opt/projetoSpring/API_alura_challenge-V1.jar --spring.profiles.active=prod
EnvironmentFile=/opt/projetoSpring/variaveisApiAlura
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
~~~
Os campos destacados em devem ser alterados para que correspondam ao seu projeto.

> * **Description -** deve ser adicionado uma breve descrição para identificar o seu projeto
> * **ExecStart -** o caminho até o seu arquivo .jar
> * **--spring.profiles.active -** define o profile que será utilizado na aplicação, esse campo é opcional e pode ser removido
> * **EnvironmentFile -** aponta para o arquivo onde são configuradas as suar variáveis de ambiente. Essa opção pode ser removida caso a aplicação não utilize variáveis de ambiente.

Caso a sua aplicação utilize variáveis de ambiente para definir alguma configuração basta criar um arquivo sem extensão e dentro dele destacar as variáveis e seus valores, como mostrado na imagem a baixo.

![](https://raw.githubusercontent.com/MaykiSantos/MaykiSantos/main/img/variaveis-de-ambiente.png)

_Lembre-se de adicionar esse arquivo na propriedade EnvironmentFile no seu .service_

Salve o arquivo e execute o comando a baixo no terminal para atualizar a lista de serviços do sistema.

~~~
systemctl daemon-reload
~~~

Agora execute o comando

~~~
systemctl enable ApiAluraChallenge.service
~~~

O campo em destacado deve ter o mesmo nome do arquivo .service que você criou. Esse comando serve para habilitar a inicialização do serviço sempre que a máquina virtual for iniciada. Execute o comando a baixo para inicializar o serviço

~~~
systemctl start ApiAluraChallenge.service
~~~

***

 você pode usar o seguinte comando para gerenciar os seus serviços

| comando                       |          descricao
|-------------------------------|---------------------------------------------------|
| systemctl start nomeServiço   | Inicia serviço                                    |
| systemctl stop nomeServiço    | Para serviço                                      |
| systemctl restart nomeServiço | Reinicia serviço                                  |
| systemctl status nomeServiço  | Mostra o status do serviço                        |
| systemctl enable nomeServiço  | Inicia serviço junto com o boot do sistema        |
| systemctl disable nomeServiço | Desabilita serviço junto com o boot do sistema    |



