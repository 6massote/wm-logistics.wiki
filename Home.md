### Criação do projeto

obs: os passos a seguir consideram que o Java e o Maven estão instalados.

O projeto utiliza Maven para controle de versão, dependência e gerenciamento de módulos. Sua organização esta dividida em um modulo pai (ear) com vários filhos (web, ejb e tests). A seguir está listada a divisão e os comandos para criação de cada modulo:

- wm-ear
 - wm-web
 - wm-ejb
 - wm-tests

**Comandos:** 

**wm-logistics:** `mvn archetype:generate -DgroupId=br.com.wallmart -DartifactId=wm-logistics -DinteractiveMode=false -DarchetypeGroupId=org.codehaus.mojo.archetypes -DarchetypeArtifactId=pom-root -DarchetypeVersion=RELEASE`

**wm-web:** `dentro de wm-logistics digitar: mvn archetype:generate -DgroupId=br.com.wallmart -DartifactId=wm-web -DinteractiveMode=false -DarchetypeGroupId=org.codehaus.mojo.archetypes -DarchetypeArtifactId=webapp-javaee6 -DarchetypeVersion=RELEASE`

**wm-ejb:** `dentro de wm-logistics digitar: mvn archetype:generate -DgroupId=br.com.wallmart -DartifactId=wm-ejb -DinteractiveMode=false -DarchetypeGroupId=org.codehaus.mojo.archetypes -DarchetypeArtifactId=ejb-javaee6 -DarchetypeVersion=RELEASE`

**wm-ear:** `dentro de wm-logistics digitar: mvn archetype:generate -DgroupId=br.com.wallmart -DartifactId=wm-ear -DinteractiveMode=false -DarchetypeGroupId=org.codehaus.mojo.archetypes -DarchetypeArtifactId=ear-javaee6 -DarchetypeVersion=RELEASE`

**wm-tests:** `dentro de wm-logistics digitar: mvn archetype:generate -DgroupId=br.com.wallmart -DartifactId=wm-tests -DinteractiveMode=false -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=RELEASE`

Após criar os projetos volte para a pasta wm-ear e execute `mvn clean install`. Executado com sucesso, adicione as dependências de cada projeto (Srping, EJB, JPA, Neo4j) e execute novamente `mvn clean install`.

Se utiliza o eclipse, execute `mvn eclipse:eclipse -Dwtpversion=2.0` e o importe como um projeto normal java.