# JavaScript Variables and Values

## Variables Declaration

### `let`
- Block scope
- Value can be initialized only after declaration
- Variable name cannot be redeclared
- Value can be reassigned

```javascript
let x;
x = 10;
x = 20; // valid
let y = 5;
// let x = 30; // Error: Identifier 'x' has already been declared
```

### `const`
- Block scope
- Value must be initialized at the time of declaration
- Variable cannot be redeclared
- Value cannot be reassigned

```javascript
const a = 10;
// const a = 20; // Error: Identifier 'a' has already been declared
// a = 30; // Error: Assignment to constant variable
```

### `var`
- Function scope (not block scope)
- Value can be initialized before or after declaration
- Variable can be redeclared (should avoid using `var`)
- Value can be reassigned

```javascript
var z;
z = 10;
z = 20; // valid
var z = 30; // valid but should avoid using `var`
```

## Values

### Primitive Values

#### String

##### Template String (``)
- Used to add JavaScript expressions inside strings using `${}`
- Expressions: variables, operators, function calls

```javascript
let name = "John";
let greeting = `Hello, ${name}!`; // "Hello, John!"
let sum = `The sum is ${5 + 10}`; // "The sum is 15"
```

##### Properties
- `length`

```javascript
let str = "Hello";
console.log(str.length); // 5
```

##### Methods
- `toUpperCase`
- `toLowerCase`
- `charAt`
- `at`
- `slice`
- `replace`
- `replaceAll`
- `split`
- `trim`
- `includes`
- `repeat`
- `match` (with regex)

```javascript
let str = "hello world";

console.log(str.toUpperCase()); // "HELLO WORLD"
console.log(str.toLowerCase()); // "hello world"
console.log(str.charAt(0)); // "h"
console.log(str.at(-1)); // "d"
console.log(str.slice(0, 5)); // "hello"
console.log(str.replace("world", "everyone")); // "hello everyone"
console.log(str.replaceAll("l", "x")); // "hexxo worxd"
console.log(str.split(" ")); // ["hello", "world"]
console.log(str.trim()); // "hello world"
console.log(str.includes("world")); // true
console.log(str.repeat(2)); // "hello worldhello world"
console.log(str.match(/\w+/g)); // ["hello", "world"]
```

#### Regular Expressions (Regex)

- Syntax: `let regex = /pattern/;`

```javascript
let str = "The quick brown fox";
console.log(str.replace(/quick/, "fast")); // "The fast brown fox"
console.log(str.replace(/quick/g, "fast")); // "The fast brown fox"
console.log(str.split(/,\s/)); // ["apple", "banana", "cherry"]

// Validate phone number
let phoneNumber = "123-456-7890";
let phoneNumberRegex = /\d{3}-\d{3}-\d{4}/;
console.log(phoneNumberRegex.test(phoneNumber)); // true

// Validate start and end of string
let startRegex = /^The/i;
let endRegex = /fox$/i;
console.log(startRegex.test(str)); // true
console.log(endRegex.test(str)); // true

// Multi-word match
let str2 = "quick the brown fox";
console.log(str2.replace(/(quick|brown)/g, "test")); // "test the test fox"
let str3 = "welcome to india";
let regex = /(welcome|india)/;
console.log(regex.test(str3)); // true
```

#### Convert String

- Convert "welcome to india" to "Welcome To India"

```javascript
let sentence = "welcome to india";

// Using split, map, slice, and template string
let result = sentence
  .split(" ")
  .map(word => `${word.at(0).toUpperCase()}${word.slice(1)}`)
  .join(" ");
console.log(result); // "Welcome To India"

// Using split and replace
let result2 = sentence
  .split(" ")
  .map(word => word.replace(word.at(0), word.at(0).toUpperCase()))
  .join(" ");
console.log(result2); // "Welcome To India"
```

- Convert "$150" to 150 (number)

```javascript
let value = "$150";
console.log(Number(value.replace("$", ""))); // 150

let value2 = "$15$4";
console.log(Number(value2.replaceAll("$", ""))); // 154

let price = "$150#%hghhhjjhjh";
console.log(Number(price.replace(/[\D]/g, ""))); // 150

console.log(Number(value.slice(1))); // 150

let value3 = "$150";
console.log(Number(value3.match(/\d+/g).join(""))); // 150
```

#### Number

##### Methods

- `Number.isNaN()`
- `parseInt`
- `parseFloat`

```javascript
console.log(Number.isNaN(NaN)); // true

console.log(Number.parseInt("12.30")); // 12
console.log(Number.parseFloat("12.30")); // 12.3

console.log(parseInt("150")); // 150
console.log(parseFloat("12.30")); // 12.3
```

##### Prototype Methods

- `toFixed`
- `toString`

```javascript
let num = 10.456;
console.log(num.toFixed()); // "10"
console.log(num.toFixed(2)); // "10.46"
console.log(num.toString()); // "10.456"
```

##### Convert Other Values to Number

```javascript
console.log(Number("1234")); // 1234
console.log(+"1234"); // 1234

console.log(Number("")); // 0
console.log(Number(true)); // 1
console.log(Number(false)); // 0
console.log(Number("ABC12")); // NaN
console.log(Number(undefined)); // NaN
console.log(Number(null)); // 0
console.log(Number({})); // NaN
console.log(Number([])); // 0
console.log(Number(() => {})); // NaN
```

#### Boolean

##### Convert Other Values to Boolean

```javascript
console.log(Boolean(0)); // false
console.log(Boolean(1)); // true
console.log(Boolean("")); // false
console.log(Boolean("hello")); // true
console.log(Boolean(null)); // false
console.log(Boolean(undefined)); // false
console.log(Boolean({})); // true
console.log(Boolean([])); // true

// Shortcut
console.log(!!"hello"); // true
console.log(!!null); // false

// Toggle value
console.log(!"hello"); // false
console.log(!null); // true
```

##### Operators

```javascript
let x = 5;
let y = 10;

console.log(x == y); // false
console.log(x === 5); // true
console.log(x != y); // true
console.log(x !== y); // true
console.log(x > y); // false
console.log(x >= 5); // true
console.log(x < y); // true
console.log(x <= 5); // true
```

#### If Condition

##### False and Does Not Run

```javascript
if (false) { console.log("Falsy"); }
if (0) { console.log("Falsy"); }
if ("") { console.log("Falsy"); }
if (null) { console.log("Falsy"); }
if (undefined) { console.log("Falsy"); }
if (NaN) { console.log("Falsy"); }
```

##### True and Will Run

```javascript
if (true) { console.log("Truthy"); }
if (1) { console.log("Truthy"); }
if ("hello") { console.log("Truthy"); }
if ([]) { console.log("Truthy"); }
if ({}) { console.log("Truthy"); }
if (" ") { console.log("Truthy"); }
```

#### Undefined

- `typeof undefined` is `undefined`
- It is a system value assigned to a variable once it is declared and value not assigned.
- Default value of any variable is `undefined`.

#### Null

- `typeof null` is `object`
- It is the value assigned by the user.
- It is not a system value.

#### NaN

- `typeof NaN` is `number`
- It is the system value assigned to a variable when other values are converted to a number and have values other than numbers.

### Non-Primitive Values

#### Array

##### Create Array

- Use `[]` (default)
- Use `Array()`

```javascript
let arr = [];
let arr2 = new Array(4); // [undefined, undefined, undefined, undefined]
```

##### Create New Array Using Existing Array

- `slice`

```javascript
let arr = [4, 5, 6, 7];
let arr1 = arr.slice(0, 3);
arr1[2] = 10;
console.log(arr); // [4, 5, 6, 7]
console.log(arr1); // [4, 5, 10]
```

- `concat`

```javascript
let arr1 = [

12, 2, 3];
let arr2 = [4, 5, 6];
let arr3 = arr1.concat(arr2, 4, 5, 67);
console.log(arr3); // [12, 2, 3, 4, 5, 6, 4, 5, 67]
```

- Spread Operator `...`

```javascript
let arr = [4, 5, 6, 7];
let arr1 = [...arr, 8, 9, 10];
console.log(arr1); // [4, 5, 6, 7, 8, 9, 10]
```

- `map`

```javascript
let arr = [1, 4, 5];
let mappedArr = arr.map(value => (value % 2 === 0 ? { [value]: 'even' } : { [value]: 'odd' }));
console.log(mappedArr); // [{1: 'odd'}, {4: 'even'}, {5: 'odd'}]

let arr2 = [10, 12, 13];
let mappedArr2 = arr2.map(value => ({ [value]: 'age' }));
console.log(mappedArr2); // [{10: 'age'}, {12: 'age'}, {13: 'age'}]
```

- `filter`

```javascript
let arr = [12, 15, 16];
let filteredArr = arr.filter(value => value > 15);
console.log(filteredArr); // [16]
```

- `reduce`

```javascript
let arr = [12, 15, 16];
let reducedObj = arr.reduce((init, value, index) => {
  const key = `age${index + 1}`;
  return { ...init, [key]: value };
}, {});
console.log(reducedObj); // {age1: 12, age2: 15, age3: 16}

let sum = arr.reduce((init, value) => init + value, 0);
console.log(sum); // 43

let data = [
  { category: "Fruits", price: "$1", stocked: true, name: "Apple" },
  { category: "Vegetables", price: "$2", stocked: true, name: "Spinach" },
  { category: "Vegetables", price: "$4", stocked: false, name: "Pumpkin" },
  { category: "Vegetables", price: "$1", stocked: true, name: "Peas" },
  { category: "Fruits", price: "$1", stocked: true, name: "Dragonfruit" },
  { category: "Fruits", price: "$2", stocked: false, name: "Passionfruit" }
];

let groupedByCategory = data.reduce((init, value) => {
  const { category } = value;
  const key = category.toLowerCase();
  const prevValues = init[key] ?? [];
  return { ...init, [key]: [...prevValues, value] };
}, {});
console.log(groupedByCategory);

let namesArray = data.reduce((init, { name }) => [...init, name], []);
console.log(namesArray);

let namesArray2 = data.map(({ name }) => name);
console.log(namesArray2);
```

##### Add or Store Value to the Array

```javascript
let arr = [];
arr[0] = 12;
console.log(arr); // [12]
```

##### Access or Get the Value from Array

```javascript
let arr = [4, 5, 6, 7];
console.log(arr[2]); // 6
```

##### Values Availability in Array

- `includes`

```javascript
let arr = [1, 'welcome', [], {}];
console.log(arr.includes('welcome')); // true
console.log(arr.includes([])); // false
console.log(arr.includes(1)); // true
```

- `some`

```javascript
let arr = [12, 15, 16];
console.log(arr.some(value => value > 15)); // true
```

- `every`

```javascript
let arr = [12, 15, 16];
console.log(arr.every(value => value > 10)); // true
```

#### Object

```javascript
let obj = {
  name: "John",
  age: 30
};
console.log([obj.name](http://obj.name/)); // "John"
console.log(obj['age']); // 30

obj.name = "Doe";
console.log(obj.name); // "Doe"
```

#### Function

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}
console.log(greet("John")); // "Hello, John!"

const add = (a, b) => a + b;
console.log(add(5, 10)); // 15
```

---

Feel free to ask if you need more examples or further details!