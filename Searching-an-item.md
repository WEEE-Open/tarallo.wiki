## Searching an item
### Compute the search
Request:
```http
POST /v2/search
```
In the body you put all the parameters you need to search

Example:
```json
{
  "location": "Rambox",
  "features": {
    "type": "case",
    "brand": "HP"
  }
}
```
You will get an id in response

***
Request:
```http
PATCH /v2/search/{id}
```
Filter your previous search, where id is the id of the search

Example:
```json
{
  "features": {
    "working": "yes"
  }
}
```
You will get an id in response

## Getting a search

Request:
```http
GET /search/{id}[/page/{page}]
```
# Under costruction