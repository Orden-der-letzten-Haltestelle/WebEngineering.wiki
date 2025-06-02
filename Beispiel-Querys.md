## Data querys
Gebe alle Nutzer und ihre informationen zurück. (TODO passwörter verschlüsseln.)
```sql
SELECT * FROM webshop.users;
```
Gebe alle nutzer und ihre rollen aus
```sql
SELECT 
        u.id, 
        u.name, 
        u.email, 
        r.rolename 
FROM webshop.users as u 
        JOIN webshop.user_has_role as ur ON u.id = ur.userId 
        JOIN webshop.roles as r ON ur.roleid = r.id;
```
Gebe alle wunschlisten eines Nutzers zurück und seine jeweilige rolle. ({userId} ersetzen)
```sql
SELECT 
	u.id as userId, 
	u.name as username, 
	w.id as wishlistId, 
	w.name as wishlistname, 
	w.description, r.rolename as role 
FROM webshop.user_wishlist_relation as wr 
	JOIN webshop.users as u ON u.id = wr.userId
	JOIN webshop.wishlists as w ON w.id = wr.wishlistId
	JOIN webshop.wishlistroles as r ON r.id = wr.wishlistroleid 
WHERE userId = {userId};
```

Gebe alle Produkte in einer wunschliste zurück (wishlistId einfügen)
```sql
SELECT 
	p.id as productID,
	p.name,
	p.description,
	p.price,
	p.amount as "available Amount",
	wr.amount as "added Amount",
	wr.addedat
FROM webshop.wishlistitems as wr 
	JOIN webshop.products as p ON p.id = wr.productId
WHERE wr.wishlistId = {wishlistId};
```

Gebe alle Items zurück, die sich im Einkaufswagen des nutzers befinden (userID einfügen)
```sql
SELECT 
	p.id as productId,
	p.name,
	p.description,
	p.price,
	c.amount as "Added amount",
	c.addedat	
FROM webshop.cartitems as c
	JOIN webshop.products as p ON p.id = c.productId
WHERE c.userId = {userId} AND c.bought = false;
```

Gebe alle Items zurück, die der nutzer bereits erworben hat. (userId einfügen)
```sql
SELECT 
	p.id as productId,
	p.name,
	p.description,
	p.price,
	c.amount as "Added amount",
	c.addedat,
	c.boughtat
FROM webshop.cartitems as c
	JOIN webshop.products as p ON p.id = c.productId
WHERE c.userId = {userId} AND c.bought = true;
```