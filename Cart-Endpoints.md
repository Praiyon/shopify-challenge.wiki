
# Description: Create a new cart. Body of request is empty. This returns a token. The token acts as a unique identifier for the cart and expires in 24 hours so be sure to complete your shopping activities within that time frame. A sample token is provided in the sample headers below
* Type: POST
* url: http://localhost:4000/cart

# * Description: Add an item to the cart
* Type: POST
* url: http://localhost:4000/cart
* body: 
```
 {
   "productId" : "5c450706595b4e2f8684515c"
 }
```
* header: 
```
token : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjYXJ0VHlwZSI6ImRlZmF1bHQiLCJpYXQiOjE1NDgwMzE2OTIsImV4cCI6MTU0ODAzNTI5Mn0.PcBbaJXHnGYvAHmVfVGo103mPk2XeXdotSnVIv_iE-o
```
## Response

```
{
    "message": "Created Cart successfully",
    "createdCart": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjYXJ0VHlwZSI6ImRlZmF1bHQiLCJpYXQiOjE1NDgwMzcyMjIsImV4cCI6MTU0ODA0MDgyMn0.mGuOdXGyon9m2JaN_zjEMRBEDwVADHzclV4cgFiSS6A",
        "_id": "5c452c665f63fa319f0e26d2",
        "request": {
            "type": "POST",
            "url": "http://localhost:4000/cart/"
        }
    }
}

```

# Description: Delete item from your cart
* Type: Delete
* url: http://localhost:4000/product/:ProductId
* header: 
```
token : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjYXJ0VHlwZSI6ImRlZmF1bHQiLCJpYXQiOjE1NDgwMzE2OTIsImV4cCI6MTU0ODAzNTI5Mn0.PcBbaJXHnGYvAHmVfVGo103mPk2XeXdotSnVIv_iE-o
```

## Response

```
{
    "message": "Product successfully deleted",
    "productId": "5c3f978208497c1846b87ca4"
}

```