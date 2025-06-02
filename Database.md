# 🛢 Database 

this Application uses [PostgrSQL](https://www.postgresql.org/).

## pgAdmin einrichten
![image](https://github.com/user-attachments/assets/0f0ae44f-ec30-4e16-aa7c-ed131d371b19)
![image](https://github.com/user-attachments/assets/2fef7048-c0be-49a0-9562-930ef8d80c34)

## 🛠️ Schema

The Schema is defined in `db/init.sql`, which creates the different Tables:

* `users`, `products`, `wishlists`, `carts`, `orders`, ...

```mermaid
erDiagram

%% --- USER ---
user }o--|| roles : has
user {
int id PK
varchar name
text password_hash
bool verified
bool is_banned
int role_id FK
timestamp created_at
timestamp last_login
}
roles {
int id PK
varchar name
}

%% --- PRODUCT ---
product {
int id PK
varchar name
text description
float price
int stock
timestamp created_at
}


%% --- Wishlist---
wishlist {
int id PK
varchar name
text description
timestamp created_at
timestamp updated_at
}

wishlist_permissions {
int id PK
varchar name
}

wishlist ||--|{ wishlist_user_permissions : has
user ||--o{ wishlist_user_permissions : has
wishlist_permissions ||--o{ wishlist_user_permissions : in
wishlist_user_permissions {
int id PK
int permission_id FK
int wishlist_id FK
int user_id FK
}

wishlist ||--o{ wishlist_item : has
user ||--|| wishlist_item : added
product ||--|| wishlist_item : in
wishlist_item {
int id PK
int wishlist_id FK
int user_id FK
int product_id FK
int amount
timestamp created_at
}

%% --- Shoping---
user ||--|| cart : has
product }|--|| cart : in
cart {
int id PK
int amount
int user_id FK
int product_id FK
}
user||--|| order : has
product }|--|| order : in
order {
int id PK
int amount
int user_id FK
int product_id FK
int status_id
timestamp bought_at
}
```
## ERM 
Das ist in einem sql tool erstellt. Also datentypen sind ein wenig anders. Ist aber wie ich finde deutlich übersichtlicher.
![image](https://github.com/user-attachments/assets/1d4eca5a-ebe7-4279-b205-b97a27890671)



## ⚙️ Configuration

In Docker Compose we use the `postgres:16` image and the following enironment:

```yaml
environment:
  POSTGRES_DB: webshop
  POSTGRES_USER: postgres
  POSTGRES_PASSWORD: postgres
```

## 💬 Connect via NodeJS

```js
const { Pool } = require('pg');

// Create the Pool which will connect to the DB
const pool = new Pool({host: ,user: ,password: , database: });

// Example Query
const result = await pool.query('SELECT * FROM products');
const data = JSON.stringify(result.rows);
```