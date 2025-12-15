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




