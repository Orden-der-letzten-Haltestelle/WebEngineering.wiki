# 📍 Enpoints

Endpoints missing: `auth`

## 📋 Needed Endpoints

To Do:

* Autorisierungs Endpoint (Entscheidungsinstanz ob user berechtigt ist auf anderen [Action] Enpoint zuzugreifen)

| Action | Endpoint                                 | Role  | Payload | Description                 |
| ------ | ---------------------------------------- | ----- | ------- | --------------------------- |
| GET    | `/api/product`                           | user  |         | All products                |
| GET    | `/api/product?minPrice={x}&maxPrice={y}` | user  |         | All products in Price Range |
| GET    | `/api/product/:id`                       | user  |         | Single product              |
| POST   | `/api/product`                           | admin | Product | Create a product            |
| PUT    | `/api/product/:id`                       | admin | Product | Update a product            |
| DELETE | `/api/product/:id`                       | admin |         | Delete a product            |


| Action | Endpoint                | Role | Payload  | Description                       |
| ------ | ----------------------- | ---- | -------- | --------------------------------- |
| GET    | `/api/cart`             | user |          | All products in own Cart          |
| DELETE | `/api/cart`             | user |          | Delete all products of Cart       |
| POST   | `/api/cart/product`     | user | Product  | Add product to Cart               |
| PUT    | `/api/cart/product/:id` | user | Amount   | Change amount of product          |
| DELETE | `/api/cart/product/:id` | user |          | Remove product from Cart          |
| POST   | `/api/cart/buy`         | user | Products | Moves products of Cart into Order |
| GET    | `/api/order`            | user |          | Shows all ordered products        |


| Action | Endpoint            | Role  | Payload  | Description                   |
| ------ | ------------------- | ----- | -------- | ----------------------------- |
| GET    | `/api/wishlist`     | read  |          | All your wishlists            |
| GET    | `/api/wishlist/:id` | read  |          | Single wishlist               |
| POST   | `/api/wishlist`     | owner | Wishlist | Create a wishlist             |
| PUT    | `/api/wishlist/:id` | read  | Wishlist | Update wishlist (name, desc.) |

## 🧾 Details for each Endpoints

will be implemented