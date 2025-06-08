# Routes
Definiere den endpunkt in der datei `app/backend/src/routes/*.routes.js`
Als pfad muss nur der teil des pfads innerhalb des services angegeben werden, da in der index.js die anfrage bereits dem richtigen service zugeordnet wird.
index.js:
```json
app.use("/api/auth", AuthRouter)
```
 
Bsp.:
```javascript
router.post("/register", AuthController.register)
```

## Secure Endpoint
Sollte der Endpunkt nur durch nutzer mit der rolle user zugreifbar sein, kann die Methode verifyJWTToken aus dem authController vorab aufgerufen werden. 
Diese überprüft dann, ob ein valider jwt token in der anfrage vorhanden ist und speichert die user informationen sowie seine rollen in der anfrage ab, diese können dann genutzt werden, um nur nutzer mit der Rolle 'user' zuzulassen.
```javascript
router.get("/protected", AuthController.verifyJWTtoken, (req, res) => {
    res.send(
        `You have been granted access; userId: ${req.user.id}, roles: ${req.user.roles}`
    )
})
```

# Controller
Im Router wird eine Funktion definiert/aufgerufen. Diese sollte in der Datei `app/backend/src/controllers/*.controllers.js` definiert sein.
Hier werden parameter aus der anfrage extrahiert und die antwort zurück an den client aufgebaut und abgeschickt.
```javascript
async function listProducts(req, res) {
    try {
        const products = await ProductService.getAllProducts()

        const data = JSON.stringify(products)

        res.writeHead(200, { "Content-Type": "application/json" })
        res.end(data)
    } catch (error) {
        console.error(error.stack);
        res.writeHead(error.statusCode, { "Content-Type": "text/plain" });
        res.end(error.stack + (error.cause ? "\n\n[cause] " + error.cause : ""));
    }
}
```

# Service 
Im Service sollte die Logik sein, wie bspw. kontrollieren, ob die angegebenen parameter den anforderungen entsprechen.
```javascript
/**
 * Create a User in the DB, hashes the password and sends out an Email
 * @param {string} username
 * @param {string} password
 * @param {string} email
 * @returns {Promise<Object>} [user, jwt]
 */
async function createUser(username, password, email) {
    //verify, that email and password are fitting requirements.
    AuthValidator.isSecurePassword(password)
    await AuthValidator.isValidEmail(email)

    //hash password
    const hashedPassword = await bcrypt.hash(password, PASSWORD_HASH_SALT)

    //create user
    const user = await AuthModel.createUser(username, hashedPassword, email)

    // TODO Send out the Email if succesfull

    //generate jwtToken
    const jwt = generateJWTtoken(user)
    return {
        user: user,
        jwt: jwt,
    }
}
```

# validator 
Hier sollten Überprüfungen definiert sein, wie z.B. ob ein password die richtige länge hat.
```javascript
/**
 * Validate, that the password fit the requirements, throws error when not
 * @param {string} password
 */
function isSecurePassword(password) {
    if (password.length !== MIN_PASSWORD_LENGTH) {
        throw new BadRequestError(
            `Given Password doesn't fit requirments, password needs at least ${MIN_PASSWORD_LENGTH} Characters.`
        )
    }
    return true
}
```


# Model
In diesem file sollten alle Datenbank zugriffe definiert sein. 

```javascript
/**
 * returnes true or false, based on if a user with that email exist.
 * @param {string} email
 * @returns {Promise<string>}
 * @throws {DatabaseError}
 */
async function existByEmail(email) {
    try {
        const result = await pool.query(
            `SELECT 1 FROM webshop.users WHERE email = $1 LIMIT 1`,
            [email]
        )
        return result.rows.length > 0
    } catch (error) {
        throw new DatabaseError(
            `Failed proofing if user with email ${email} exist.`
        )
    }
}
```

## Mit roleback option
Wenn mehrere querys nötig sind, um ein Objekt zu erstellen, sollte die option genutzt werden, um bei einem fehler wieder alles rückgängig zu machen, um zu verhindern das nur das halbe objekt abgespeichert wird.
```javascript
/**
 * Creates a User in the Database
 * @param {string} username
 * @param {string} hashedPassword
 * @param {string} email
 * @returns {Promise<AuthUser>}
 * @throws {DatabaseError}
 */
async function createUser(username, hashedPassword, email) {
    const client = await pool.connect()
    try {
        //start query client, to be abel to rollback if needed
        await client.query("BEGIN")

        //save user information in db
        const result = await client.query(
            `INSERT INTO webshop.users (name, password, email) VALUES ($1, $2, $3) RETURNING id`,
            [username, hashedPassword, email]
        )
        const userId = result.rows[0].id

        //add default role to user
        await client.query(
            `INSERT INTO webshop.user_has_role (userid, roleid) VALUES ($1, $2)`,
            [userId, DEFAULT_ROLE_ID]
        )

        //executing all querys
        await client.query("COMMIT")
        return new AuthUser(userId, username, email, ["user"])
    } catch (error) {
        //When error is thrown, rollback
        await client.query("ROLLBACK")
        throw new DatabaseError(
            `Failed storing user data in the DB: ${error.message}`,
            { cause: error }
        )
    } finally {
        client.release()
    }
}
```
