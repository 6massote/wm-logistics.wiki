### Criação do projeto

obs: os passos a seguir consideram que o Java e o Maven estão instalados.

O projeto utiliza Maven para controle de versão, dependência e gerenciamento de módulos. Sua organização esta dividida em um modulo pai (ear) com vários filhos (web, ejb e tests). A seguir está listada a divisão e os comandos para criação de cada modulo:

- wm-ear
 - wm-web
 - wm-ejb
 - wm-tests

**Comandos:** 

wm-ear: `mvn archetype:generate -DgroupId=br.com.wallmart -DartifactId=wm-ear -DarchetypeArtifactId=org.codehaus.mojo.archetypes:pom-root -DinteractiveMode=false`

wm-web: `dentro de wm-ear digitar: mvn archetype:generate -Dbr.com.wallmart -DartifactId=wm-web -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false`

wm-ejb: `dentro de wm-ear digitar: mvn archetype:generate -DgroupId=br.com.wallmart -DartifactId=wm-ejb -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false`

wm-tests: `dentro de wm-ear digitar: mvn archetype:generate -DgroupId=br.com.wallmart -DartifactId=wm-tests -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false`

Após criar os projetos volte para a pasta wm-ear e execute `mvn clean install`. Executado com sucesso, adicione as dependências de cada projeto (Srping, EJB, JPA, Neo4j) e execute novamente `mvn clean install`.

Se utiliza o eclipse, execute `mvn eclipse:eclipse -Dwtpversion=2.0` e o importe como um projeto normal java.