# 📍 Enpoints

We have two different kinds of Roles. We have the webshop roles `admin` and `user` and also custome roles for wishlists: `owner`, `write` and `read`.

Usefull link for Routing using Express: [Routing](https://expressjs.com/en/guide/routing.html)

## 📋 Needed Endpoints

| Action | Endpoint                                 | Role  | Payload    | Description                                |
| ------ | ---------------------------------------- | ----- | ---------- | ------------------------------------------ |
| GET    | `/api/product`                           | user  |            | All products                               |
| GET    | `/api/product?name={name}&minPrice={x}&maxPrice={y}` | user  |            | All products in Price Range and including the name               |
| GET    | `/api/product/:productId`                       | user  |            | Single product                             |
| POST   | `/api/product`                           | admin | 📝 Product  | Create a product (name, description, amount, price)                          |
| PUT    | `/api/product/:productId`                       | admin | 📝 Product  | Update a product (name, description, amount, price)                    |
| DELETE | `/api/product/:productId`                       | admin | ❌          | Delete a product                           |
| GET    | `/api/cart`                              | user  |            | All products in own Cart                   |
| DELETE | `/api/cart`                              | user  | ❌          | Delete all products of Cart                |
| POST   | `/api/cart/product/:productId`                      | user  | 🖱️ | Add product to Cart (amount = 1)           |
| PUT    | `/api/cart/product/:cartItemId?amount={amount}`                  | user  | 📝 | Change amount of product in your cart                   |
| DELETE | `/api/cart/product/:cartItemId`                  | user  | ❌          | Remove product from Cart                   |
| POST   | `/api/cart/buy`                          | user  | 🖱️  | Moves products of Cart into Order          |
| GET    | `/api/order`                             | user  |            | Shows all ordered products                 |
| GET    | `/api/wishlist`                          | read  |            | All your Wishlists                         |
| GET    | `/api/wishlist/:wishlistId`                      | read  |            | Single Wishlist (with all items in it)                           |
| POST   | `/api/wishlist`                          | owner | 📝 Wishlist | Create a Wishlist                          |
| PUT    | `/api/wishlist/:wishlistId`                      | write | 📝 Wishlist | Update Wishlist (name, desc.)              |
| POST   | `/api/wishlist/:wishlistId/item?productId={...} `                 | write | 🖱️ | Add a product to a Wishlist (amount = 1)   |
| PUT    | `/api/wishlist/item/:wishlistItemId?amount={amount}`                 | write | 📝 | Change amount of product                   |
| DELETE | `/api/wishlist/item/:wishlistItemId`                 | write | ❌          | Remove product from Wishlist               |
| POST   | `/api/wishlist/:wishlistId/permission`               | owner | 📝 User     | Add a user to a selected Wishlist          |
| PUT    | `/api/wishlist/permission/:userWishlistRelationId`           | owner | 📝 Role     | Change role of a user                      |
| DELETE | `/api/wishlist/permission/:userWishlistRelationId`           | owner | ❌          | Delete user from wishlist                  |
| GET    | `/api/auth/jwt`                          |       |            | Returns the role and userId extracted from the session token          |
| POST   | `/api/auth/register`                     |       | 📝 User     | Register a user                            |
| POST   | `/api/auth/login`                        | user  | 📝 User     | Login of user                              |
| POST   | `/api/auth/login?email={email}`          | user  | 📝 Email    | Login with only Email and a Link to verify |
| POST   | `/api/auth/logout`                       | user  | 🖱️          | Logout of current user                     |
| GET    | `/api/auth/verify?token={...}`           | user  |            | verification with email                   |
| GET    | `/api/user`                              | user  |            | Returns your User                          |
| GET    | `/api/user/admin`                        | admin |            | Returns all Users                          |
| GET    | `/api/user/:userId`                          | admin |            | Returns a single User                      |
| PUT    | `/api/user/:userId/bann`                     | admin | 🖱️          | Banns the User                             |
| PUT    | `/api/user/:userId/unbann`                   | admin | 🖱️          | Unbanns the User                           |
| PUT    | `/api/user/:userId/role`                     | admin | 📝 Role     | Change the Role of the User                |

Legend
| Logo | Description           |
| ---- | --------------------- |
| 📝    | Input via a Form      |
| 🖱️    | Input via a Button    |
| ❌    | Deletion via a Button |

## 🧾 Details for each Endpoints

will be implemented