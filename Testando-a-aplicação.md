Os endpoints, para os WebServices sugeridos, estão expostos nas seguintes URLs:

**WebService para criação de malha logística**
> **URL:** http://localhost:8080/wm-logistics/maps

> **Request Format**: JSON

> **Request Method**: POST

> **JSON Pattern para POST:**
`
{
"name": "SP",
 "routes": [
   {"from":"A", "to":"B", "distance": "10"},
   {"from":"B", "to":"D", "distance": "15"},
   {"from":"A", "to":"C", "distance": "20"},
   {"from":"C", "to":"D", "distance": "30"},
   {"from":"B", "to":"E", "distance": "50"},
   {"from":"D", "to":"E", "distance": "30"}
  ]
}
`

> **JSON Pattern para response:**
`
{
"map": "SP",
"from": "A",
"to": "D",
"autonomy": "10",
"price": "2.5"
}
`

**WebService para cálculo de logística**
> **URL:** http://localhost:8080/wm-logistics/freights

> **Request Format**: JSON

> **Request Method**: POST

> **JSON Pattern para request POST:**
`
{
"map": "SP",
"from": "A",
"to": "D",
"autonomy": "10",
"price": "2.5"
}
`

> **JSON Pattern para response:**
`
{
"map": "SP",
"from": "A",
"to": "D",
"autonomy": "10",
"price": "2.5"
}
`

**WebService para reset do banco Neo4j**
> **URL:** http://localhost:8080/wm-logistics/core/database/reset/neo4j

> **Request Format**: JSON

> **Request Method**: POST

> **JSON Pattern para POST:**
`{}`

> **JSON Pattern para response:**
`
{"messages":["Neo4j Database reseted..."],"ok":true}
`