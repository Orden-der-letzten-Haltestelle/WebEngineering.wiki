# Contents
- [GET Wishlists](#get-wishlists)
- [GET Single Wishlist](#get-single-wishlist)
- [Create Wishlist](#create-wishlist)
- [Add Product to Wishlist](#add-product-to-wishlist)
- [Change Wishlist](#change-wishlist)
- [Add User to Wishlist](#add-user-to-wishlist)
- [Change Role of User](#change-role-of-user)
- [Delete User from Wishlist](#delete-user-from-wishlist)
- [Change Amount of Product](#change-amount-of-product)
- [DELETE Product from Wishlist](#delete-product-from-wishlist)
- [DELETE Wishlist](#delete-wishlist)

# Info 

All Request require a header with a bearer token 

```json
{
    "Authorization": "Bearer dsölkjf2889425"
}
```

# GET Wishlists

Dieser Endpunkt soll alle Wunschlisten des Anfragenden Nutzers zurückgeben, auf die er Zurgriff hat.

## Endpoint

```
GET /api/wishlist/
```

## Response

### 200 

```json
{
    [
        {
             "id": "3057 (wishlistid)",
              "name": "Meine Wunschliste",
              "description": "Tolle Wunschliste ;)",
              "rollen": [
                  "owner",
                  "write", 
                  "read"
              ] 
        }, 
       ...
    ]
}
```

### Errors

- 500 (server Error)

# GET Single Wishlist

Dieser Endpunkt soll alle Wunschlisten des Anfragenden Nutzers zurückgeben, auf die er Zurgriff hat.

## Endpoint

```
GET /api/wishlist/:wishlistId
```

## Response

### 200 

```json
{
    "id": "3057 (wishlistid)",
    "name": "Meine Wunschliste",
    "description": "Tolle Wunschliste ;)",
    "roles": [
        "owner",
        "write", 
        "read"
    ],
    "items": [
        {
            "id": "3874 (wishlistItemId)",
            "amount": 5,
            "addedAt": "04.05.2025",
            "product": {
                "id": "38974 (productId",
                "name": "T-Shirt",
                "description": "Tolles T-shirt",
                "amount": 100,
                "price": 1888
            }
        },
        ...
    ],
    "members": [
        {
            "userId": "3478 (userId)",
            "userWishlistRelationId": "45897 (userWishlistRealtionId)",
            "name": "Negroberd",
            "email": "negroberd@orden-der-letzten-haltestelle.de",
            "roles": [
                "read",
                "write"
            ]
        },
       ...
    ] 
}
```

### Errors

- 500 (server Error)


# Create Wishlist

Es soll eine neue Wunschliste erstellt werden, mit den informationen aus dem payload.

Der anfragende nutzer soll die rolle owner bekommen.

## Endpoint

```
POST /api/wishlist/
```

## Payload

```json
{
    "name": "Meine Wunschliste",
    "description": "Meine tolle Wunschliste"
}
```

## Response

### 201 

```json
{
  "id": 3,
  "name": "test Name",
  "description": "test Description",
  "member": {
    "id": 5,
    "name": "user1",
    "email": "user1@letztehaltestelle.de",
    "createdAt": "2025-07-06T09:37:19.692Z",
    "roles": [
      {
        "id": 1,
        "roleName": "owner",
        "level": 3
      }
    ],
    "userWishlistRelationId": 6
  }
}
```

### Errors

- 500 (server Error)


# Add Product to Wishlist

Füge ein Produkt der Wunschliste hinzu, amount sollte auf 1 gesetzt werden.

Wenn das Produkt bereits in der liste ist, gebe Fehler zurück. Im Frontend könnte man den nutzer dann fragen, ob er die menge verändern möchte.

## Endpoint

```
POST /api/wishlist/:wishlistId/product/:productId
```

## Sicherheit

User muss mindesten `write` zurgriff auf diese Wunschliste haben.

## Payload

```json
{
    "amount": 5
}
```

## Response

### 201 

```json
{
  "id": 3,
  "name": "test Name",
  "description": "test Description",
  "member": {
    "id": 5,
    "name": "user1",
    "email": "user1@letztehaltestelle.de",
    "createdAt": "2025-07-06T09:37:19.692Z",
    "roles": [
      {
        "id": 1,
        "roleName": "owner",
        "level": 3
      }
    ],
    "userWishlistRelationId": 6
  }
}
```

### Errors

- 500 (server Error)

# Change Wishlist

Dieser Endpunkt sollte den namen und die beschreibung ändern können, die anhand des payloads übergeben wird.

## Endpoint

```
PUT /api/wishlist/:wishlistId
```

## Sicherheit

User muss mindesten `write` zurgriff auf diese Wunschliste haben.

## Payload

```json
{
    "name": "Neuer Name",
    "description": "Neue Beschreibung"
}
```

## Response

### 200

```json
{
    "id": "3057 (wishlistid)",
    "name": "Neuer Name",
    "description": "Neue Beschreibung",
    "roles": [
        "owner",
        "write", 
        "read"
    ],
    "items": [
        {
            "id": "3874 (wishlistItemId)",
            "amount": 5,
            "addedAt": "04.05.2025",
            "product": {
                "id": "38974 (productId",
                "name": "T-Shirt",
                "description": "Tolles T-shirt",
                "amount": 100,
                "price": 1888
            }
        },
        ...
    ],
    "members": [
        {
            "userId": "3478 (userId)",
            "userWishlistRelationId": "45897 (userWishlistRealtionId)",
            "name": "Roberd",
            "email": "roberd@orden-der-letzten-haltestelle.de",
            "roles": [
                "read",
                "write"
            ]
        },
       ...
    ] 
}
```

### Errors

- 500 (server Error)

# Add User to Wishlist

Fügt den nutzer mit der Id, die im payload übergeben wird der Wunschliste hinzu. Im payload wird außerdem die rolle übergeben, die dem nutzer zugewiesen wird.

## Endpoint

```
POST /api/wishlist/:wishlistId/permission
```

## Sicherheit

User muss mindesten `owner` zurgriff auf diese Wunschliste haben.

## Payload

```json
{
    "userId": "39784",
    "roles": [
        "write",
        "read",
    ]
}
```

## Response

### 201 

```json
{
    "id": "3057 (wishlistid)",
    "name": "Neuer Name",
    "description": "Neue Beschreibung",
    "roles": [
        "owner",
        "write", 
        "read"
    ],
    "items": [
        {
            "id": "3874 (wishlistItemId)",
            "amount": 5,
            "addedAt": "04.05.2025",
            "product": {
                "id": "38974 (productId",
                "name": "T-Shirt",
                "description": "Tolles T-shirt",
                "amount": 100,
                "price": 1888
            }
        },
        ...
    ],
    "members": [
        {
            "userId": "3478 (userId)",
            "userWishlistRelationId": "45897 (userWishlistRealtionId)",
            "name": "Negroberd",
            "email": "negroberd@orden-der-letzten-haltestelle.de",
            "roles": [
                "read",
                "write"
            ]
        },
       ...
    ] 
}
```

### Errors

- 500 (server Error)

# Change Role of User

Ändert die Rolle des nutzers, auf die im payload gegebenen rollen.

Es ist nicht möglich den `owner` zu degradieren oder einen weiteren `owner` hinzuzufügen.

## Endpoint

```
PUT /api/wishlist/permission/:userWishlistRelationId
```

## Sicherheit

User muss mindesten `owner` zurgriff auf diese Wunschliste haben.

## Payload

```json
{
    "roleLevel": 1 
}
```

1. für `read`
2. für `write`
3. für `owner` (dies ist aber nicht möglich)

## Response

### 200

```json
{
    "id": "3057 (wishlistid)",
    "name": "Neuer Name",
    "description": "Neue Beschreibung",
    "roles": [
        "owner",
        "write", 
        "read"
    ],
    "items": [
        {
            "id": "3874 (wishlistItemId)",
            "amount": 5,
            "addedAt": "04.05.2025",
            "product": {
                "id": "38974 (productId",
                "name": "T-Shirt",
                "description": "Tolles T-shirt",
                "amount": 100,
                "price": 1888
            }
        },
        ...
    ],
    "members": [
        {
            "userId": "3478 (userId)",
            "userWishlistRelationId": "45897 (userWishlistRealtionId)",
            "name": "Negroberd",
            "email": "negroberd@orden-der-letzten-haltestelle.de",
            "roles": [
                "read",
                "write"
            ]
        },
       ...
    ] 
}
```

### Errors

- 500 (server Error)

# Delete User from Wishlist

Löscht einen Wunschlisten Member.

Es ist nicht möglich den `owner` zu entfernen.

## Endpoint

```
DELETE /api/wishlist/permission/:userWishlistRelationId
```

## Sicherheit

User muss mindesten `owner` zurgriff auf diese Wunschliste haben.

## Response

### 200

```json
{
    "id": "3057 (wishlistid)",
    "name": "Neuer Name",
    "description": "Neue Beschreibung",
    "roles": [
        "owner",
        "write", 
        "read"
    ],
    "items": [
        {
            "id": "3874 (wishlistItemId)",
            "amount": 5,
            "addedAt": "04.05.2025",
            "product": {
                "id": "38974 (productId",
                "name": "T-Shirt",
                "description": "Tolles T-shirt",
                "amount": 100,
                "price": 1888
            }
        },
        ...
    ],
    "members": [
        {
            "userId": "3478 (userId)",
            "userWishlistRelationId": "45897 (userWishlistRealtionId)",
            "name": "Negroberd",
            "email": "negroberd@orden-der-letzten-haltestelle.de",
            "roles": [
                "read",
                "write"
            ]
        },
       ...
    ] 
}
```

### Errors

- 500 (server Error)

# Change Amount of Product

Dieser Endpunkt sollte die menge des produktes in der Wunschliste ändern.

Wird über [Add Product to Wishlist](#add-product-to-wishlist) gemacht.

# DELETE Product from Wishlist

Löscht ein Produkt aus der Wunschliste.

## Endpoint

```
DELETE /api/wishlist/item/:wishlistitemId
```

## Sicherheit

User muss mindesten `write` zurgriff auf diese Wunschliste haben.

## Response

### 200

```json
{
    "id": "3057 (wishlistid)",
    "name": "Neuer Name",
    "description": "Neue Beschreibung",
    "roles": [
        "owner",
        "write", 
        "read"
    ],
    "items": [
        {
            "id": "3874 (wishlistItemId)",
            "amount": 5,
            "addedAt": "04.05.2025",
            "product": {
                "id": "38974 (productId",
                "name": "T-Shirt",
                "description": "Tolles T-shirt",
                "amount": 100,
                "price": 1888
            }
        },
        ...
    ],
    "members": [
        {
            "userId": "3478 (userId)",
            "userWishlistRelationId": "45897 (userWishlistRealtionId)",
            "name": "Negroberd",
            "email": "negroberd@orden-der-letzten-haltestelle.de",
            "roles": [
                "read",
                "write"
            ]
        },
       ...
    ] 
}
```

### Errors

- 500 (server Error)

# DELETE Wishlist

Der `owner` der Wunschliste, sollte diese löschen können.

## Endpoint

```
DELETE /api/wishlist/:wishlistId
```

## Sicherheit

User muss mindesten `owner` zurgriff auf diese Wunschliste haben.

## Response

### 200

keine Rückgabe

```json
{}
```

### Errors

- 500 (server Error)