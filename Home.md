### Criação do projeto

obs: os passos a seguir consideram que o Java e o Maven estão instalados.

O projeto utiliza Maven para controle de versão, dependência e gerenciamento de módulos. Sua organização esta dividida em um modulo pai (ear) com vários filhos (web, ejb e tests). A seguir está listada a divisão e os comandos para criação de cada modulo:

- wm-logistics
 - wm-web

**Comandos:** 

**wm-logistics:** `mvn archetype:generate -DgroupId=br.com.walmart -DartifactId=wm-logistics -DinteractiveMode=false -DarchetypeGroupId=org.codehaus.mojo.archetypes -DarchetypeArtifactId=pom-root -DarchetypeVersion=RELEASE`

**wm-web:** `dentro de wm-logistics digitar: mvn archetype:generate -DgroupId=br.com.walmart -DartifactId=wm-web -DinteractiveMode=false -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=RELEASE`

Após criar os projetos volte para a pasta wm-ear e execute `mvn clean install`. Executado com sucesso, adicione as dependências de cada projeto (Spring, EJB, JPA, Neo4j) e execute novamente `mvn clean install`.

Se utiliza o eclipse, execute `mvn eclipse:eclipse` e o importe como um projeto normal java.