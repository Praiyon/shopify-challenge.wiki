

* # Description: Add a product to the market place. Products have a name, price and inventory
* Type: POST
* url: http://localhost:4000/product
* body: 
```
{
 	"name": "t-shirt",
 	"price": "36",
 	"inventory": "100"
 }
```
## Sample Response
```
{
    "message": "Created t-shirt successfully",
    "createdProduct": {
        "inventory": 100,
        "name": "t-shirt",
        "_id": "5c450dfbc0f1f43013917482",
        "request": {
            "type": "POST",
            "url": "http://localhost:4000/product/"
        },
        "link": {
            "type": "GET",
            "href": "http://localhost:4000/product/5c450dfbc0f1f43013917482"
        }
    }
}

```
* # Description: Get information regarding all products
* Type: GET
* url : http://localhost:4000/product
## Sample Response

```

{
    "count": 4,
    "products": [
        {
            "name": "watch",
            "price": 1000,
            "inventory": 11,
            "_id": "5c450706595b4e2f8684515c",
            "request": {
                "type": "GET",
                "url": "http://localhost:3000/products/5c450706595b4e2f8684515c"
            }
        },
        {
            "name": "sweater",
            "price": 36,
            "inventory": 50,
            "_id": "5c450d7ec3606e3007d109d1",
            "request": {
                "type": "GET",
                "url": "http://localhost:3000/products/5c450d7ec3606e3007d109d1"
            }
        },
        {
            "name": "t-shirt",
            "price": 36,
            "inventory": 100,
            "_id": "5c450d9db5e8ce300fda9509",
            "request": {
                "type": "GET",
                "url": "http://localhost:3000/products/5c450d9db5e8ce300fda9509"
            }
        },
        {
            "name": "t-shirt",
            "price": 36,
            "inventory": 100,
            "_id": "5c450dfbc0f1f43013917482",
            "request": {
                "type": "GET",
                "url": "http://localhost:3000/products/5c450dfbc0f1f43013917482"
            }
        }
    ]
}

```
* # Description: Get information regarding a specific product
* Type: GET
* url : http://localhost:4000/product/:productId

## Sample Response

```
{
    "message": "Retrieved watch successfully",
    "retrievedProduct": {
        "inventory": 11,
        "name": "watch",
        "price": 1000,
        "_id": "5c450706595b4e2f8684515c",
        "request": {
            "type": "GET",
            "url": "http://localhost:4000/product/"
        }
    }
}
```

* # Description: Make changes to a product. The body contains a list of objects in the form of {propName: name, value: value }
* Type: PATCH
* url: http://localhost:4000/product/:productId
* body:
```
  [
     {"propName" : "price",
     "value" : "1000"}
   ]
 }
```
## Sample Response

```
{
    "message": "Product successfully updated",
    "request": {
        "type": "PATCH",
        "url": "http://localhost:4000/product/5c450706595b4e2f8684515c"
    },
    "link": {
        "type": "GET",
        "href": "http://localhost:4000/product/5c450706595b4e2f8684515c"
    }
}
```
