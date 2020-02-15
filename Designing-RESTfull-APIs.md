# Designing RESTfull APIs

## Modeling activities to verbs and actions

| resource | HTTP verbs |  |
| --- | --- | --- |
| list items | GET items |  |
| view items | GET item |  |
| create cart | POST cart |  |
| add item to cart | PUT cart |  |
| check out (cart to order) | POST cart |  |
| create an order |  | probably done by checkout |
| view an order | GET order |  |
| cancel an order | POST order | Not delete but change status |

!(Schema)[schema.png]