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
```javascript
import { engine } from 'express-handlebars';
...

app.engine('hbs', engine({
    defaultLayout: 'main',
    extname: '.hbs'
}));
app.set('view engine', 'hbs');
app.set('views', '/Users/Fstn/ISEL/IPW/2526i-IPW-LEIC31N/aula15/views');

```

* Utilização
```javascript
//  route
app.get('/', (req, res) => {
    res.render('index', { title: 'IPW!' });
});
```

* Template Main
```html
<!DOCTYPE html>
<html>
    <head>
    <meta charset="UTF-8">
        <title>{{title}}</title>
    </head>
    <body>
    {{{body}}}
    </body>
</html>
```

* Template Página
```html
<h1>Olá {{title}}</h1>
```

# Funcionalidades do Handlebars
* IFs
```html
{{#if isLoggedIn}}
    <p>Welcome back!</p>
    {{else}}
    <p>Please log in.</p>
{{/if}}
```

* Iteração
```html
<ul>
{{#each items}}
    <li>{{this}}</li>
{{/each}}
</ul>
```

* Incluir outros templates
```html
{{> header}}
```

* Helpers
```javascript
helpers: {
    upper: (text) => text.toUpperCase()
}
```
```html
<p>{{upper "hello world"}}</p>
```