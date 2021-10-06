This request is used in autosuggest to fetch items with the typed initials.

Requests:
```http
GET /v2/autosuggest/code?q={chars}
```
where chars is the initials of the item

Example:  
`/v2/autosuggest/code?q=hdd1`  
return up to 10 items with initial code hdd1 (ex. hdd101, hdd105 etc...)