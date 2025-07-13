# Contens

- [DELETE User (self)](#delete-user-self)
- [Get User (self)](#get-user-self)
- [Get User by Mail](#get-user-by-mail)
- [Bann User](#bann-user)
- [Unbann User](#unbann-user)
- [GET User](#get-user)
- [Make Admin](#make-admin)
- [Revoke Admin](#revoke-admin)
- [Get All Users](#get-all-users)
- [DELETE User (per Id)](#delete-user-per-id)


# DELETE User (self)

Löschen des Eigenen Nutzers

## Endpoint

```
DELETE /api/user/delete
```

## Response

### 200

keine Rückgabe

### Errors

- 500 (server Error)
- 404 (NotFound)

# Get User (self)

Gibt dei eigenen Nutzerdaten zurück.

## Endpoint

```
GET /api/user
```

## Response

### 200

```json
{
  "id": 2,
  "name": "admin",
  "email": "admin@letztehaltestelle.de",
  "createdAt": "2025-07-06T11:17:14.811Z",
  "isVerified": true,
  "isBanned": false,
  "roles": [
    "user",
    "admin"
  ]
}
```

### Errors

- 500 (server Error)


# Get User by Mail

Gibt einen einfachen User zurück für diese E-Mail. Die E-Mail muss exakt gleich sein.

## Endpoint

```
GET /api/user/userByMail/:mailaddress
```

## Sicherheit

User muss `admin` sein

## Response

### 200

```json
{
  "id": 1,
  "name": "admin",
  "email": "admin@letztehaltestelle.de",
  "createdAt": "2025-07-06T11:17:14.811Z"
}
```

### Errors

- 500 (server Error)
- 404 (NotFound)


# Bann User

Bannen eines Users

## Endpoint

```
PUT /api/user/:userId/bann
```

## Sicherheit

User muss `admin` sein

## Response

### 200

```json
{
  "id": 3,
  "name": "user1",
  "email": "user1@letztehaltestelle.de",
  "createdAt": "2025-07-06T11:17:14.811Z",
  "isVerified": true,
  "isBanned": true,
  "roles": [
    "user"
  ]
}
```

### Errors

- 500 (server Error)
- 403 (Forbidden)
- 404 (NotFound)

# Unbann User

Unbann a User

## Endpoint

```
PUT /api/user/:userId/unbann
```

## Sicherheit

User muss `admin` sein

## Response

### 200

```json
{
  "id": 3,
  "name": "user1",
  "email": "user1@letztehaltestelle.de",
  "createdAt": "2025-07-06T11:17:14.811Z",
  "isVerified": true,
  "isBanned": false,
  "roles": [
    "user"
  ]
}
```

### Errors

- 500 (server Error)
- 403 (Forbidden)
- 404 (NotFound)

# GET User

Gebe einen User zurück anhand seiner Id

## Endpoint

```
GET /api/user/byId/:userId
```

## Sicherheit

User muss `admin` sein

## Response

### 200

```json
{
  "id": 3,
  "name": "user1",
  "email": "user1@letztehaltestelle.de",
  "createdAt": "2025-07-06T11:17:14.811Z",
  "isVerified": true,
  "isBanned": false,
  "roles": [
    "user"
  ]
}
```

### Errors

- 500 (server Error)
- 404 (NotFound)

# Make Admin

Mache einen normalen User zu einem `admin`-User

## Endpoint

```
PUT /api/user/:userId/role/makeAdmin
```

## Sicherheit

User muss `admin` sein

## Response

### 200

```json
{
  "id": 1,
  "name": "user1",
  "email": "user1@letzteHaltestelle.de",
  "createdAt": "2025-07-06T11:17:14.811Z",
  "isVerified": true,
  "isBanned": false,
  "roles": [
    "user",
    "admin"
  ]
}
```

### Errors

- 500 (server Error)
- 404 (NotFound)

# Revoke Admin

Mache aus einem `admin`-User einen Normalen User

## Endpoint

```
PUT /api/user/:userId/role/makeNoAdmin
```

## Sicherheit

User muss `admin` sein

## Response

### 200

```json
{
  "id": 1,
  "name": "user1",
  "email": "user1@letzteHaltestelle.de",
  "createdAt": "2025-07-06T11:17:14.811Z",
  "isVerified": true,
  "isBanned": false,
  "roles": [
    "user"
  ]
}
```

### Errors

- 500 (server Error)
- 404 (NotFound)

# Get All Users

Gebe alle Registrierten User und Admins zurück.

## Endpoint

```
POST /api/user
```

## Sicherheit

User muss `admin` sein

## Response

### 200

```json
[
  {
    "id": 1,
    "name": "admin",
    "email": "admin@letzteHaltestelle.de",
    "createdAt": "2025-07-06T11:17:14.811Z",
    "isVerified": true,
    "isBanned": false,
    "roles": [
      "user",
      "admin"
    ]
  },
  ...
]
```

### Errors

- 500 (server Error)

# DELETE User (per Id)

Löschen eines Nutzers mit der angegebenen Id

## Endpoint

```
DELETE /api/user/byId/delete/:userId
```

## Sicherheit

User muss `admin` sein

## Response

### 200

keine Rückgabe

### Errors

- 500 (server Error)
- 404 (NotFound)