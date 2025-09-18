# Parte 1 - Setup do ambiente de trabalho
1. vscode
[https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)
1. nodejs
[https://nodejs.org/pt/download](https://nodejs.org/pt/download)
1. git
[https://git-scm.com/downloads](https://git-scm.com/downloads)

# Parte 2 - Git
1. [Introdução ao GIT](https://github.com/isel-leic-ipw/2526i-IPW-LEIC31N/wiki/Git)


# Parte 3 - Exercícios
1. Exercicio #1
**filterProperties(propNames,obj)**

Receives a string array in propNames and an object in obj.
Returns a new object with the properties from obj whose names are present in propNames.
If propNames contains names that do not exist in obj, those properties are not added to the returned object.

Example
```javascript
const o = {a: 1, b: 'Thor', c: [1,2,3], d: {x: 10}, e: 2, f: 'Captain America'}

const props = ['b', 'd', 'g', 'a']
const oFiltered = filterProperties(props, o)
// oFiltered: {a: 1, b: 'Thor', d: {x: 10}}
```




