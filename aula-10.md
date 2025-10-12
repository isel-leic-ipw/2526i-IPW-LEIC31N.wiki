# Aula 10: HTML e CSS

## Parte 0 - Sumário
Conceitos fundamentais de **HTML** e **CSS**

**Duração total:** 1 hora  
- HTML (teoria + prática)  
- CSS (teoria + prática)

**Duração total:** 0,5 hora 
- Dúvidas trabalho


---

## Parte 1 – HTML

### O que é HTML
**HTML (HyperText Markup Language)** é a linguagem usada para estruturar o conteúdo de páginas web.  
Cada elemento é definido por **tags** que indicam o tipo e função de cada parte do conteúdo.

---

### Estrutura Base do Documento

```html
<!DOCTYPE html>
<html>
  <head>
    <title>A minha Primeira Página de IPW</title>
  </head>
  <body>
    <h1>Olá, Mundo!</h1>
    <p>Esta é a minha primeira página web de IPW</p>
  </body>
</html>
```


**Explicação rápida:**
- `<html>` → raiz do documento  
- `<head>` → informações sobre a página (título, estilos, scripts)  
- `<body>` → conteúdo visível no browser  

---

### Tags de Conteúdo

```html
<h1>Título principal</h1>
<h2>Subtítulo</h2>
<p>Parágrafo de texto.</p>
<a href="https://www.google.com">Link</a>
<img src="imagem.jpg" alt="Descrição da imagem">
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
<ol>
  <li>Primeiro</li>
  <li>Segundo</li>
</ol>
```


**Principais tags:**
- Títulos: `<h1>` até `<h6>`  
- Parágrafos: `<p>`  
- Listas: `<ul>`, `<ol>`, `<li>`  
- Links: `<a>`  
- Imagens: `<img>`

---

### Outros componentes de Página
**Tags:**
- `<button>` – Botão de ação
- `<form>` – formulário
- `<select>` – Drop Down
- `<div>` – Container agrupador
- `<script>` – Container agrupador
- `<a>` – Hiperlink
- `<img>` – Imagem
- `<table>` & `<tr>` & `<td>` – tabelas?
- `<iframe>` – Incluir uma página em outra
- `<link>` – Importação de ficheiros css
- `<style>` – Embeber css

  

---

## Parte 2 – CSS

### O que é CSS
**CSS (Cascading Style Sheets)** define a aparência visual do HTML.  
Pode ser aplicado de três formas:  
1. Inline – diretamente no elemento  
2. Interno – dentro da tag `<style>` no `<head>`  
3. Externo – num ficheiro separado `.css`

---

### Sintaxe Básica
```html
<seletor> {
  propriedade: valor;
}
```

### Exemplo
```html
body {
  font-family: Arial;
  background-color: #f4f4f4;
}

h1 {
  color: #0078d4;
}
```

---

### Seletores e Propriedades Comuns

```html
/* Por tag */
p { color: gray; }

/* Por classe */
.intro { font-size: 18px; }

/* Por id */
#principal { border: 1px solid black; }

/* Por relação (descendente) */
nav a { text-decoration: none; }
```

**Tipos de seletores:**
- Por tag (ex: `p`)  
- Por classe (ex: `.intro`)  
- Por id (ex: `#principal`)  
- Por relação (ex: `nav a`)

**Propriedades úteis:**
- **Cores:** `color`, `background-color`  
- **Texto:** `font-size`, `font-family`, `text-align`  
- **Espaçamento:** `margin`, `padding`  
- **Bordas:** `border`  
- **Layout:** `display`, `width`, `height`

---

## Exemplo Completo

Cria dois ficheiros:  
- `index.html`  
- `style.css`  

**index.html**
```html
<!DOCTYPE html>
<html>
<head>
  <title>Exemplo HTML + CSS</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Bem-vindo!</h1>
  </header>

  <main>
    <p class="intro">Esta é uma página de exemplo com HTML e CSS.</p>
    <a href="#">Saiba mais</a>
  </main>

  <footer>
    <p>© 2025 Aula Web</p>
  </footer>
</body>
</html>
```
**style.css**
```html
body {
  font-family: Arial, sans-serif;
  background-color: #eef2f3;
  margin: 0;
  padding: 0;
}

header {
  background-color: #0078d4;
  color: white;
  padding: 10px;
  text-align: center;
}

main {
  padding: 20px;
}

a {
  color: #0078d4;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

footer {
  background-color: #333;
  color: white;
  text-align: center;
  padding: 10px;
}

```
---

## 🧩 Atividade Prática
1. Adiciona uma **lista de links** no `<nav>` e aplica estilos com CSS.  
2. Muda a cor de fundo do `<header>` e a cor do texto no `<footer>`.  
3. Experimenta alterar o tipo de letra e o tamanho dos parágrafos.

---

## 🧠 Recapitulação
- O **HTML** define a estrutura.  
- O **CSS** define o estilo.  
- Juntos, constroem a base de qualquer página web.

---

## 🔗 Ferramentas Úteis
- [MDN Web Docs – HTML](https://developer.mozilla.org/pt-BR/docs/Web/HTML)  
- [MDN Web Docs – CSS](https://developer.mozilla.org/pt-BR/docs/Web/CSS)  
- [CodePen.io](https://codepen.io/) – para testar código online  
- [Visual Studio Code](https://code.visualstudio.com/) – editor recomendado