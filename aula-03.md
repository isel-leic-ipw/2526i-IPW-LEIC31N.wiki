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

***

**Exercicio #1 filterProperties(propNames,obj)**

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

***

**Exercicio #2 filterPropertiesN(propNames,objs)**

Receives a string array in propNames and an object array in objs.
Returns a new object array with objects produced by applying the filterProperties function with propNames to each object in objs.

NOTE: In this implementation, the usage of any cycle instruction (for/while) or the Array.forEach method reduces the grade by 50%.

```javascript
const objs = [
   {a: 1, b: 'Thor', c: [1,2,3], d: {x: 10}, e: 2, f: 'Captain America'},
   {b: 'Hulk', a: [1,2,3], d: {x: 10}, e: 2, g: false}, 
   {x: 'Vision', y: false}
]

const props = ['b', 'd', 'g', 'a']
const objsFiltered = filterPropertiesN(props, objs)
/*
 objsFiltered: [
   {a: 1, b: 'Thor', d: {x: 10}},
   {b: 'Hulk', a: [1,2,3], d: {x: 10}, g: false}, 
   { }
 ]
*/

```

***

**Exercicio #3 Override console.log**

Write a JavaScript function that overrides the default console.log behavior so that every message logged to the console is automatically prefixed with the current date and time.

Note: You can use Date() to get a string with the current date and time in the default format.

Example:
```javascript
console.log("Hello, world!");

````


Output
```javascript
Mon Sep 15 2025 10:42:30 GMT+0000 (Coordinated Universal Time) - Hello, world!

````




