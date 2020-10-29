## Renaming a product
```http
PATCH /v2/products/{brand}/{model}/{variant}
```
The `brand`, `model` and `variant` in the request are of the product you want to rename.  
In the body you put a JSON array with the new brand, model and variant.  
Add `?loopback=yes` at the end of the request if you want the renamed product in response.