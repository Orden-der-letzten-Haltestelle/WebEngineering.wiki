With this Endpoint, you can test every resource with an userId, if that user has access to it and can perform the action given.

# Endpoint
```
GET /api/auth/hasAccess
```
## Request Body

```json
{
   "userId": "{userId}",
   "resourceId": "{resourceId}",
   "resource": "{resource}",
   "action": "{action}"
}
```

### Resources
* products
* cartItem
* orderItem
* user
* user_has_role
* roles
* wishlist_member
* wishlistItems
* user_wishlist_relation
* wishlistRoles

### Actions
* GET
* POST
* PUT
* DELETE