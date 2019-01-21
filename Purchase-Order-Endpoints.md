## PurchaseOrder endpoints

### description: make a purchase
* Type: POST
* url: http://localhost:4000/purchase_order
* header: 
```
token : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjYXJ0VHlwZSI6ImRlZmF1bHQiLCJpYXQiOjE1NDgwMzE2OTIsImV4cCI6MTU0ODAzNTI5Mn0.PcBbaJXHnGYvAHmVfVGo103mPk2XeXdotSnVIv_iE-o
```

## Response

```
{
    "purchasedItems": {
        "products": [
            {
                "_id": "5c450706595b4e2f8684515c",
                "price": 44,
                "inventory": 11,
                "name": "watch",
                "__v": 0
            }
        ],
        "_id": "5c4517f7b7809d309197bcd2",
    }
}

```