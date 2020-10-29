## Getting a product
Request:
```http
GET /v2/products/{brand}/{model}/{variant}
```

Where `brand`, `model` and `variant` are the paramenters of the product you want to get.  
Return a JSON of the product.

### Getting products
Request:
```http
GET /v2/products/{brand}/{model}
```
You can also get more than one product by not specifying the `variant`