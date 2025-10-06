# Delivery


This first practical assignment has 2 parts, and it should be **implemented and delivered individually** by each student. The delivery dates are the following:


- **Part1:** 13/10/2025 - 23h59.
- **Part2:** 19/10/2025 - 23h59.


## **Delivery method**


The delivery method is done in 2 steps:


- In Github Classroom, use [this invitation link](https://classroom.github.com/a/V5wm_9OD). Following this link, login with your github user account and select your student id to make the correspondence between them, so that a private Github repository is created. The assignment should be delivered in this repository, by creating a tag called `A1-P1`. If you need to make some ammend to the delivery, just create another tag named `A1-P1.1`, `A1-P1.2`, etc.


## Part 1 - JavaScript Functions


Implement the following JavaScript function and create **MOCHA TESTS** that confirm the described behavior:




# Exercise 1 – Validate Array Elements


**Objective:** 
Write a function `validateArrayElements(arr, elementValidator)` that validates each element of an array using a given validation function.


**Requirements:** 
- Return an **array of objects**. 
- Each object should have: 
 - `value`: the original element 
 - `isValid`: a boolean indicating whether the element passed the validation 


**Examples:**


**Numbers:**
```javascript
const numbers = [2, 3, 4, 5];
console.log(validateArrayElements(numbers, n => n % 2 === 0));
/*
[
 { value: 2, isValid: true },
 { value: 3, isValid: false },
 { value: 4, isValid: true },
 { value: 5, isValid: false }
]
*/
```


**Objects:**
```javascript
const products = [
 { name: "Laptop", category: "Electronics" },
 { name: "Shirt", category: "" },
 { name: "Chair", category: "Furniture" }
];
console.log(validateArrayElements(products, p => p.category.length > 0));
/*
[
 { value: { name: "Laptop", category: "Electronics" }, isValid: true },
 { value: { name: "Shirt", category: "" }, isValid: false },
 { value: { name: "Chair", category: "Furniture" }, isValid: true }
]
*/
```


# Exercise 2 – Validate and Correct Array


**Objective:** 
Write a function `validateAndCorrectArray(arr, elementValidator, defaultValue)` that returns an object containing: 


1. `correctedArray`: array with invalid elements replaced by `defaultValue` 
2. `invalidElements`: array of the original invalid elements 


**Requirements:** 
- Use the function from **Exercise 1** to validate each element **only once**. 




**Examples:**


**Numbers:**
```javascript
const numbers = [2, 3, 4, 5];
const result = validateAndCorrectArray(numbers, n => n % 2 === 0);


console.log(result.correctedArray);  // [2, 0, 4, 0]
console.log(result.invalidElements); // [3, 5]
```


**Objects:**
```javascript
const products = [
 { name: "Laptop", category: "Electronics" },
 { name: "Shirt", category: "" },
 { name: "Chair", category: "Furniture" }
];
const defaultProduct = { name: "Unknown", category: "Misc" };
const resultProducts = validateAndCorrectArray(products, p => p.category.length > 0, defaultProduct);


console.log(resultProducts.correctedArray);
/*
[
 { name: "Laptop", category: "Electronics" },
 { name: "Unknown", category: "Misc" },
 { name: "Chair", category: "Furniture" }
]
*/
console.log(resultProducts.invalidElements);
/*
[
 { name: "Shirt", category: "" }
]
*/
```




# Exercise 3 – Array.prototype.partitionBy


**Objective:** 
Add a method `partitionBy(predicate)` to the `Array` prototype. This function splits the array into two arrays: 


- The first contains all elements that **satisfy** the `predicate`. 
- The second contains all elements that **do not satisfy** the `predicate`.




**Examples:**


**Numbers:**
```javascript
const numbers = [1, 2, 3, 4, 5, 6];
const [evens, odds] = numbers.partitionBy(n => n % 2 === 0);
console.log(evens); // [2, 4, 6]
console.log(odds);  // [1, 3, 5]
```


**Objects:**
```javascript
const users = [
   { name: "Alice", age: 25 },
   { name: "Bob", age: 17 },
   { name: "Charlie", age: 30 }
];
const [adults, minors] = users.partitionBy(u => u.age >= 18);
console.log(adults);
/*
[
 { name: "Alice", age: 25 },
 { name: "Charlie", age: 30 }
]
*/
console.log(minors);
/*
[
 { name: "Bob", age: 17 }
]
*/
```


**Hint:** You can use `reduce` to build both arrays in a single pass.


# Exercise 4 – checkItemsExist 


**Objective:**
Implement `checkItemsExist(validItems, key)` that **returns a function**. The returned function takes an array of items and returns `true` if **all items exist in `validItems` based on the given key**, otherwise `false`. 


**Examples:**


**Products:**
```javascript
const validProducts = [
   { sku: "A123", name: "Laptop" },
   { sku: "B456", name: "Mouse" },
   { sku: "C789", name: "Keyboard" }
];


const checkProducts = checkItemsExist(validProducts, "sku");


console.log(checkProducts([{ sku: "A123" }, { sku: "B456" }])); // true
console.log(checkProducts([{ sku: "A123" }, { sku: "X999" }])); // false
```
**Hint:**
- Use `map` to extract the valid keys.
- Use `every` and `includes` to check if all items exist.




# Exercise 5 – timeExecution


**Objective:**
Create a function `timeExecution(object, method)` that overrides a specified method of an object to measure and log the time it takes to execute.


**Requirements:**
- The original method should still behave as before.
- Every time the method is called, log the execution time in milliseconds.




**Example:**
```javascript
const obj = {
   compute(x) {
       return x * 2; // simplified computation
   }
};


timeExecution(obj, 'compute');
console.log(obj.compute(5)); // Logs execution time, e.g, returns 10
console.log(obj.compute(10)); // Logs execution time, e.g, returns 20
```


**Hint:**
- Use `performance.now()` (or `Date.now()`) to measure time.
- Use `apply` to call the original method with the correct context and arguments.


# Part 2 - Node application

## Foreword

This part requires that your code makes HTTP requests to the [Football API](https://www.football-data.org/).
To access this API, each student must have the API key that identifies the student application's requests (obtain by email after sign in). That key must be included in the header X-Auth-Token of each HTTP request. Note that this is a free API, and therefore it has [rate limits](https://www.football-data.org/pricing) for your requests. Be sure you understand and comply to these limits.

## Application requirements

This application reads event ids from a json file, with the following format:

```json
{
  "teams-ids" : [
      "1903",
      "496",
      "498",
      "503"
  ]
}

```

 and produces a  JSON file containing the name of the players of each team  (if one exists), as shown in following example:

```json
{
  {
    id: 1903,
    name: 'Sport Lisboa e Benfica',
    players: [
      'Anatolii Trubin',
      'Samuel Soares',
      'Diogo Ferreira',
      'Gonçalo Sobral',
      'Joshua Wynder',
      'Gonçalo Oliveira',
      'Leandro Santos',
      'Rafa Obrador',
      'Heorhii Sudakov',
      'Andreas Schjelderup',
      'Richard Rios',
      'Franjo Ivanovic',
      'Diogo Prioste',
      'Nuno Félix',
      'João Veloso',
      'Vangelis Pavlidis',
      'João Rêgo',
      'Samuel Dahl',
      'Enzo Barrenechea',
      'Leandro Barreiro Martins',
      'Amar Dedić',
      'Alexander Bah',
      'Fredrik Aursnes',
      'Bruma',
      'Dodi Lukebakio',
      'Nicolás Otamendi',
      'Manu Silva',
      'Antonio Silva',
      'Gianluca Prestianni',
      'Tomas Araujo',
      'Henrique Araujo'
    ]
  },
  {
    id: 496,
    name: 'Rio Ave FC',
    players: [
      'Kevin Chamorro',       'Cezary Miszta',
      'Alfonso Pastor',       'Pedro Virgínia',
      'Omar Richards',        'Jakub Brabec',
      'Georgios Liavas',      'Jonathan Panzo',
      'Joao Tome',            'Nikos Athanasiou',
      'Andreas Ndoj',         'Francisco Petrasso',
      'Vinicius Cressi',      'Julien Lomboto',
      'Lorent Talla',         'Theofanis Bakoulas',
      'Antonis Papakanellos', 'Rafael Genuino',
      'Dijar Ferati',         'Marc Gual Huguet',
      'Dario Špikić',         'Clayton',
      'Tobias Medina',        'Karem Zoabi',
      'Valentim Sousa',       'Naziru Shuabiu',
      'Brandon Aguilera',     'João Graça',
      'André Luiz',           'Nelson Abbey',
      'Ole Pohlmann',         'Tamás Nikitscher',
      'Marious Vrousai',      'Eric da Silva Moreira',
      'Amine Rehmi'
    ]
  },
  {
    id: 498,
    name: 'Sporting Clube de Portugal',
    players: [
      'Rui Silva',
      'João Virgínia',
      'Diego Calai',
      'Francisco Silva',
      'Georgios Vagiannidis',
      'Zeno Debast',
      'Eduardo Quaresma',
      'Ousmane Diomande',
      'Rayan Lucas',
      'Maximiliano Araújo',
      'Giorgi Kochorashvili',
      'Alisson Santos',
      'João Simões',
      'Eduardo Felicíssimo',
      'Kaua Wellhington Oliveira Pinto',
      'Luis Suárez',
      'Fotis Ioannidis',
      'Mauro Couto',
      'Geovany Quenda',
      'Lucas Anjos',
      'Gonçalo Inácio',
      'Geny Catamo',
      'Daniel Bragança',
      'Pedro Gonçalves',
      'Morten Hjulmand',
      'Ricardo Mangas',
      'Hidemasa Morita',
      'Nuno Santos',
      'Matheus Reis',
      'Trincão',
      'Jerry St. Juste',
      'Rodrigo Ribeiro',
      'Ivan Fresneda',
      'Mateo Tanlongo'
    ]
  },
  {
    id: 503,
    name: 'FC Porto',
    players: [
      'Diogo Costa',       'Andorinha',
      'Cláudio Ramos',     'Diogo Fernandes',
      'Dominik Prpić',     'Martim Fernandes',
      'Gabriel Brás',      'William da Silva',
      'Tomás Pérez',       'Victor Froholdt',
      'Rodrigo Mora',      'André Oliveira',
      'Deniz Gul',         'Bryan Caicedo',
      'André Miranda',     'Alan Varela',
      'Gabriel Veiga',     'Jakub Kiwior',
      'Borja Sainz',       'Zaidu Sanusi',
      'Moura',             'Nehuén Pérez',
      'Stephen Eustáquio', 'Jan Bednarek',
      'Luuk de Jong',      'Pablo Rosario',
      'Yann Karamoh',      'Pepê',
      'Pedro Lima',        'Samu Omorodion',
      'Angel Alarcon',     'Alberto Baio'
    ]
  }
}

{
 "teams": [
   {
     “id”: xxxx,
     “name”: “xxxx”,
     “players” : [ 
	“player1”,
	“player2”,
	“playerN”
       ] 
   },
   {
     “id”: xxxx,
     “name”: “xxxx”,
     “players” : [ 
	“player1”,
	“player2”,
	“playerN”
       ] 
   },
    {
     “id”: xxxx,
     “name”: “xxxx”,
     “players” : [ 
	“player1”,
	“player2”,
	“playerN”
       ] 
   }
 ]
}

```

Implement two versions of the application:

1. Using Promises explicitly
2. Using the async/await style

REMARK: The students should consider and find solutions for the limitations of this free API, namely the Rate Limits in terms of the number of requests per day and per second.

REMARK2: Don't forget the **MOCHA TESTS!!!!**


