# GET Products

Dieser Endpunkt gibt eine liste an Produkten zurück

## Endpoint

```
GET /api/products?name=&minPrice=&maxPrice=
```

## Sicherheit

keine einschränkung, auch nicht registrierte Nutzer können diesen Endpunkt nutzen

## Responses

### 200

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
