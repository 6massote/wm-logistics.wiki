Para o desenvolvimento do sistema de logística foram escolhidas algumas tecnologias para atender os requisitos funcionais e não funcionais especificados. 

Para atender os requisitos de exposição de WebServices, a aplicação foi desenvolvida utilizando a linguagem Java e o Framework MVC Spring4. A escolha destas tecnologias se deve a possibilidade de criar uma arquitetura robusta e padronizada para aplicação de logística. O Spring na versão 4 nos oferece muitos recursos para trabalhar com WebServices REST tanto no formato JSON quanto XML. Para esta aplicação utilizamos JSON.

Para atender o requisito de que as rotas deveriam estar persistidas, foi utilizado o bando de dados NoSQL Neo4j. A motivação maior para a utilização do banco de dados Neo4j foi devido a capacidade de processamento e resolução de rotas com uma melhor performance comparada a implementações "caseiras" de algoritmos como o Caixeiro Viajante. Isso se deve a sua implementação utilizando grafos e a persistencia não relacional NoSQL.

Com a escolha do bando de dados Neo4j e sua arquitetura de grafos, conseguimos representar facilmente o formato de malha logística, onde cada Nó representa uma Cidade e a ligação entre cada Nó possui um valor associado (distance ou weight) que é a sua distancia. Armazenando as cidades (Nós) e a distancia entre cada uma delas, conseguimos aplicar o algoritmo 'shortestPath' no Neo4j nos retornando o caminho com menor distancia, seja passando por um ou mais nós.

Foram desenvolvidos teste de integração e aceitação para garantir que os WebServices estejam funcionando corretamente.
