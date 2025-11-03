<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">

0 - Sumário
- Teoria sobre Server Side Rendering Vs ClientSide Rendering
- O HandleBars
- Orientações/Esclarecimentos sobre Trabalho prático #2

---

# Handlebars

* instalação
```
npm install express express-handlebars
```

* Preparar estrutra de template
```
├── server.js
└── views
   ├── index.hbs
   └── layouts
       └── main.hbs
```

* Configuração do handle bars
```
const exphbs = require('express-handlebars');
...
// Configure Handlebars as the view engine
app.engine('hbs', exphbs({
defaultLayout: 'index',
extname: '.hbs' // Use .hbs extension for templates
}));
app.set('view engine', 'hbs');
```
