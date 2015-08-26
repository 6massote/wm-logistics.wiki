Este projeto possui algumas dependências para a execução da aplicação. Como servidor de aplicação foi utilizado o JBoss Wildfly e para Banco de Dados foi utilizado o banco de dados NoSQL (Graph NoSQL) Neo4j.

Para execução, devemos fazer o deploy da aplicação no JBoss e estar com o Neo4j em execução. As urls e configs para cada dependências estão a seguir:

**JBoss Wildfly**

Não existe um processo burocrático para execução. Apenas faça o deploy da aplicação utilizando o mvn wildfly:deploy.

**Neo4j**

O Neo4j precisa estar sendo executado na URL `http://localhost:7474/browser/`, com o usuário `neo4j` e senha `neo4j`. 

A execução dos testes de integração, aceitação e unitários também necessitam que ambas as dependências estejam sendo executadas. Poderiam ser feitas algumas melhorias quanto a execução dos testes, tais como: utilização de um servidor (Jetty) e a execução do Neo4j standalone apenas no ambiente de teste.

**Comandos passo a passo para build, teste e execução da aplicação**

> **Start do Jboss via linha de comando ou IDE:** JBOSS_HOME/bin/standalone.sh 

> **Start do Neo4j via linha de comando:** NEO4J_HOME/bin/neo4j start

> **Build do projeto sem testes:** mvn clean install -DskipTests

> **Deploy do projeto:** mvn wildfly:deploy

> **Build do projeto executando testes:** mvn clean install

Se tudo estiver ok, passamos para o passo de Teste de Aplicação utilizando os WebServices.
