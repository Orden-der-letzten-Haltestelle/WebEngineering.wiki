# Get Products
Dieser Endpunkt gibt eine liste an Produkten zurück.
## Endpoint
```
GET /api/products
```

## Responses
### 200
A successful request returns a list of Products.
```json
[
    {
        "id": "34987",
        "name": "T-shirt",
        "description": "tolles T-shirt",
        "amount": 5,
        "price": 1888
    },
    ...
]
```
### 500
Server error, try later

