<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">

# Sumário
- Passport

---

# Checklist
1. Instalar dependencias
```javascript
import express from 'express'
import expressSession from 'express-session'
import passport from 'passport'
const app = express() 
```
2. Inicialização
```javascript
app.use(express.urlencoded({extended:false}))
app.use(expressSession({secret : 'IPW 2025', resave : true, saveUninitialized : true}))
app.use(passport.initialize())
app.use(passport.session())
```
3. Estrutura de utilizadores
```javascript
const users = {
	admin: { username: 'admin', email:'admin@mail.pt', password: 'admin' },
	guest: { username: 'guest', email:'guest@mail.pt', password: '1234'  },
}
```
4. Serializadores
```javascript
passport.serializeUser(serializeUser)
passport.deserializeUser(deserializeUser)

//dado um objeto User, devolve o username
function serializeUser(user, done){
    console.log("serializeUser")
    done(null, user.username)
}

//dado um username, devolve um objeto User
function deserializeUser(username, done){
    console.log("deserializeUser")
    done(null, users[username])
}
```






