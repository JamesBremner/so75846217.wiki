# Vertex properties

| column | description
|---|---|
| 1 | VP |
| 2 | comma delimited  list of property names |

# Edge Properties

| column | description
|---|---|
| 1 | EP |
| 2 | comma delimited  list of property names |

# Vertices

| column | description
|---|---|
| 1 | V |
| 2 | name
| 3 | comma delimited list of property values

# Edges

| column | description
|---|---|
| 1 | E
| 2 | name
| 3 | source vertex name
| 4 | destination vertex name
| 5 | comma delimited list of property values

#Example

```
VP food, population
EP maxspeed
V A chinese, 1000
V B italian, 10000
V C -,-
E 1 C A 50
E 2 C B 100
```


