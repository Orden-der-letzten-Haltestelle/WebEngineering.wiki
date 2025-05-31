# 📍 Enpoints

We have two different kinds of Roles. We have the webshop roles `admin` and `user` and also custome roles for wishlists: `owner`, `write` and ´read´.

## 📋 Needed Endpoints

| Action | Endpoint                                 | Role  | Payload    | Description                                |
| ------ | ---------------------------------------- | ----- | ---------- | ------------------------------------------ |
| GET    | `/api/product`                           | user  |            | All products                               |
| GET    | `/api/product?minPrice={x}&maxPrice={y}` | user  |            | All products in Price Range                |
| GET    | `/api/product/:id`                       | user  |            | Single product                             |
| POST   | `/api/product`                           | admin | 📝 Product  | Create a product                           |
| PUT    | `/api/product/:id`                       | admin | 📝 Product  | Update a product                           |
| DELETE | `/api/product/:id`                       | admin | ❌          | Delete a product                           |
| GET    | `/api/cart`                              | user  |            | All products in own Cart                   |
| DELETE | `/api/cart`                              | user  | ❌          | Delete all products of Cart                |
| POST   | `/api/cart/product`                      | user  | 🖱️ Product  | Add product to Cart (amount = 1)           |
| PUT    | `/api/cart/product/:id`                  | user  | 📝 Amount   | Change amount of product                   |
| DELETE | `/api/cart/product/:id`                  | user  | ❌          | Remove product from Cart                   |
| POST   | `/api/cart/buy`                          | user  | 🖱️ Products | Moves products of Cart into Order          |
| GET    | `/api/order`                             | user  |            | Shows all ordered products                 |
| GET    | `/api/wishlist`                          | read  |            | All your Wishlists                         |
| GET    | `/api/wishlist/:id`                      | read  |            | Single Wishlist                            |
| POST   | `/api/wishlist`                          | owner | 📝 Wishlist | Create a Wishlist                          |
| PUT    | `/api/wishlist/:id`                      | write | 📝 Wishlist | Update Wishlist (name, desc.)              |
| POST   | `/api/wishlist/:id/item`                 | write | 🖱️ Product  | Add a product to a Wishlist (amount = 1)   |
| PUT    | `/api/wishlist/item/:id`                 | write | 📝 Amount   | Change amount of product                   |
| DELETE | `/api/wishlist/item/:id`                 | write | ❌          | Remove product from Wishlist               |
| POST   | `/api/wishlist/permission`               | owner | 📝 User     | Add a user to a selected Wishlist          |
| PUT    | `/api/wishlist/permission/:id`           | owner | 📝 Role     | Change role of a user                      |
| DELETE | `/api/wishlist/permission/:id`           | owner | ❌          | Delete user from wishlist                  |
| GET    | `/api/auth/jwt`                          |       |            | Returns the token of current user          |
| POST   | `/api/auth/register`                     |       | 📝 User     | Register a user                            |
| POST   | `/api/auth/login`                        | user  | 📝 User     | Login of user                              |
| POST   | `/api/auth/login?email={email}`          | user  | 📝 Email    | Login with only Email and a Link to verify |
| POST   | `/api/auth/logout`                       | user  | 🖱️          | Logout of current user                     |
| GET    | `/api/auth/verify?tolem={...}`           | user  |            | verifiekation with email                   |
| GET    | `/api/user`                              | user  |            | Returns your User                          |
| GET    | `/api/user/admin`                        | admin |            | Returns all Users                          |
| GET    | `/api/user/:id`                          | admin |            | Returns a single User                      |
| PUT    | `/api/user/:id/bann`                     | admin | 🖱️          | Banns the User                             |
| PUT    | `/api/user/:id/unbann`                   | admin | 🖱️          | Unbanns the User                           |
| PUT    | `/api/user/:id/role`                     | admin | 📝 Role     | Change the Role of the User                |

Legend
| Logo | Description           |
| ---- | --------------------- |
| 📝    | Input via a Form      |
| 🖱️    | Input via a Button    |
| ❌    | Deletion via a Button |

## 🧾 Details for each Endpoints

will be implemented