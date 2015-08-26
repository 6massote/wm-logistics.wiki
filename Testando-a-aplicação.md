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