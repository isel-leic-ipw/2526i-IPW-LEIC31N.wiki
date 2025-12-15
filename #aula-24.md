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
5. Routes da nossa aplicação
```javascript
app.post('/login', login)
app.post('/logout', logout)
app.get('/auth/home', homeAuthenticated)
app.get('/', homeNotAuthenticated)

app.listen(8080, () => console.log('Listening'))
```
6. Os respetivos handlers
```javascript
// Servir o '/auth/home'
function homeAuthenticated(req, res){
    if(req.isAuthenticated()) //ou req.user
    {
        res.send(homeAuthenticatedHTML(req.user.username))
    }else{
        res.status(401).send("not authorized")
    }
}
// servir o '/'
function homeNotAuthenticated(req, res){
    res.send(homeNotAuthenticatedHTML)
}

// servir o '/login'
function login(req, res){
    console.log(`login  ${req.body.username}`)
    if(validateUser(req.body.username, req.body.password)){
        req.login(users[req.body.username], (err)=>{
            if(err){
                console.log('error :' + error) //TODO
            }else{
                console.log('login success')
            }
            res.redirect('/auth/home')
        })
    }else{
        console.log('not a valid User')
        res.status(401).send('not a valid User');
    }
    
    function validateUser(username, password){
        return users[username] && users[username].password === password;
    }
}
// servir o logout
function logout(req, res){
    console.log("logout called")
    req.logout(()=>res.redirect("/"))
    
}
```
7. Auxiliares
```javascript
//-- HTML templates
const homeNotAuthenticatedHTML = `
    <html>
        <head>
            <meta charset='utf-8'>
            <Title> Demo Passport </Title>
        </head>
        <body>
            <h1>Hello Unknown</h1>
            <form action="/login" method="post">
                Username: <input type="text" name="username">
                Password: <input type="password" name="password">
                <input type="submit" value="Login">
            </form>
        </body>
    </html>`

const homeAuthenticatedHTML = (username) => 
    `<html>
        <head>
            <meta charset='utf-8'>
            <Title> Demo Passport </Title>
        </head>
        <body>
            <h1>Hello ${username}</h1>
            <form action="/logout" method="post">
                <input type="submit" value="Logout">
            </form>
        </body>
    </html>`
```

---

# Teste
* Página inicial de login[http://localhost:8080/](http://localhost:8080/){:target="_blank" rel="noopener"}
* Página interna 'Home' Sem login [isAuthenticated](http://localhost:8080/auth/home)
* Comprovar cookie


