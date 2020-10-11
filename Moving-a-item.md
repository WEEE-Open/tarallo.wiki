## Moving an item

Request:
```http
PUT /v2/items/{id}/parent
```
The body of the request must be a string that is the name of the new location

Body example:
```
ArmadioL
```

## Losing an item

Request:
```http
DELETE /v2/items/{id}/parent
```

In case you lost an item and don't know where is it.