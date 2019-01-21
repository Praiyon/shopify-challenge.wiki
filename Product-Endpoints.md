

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
* # Description: Get information regarding all products
* Type: GET
* url : http://localhost:4000/product

* # Description: Get information regarding a specific product
* Type: GET
* url : http://localhost:4000/product/:productId

* # Description: Make changes to a product. The body contains a list of objects in the form of {propName: name, value: }
* Type: PATCH
* url: http://localhost:4000/product
* body:
```
  [
     {"propName" : "price",
     "value" : "1000"}
   ]
 }
```
## Response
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