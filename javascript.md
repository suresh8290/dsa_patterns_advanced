# ⚡ JavaScript Mastery Roadmap
### Beginner → Intermediate → Advanced → Full-Stack Interview Ready

> Learn JavaScript visually. Understand concepts, visualize execution, remember with tricks, and practise with real code.

![JavaScript](https://img.shields.io/badge/JavaScript-Mastery-yellow?logo=javascript)
![Level](https://img.shields.io/badge/Level-Beginner--Advanced-blue)
![Focus](https://img.shields.io/badge/Focus-Full--Stack%20%7C%20Interviews-green)
![Learning](https://img.shields.io/badge/Learning-Visual%20%2B%20Practical-purple)

---

## 📚 Table of Contents

- [1. Complete Learning Map](#1--complete-learning-map)
- [2. JavaScript Fundamentals](#2--javascript-fundamentals)
- [3. Functions and Scope](#3--functions-and-scope)
- [4. Execution Context and Call Stack](#4--execution-context-and-call-stack)
- [5. Closures and Lexical Scope](#5--closures-and-lexical-scope)
- [6. Arrays and Objects](#6--arrays-and-objects)
- [7. Asynchronous JavaScript](#7--asynchronous-javascript)
- [8. Event Loop](#8--event-loop)
- [9. Advanced JavaScript](#9--advanced-javascript)
- [10. DOM and Browser](#10--dom-and-browser)
- [11. Node.js and Full Stack](#11--nodejs-and-full-stack)
- [12. JavaScript Coding Patterns](#12--javascript-coding-patterns)
- [13. Interview Quick Revision](#13--interview-quick-revision)
- [14. Practice Resources](#14--practice-resources)
- [15. Progress Tracker](#15--progress-tracker)

---

# 1. 🗺️ Complete Learning Map

The complete journey from zero to advanced JavaScript:

```mermaid
flowchart TD
    A["JavaScript Mastery"] --> B["Beginner"]
    B --> B1["Variables & Data Types"]
    B --> B2["Operators & Conditions"]
    B --> B3["Loops"]
    B --> B4["Functions"]
    
    B --> C["Intermediate"]
    C --> C1["Scope & Hoisting"]
    C --> C2["Closures"]
    C --> C3["Arrays & Objects"]
    C --> C4["this Keyword"]
    
    C --> D["Asynchronous JS"]
    D --> D1["Callbacks"]
    D --> D2["Promises"]
    D --> D3["Async/Await"]
    D --> D4["Event Loop"]
    
    D --> E["Advanced"]
    E --> E1["Prototypes"]
    E --> E2["Classes"]
    E --> E3["Memory Management"]
    E --> E4["Modules"]
    E --> E5["Generators & Iterators"]
    
    E --> F["Full Stack"]
    F --> F1["DOM & Browser"]
    F --> F2["Node.js"]
    F --> F3["Express"]
    F --> F4["React"]
    F --> F5["Database & APIs"]
```

### Learning priority

| Priority | Topics | Interview importance |
|---|---|---|
| 🔥 Must know | Variables, functions, arrays, objects | Very high |
| 🔥 Must know | Scope, hoisting, closures, `this` | Very high |
| 🔥 Must know | Promises, async/await, event loop | Very high |
| ⭐ Important | Prototypes, classes, inheritance | High |
| ⭐ Important | DOM, events, modules | High |
| 🚀 Advanced | Generators, iterators, memory | Medium–High |

---

# 2. 🧱 JavaScript Fundamentals

## 2.1 What is JavaScript?

**Definition:** JavaScript is a high-level, dynamically typed programming language used to build interactive web applications and server-side applications.

### The web development triangle

```mermaid
flowchart TD
    A["Web Application"] --> B["HTML"]
    A --> C["CSS"]
    A --> D["JavaScript"]
    B --> E["Structure"]
    C --> F["Appearance"]
    D --> G["Behaviour"]
```

**Quick trick:** HTML = Skeleton | CSS = Clothes | JavaScript = Brain/Behaviour.

## 2.2 Variables: var, let and const

Variables store data.

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function | Block | Block |
| Reassignment | Yes | Yes | No |
| Redeclaration in same scope | Yes | No | No |
| Hoisted | Yes | Yes | Yes |
| Access before initialization | `undefined` | TDZ error | TDZ error |

```js
var name = "Suresh";
let age = 22;
const country = "India";

age = 23; // Allowed
// country = "USA"; // TypeError
```

### Remember with this trick

- `var` → Function scoped.
- `let` → Block scoped and changeable.
- `const` → Block scoped and not reassignable.

⚠️ `const` does not make objects immutable. Their properties can still change.

## 2.3 Data Types

```mermaid
flowchart TD
    A["JavaScript Data Types"] --> B["Primitive"]
    A --> C["Non-Primitive"]
    B --> D["String"]
    B --> E["Number"]
    B --> F["Boolean"]
    B --> G["Undefined"]
    B --> H["Null"]
    B --> I["BigInt"]
    B --> J["Symbol"]
    C --> K["Object"]
    K --> L["Array"]
    K --> M["Function"]
```

**Easy definition:** A data type tells JavaScript what kind of value is being stored.

### Memory trick

**Primitive = Value; Non-primitive = Object reference.**

Important interview concept:

```js
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
```

Primitive values are copied by value.

```js
let user1 = { name: "Suresh" };
let user2 = user1;

user2.name = "Rahul";

console.log(user1.name); // Rahul
```

Both variables refer to the same object.

## 2.4 Operators

| Operator | Purpose | Example |
|---|---|---|
| `+` | Addition / concatenation | `5 + 2` |
| `-` | Subtraction | `5 - 2` |
| `*` | Multiplication | `5 * 2` |
| `/` | Division | `10 / 2` |
| `%` | Remainder | `10 % 3` |
| `**` | Exponentiation | `2 ** 3` |
| `==` | Loose equality | `5 == "5"` |
| `===` | Strict equality | `5 === "5"` |
| `&&` | Logical AND | `true && false` |
| `||` | Logical OR | `true || false` |
| `??` | Nullish fallback | `value ?? 0` |
| `?.` | Optional chaining | `user?.name` |

### Golden interview trick

```js
5 == "5"   // true
5 === "5"  // false
```

**Remember:** `==` allows type coercion; `===` checks type and value without coercion.

## 2.5 Type Conversion vs Type Coercion

| Conversion | Coercion |
|---|---|
| Explicitly performed | Automatically performed |
| Developer controls it | JavaScript performs it |
| `Number("10")` | `"10" - 2` |

```js
console.log(Number("10")); // 10
console.log("10" + 2);     // "102"
console.log("10" - 2);     // 8
```

**Quick trick:** `+` can join strings; `-` usually forces numeric conversion.

## 2.6 Conditions and Loops

```mermaid
flowchart TD
    A["Start"] --> B{"Condition?"}
    B -->|True| C["Execute Code"]
    C --> D["Update"]
    D --> B
    B -->|False| E["Exit Loop"]
```

| Concept | Use |
|---|---|
| `if/else` | Conditional execution |
| `switch` | Multiple fixed cases |
| `for` | Known iteration count |
| `while` | Repeat while condition is true |
| `do...while` | Execute at least once |
| `for...of` | Iterate values |
| `for...in` | Iterate enumerable keys |

**Remember:** `for...of` = Values; `for...in` = Keys.

---

# 3. ⚙️ Functions and Scope

## 3.1 Function Types

A function is a reusable block of code that performs a particular task.

### Function declaration

```js
function add(a, b) {
    return a + b;
}
```

### Function expression

```js
const add = function(a, b) {
    return a + b;
};
```

### Arrow function

```js
const add = (a, b) => a + b;
```

### Comparison

| Feature | Regular function | Arrow function |
|---|---|---|
| Own `this` | Yes | No |
| Own `arguments` | Yes | No |
| Constructor with `new` | Usually yes | No |
| Syntax | Traditional | Concise |
| `this` behavior | Call-dependent | Lexical |

**Memory trick:** Arrow functions borrow `this` from their surroundings.

## 3.2 Parameters vs Arguments

```js
function greet(name) {  // Parameter
    return `Hello ${name}`;
}

greet("Suresh");        // Argument
```

- Parameter = Variable in function definition.
- Argument = Actual value passed to function.

## 3.3 Function Concepts

| Concept | Easy definition | Memory trick |
|---|---|---|
| Callback | Function passed to another function | Function as input |
| Higher-order function | Takes or returns a function | Function handling function |
| Pure function | Same input produces same output without side effects | Predictable function |
| First-class function | Functions can be assigned, passed and returned | Function is a value |
| IIFE | Function invoked immediately after creation | Create + Run |
| Recursion | Function calls itself | Self-calling |

## 3.4 Scope

**Definition:** Scope determines where a variable can be accessed.

```mermaid
flowchart TD
    A["JavaScript Scope"] --> B["Global Scope"]
    A --> C["Function Scope"]
    A --> D["Block Scope"]
    B --> E["Accessible throughout its scope"]
    C --> F["Accessible inside function"]
    D --> G["Accessible inside block"]
```

### Example

```js
let globalVar = "Global";

function test() {
    let functionVar = "Function";

    if (true) {
        let blockVar = "Block";
        console.log(blockVar);
    }
}
```

**Quick trick:** Scope = Where can I access this variable?

## 3.5 Hoisting

**Definition:** Hoisting describes how JavaScript processes declarations before executing code in their scope.

```js
console.log(a); // undefined
var a = 10;
```

Internally, think of it as:

```js
var a;
console.log(a);
a = 10;
```

### Hoisting comparison

```mermaid
flowchart TD
    A["Declaration"] --> B{"Keyword?"}
    B -->|var| C["Hoisted and initialized as undefined"]
    B -->|let / const| D["Hoisted but uninitialized"]
    D --> E["Temporal Dead Zone"]
    E --> F["Access before initialization throws ReferenceError"]
```

**Memory trick:**

- `var` → Can access before assignment as `undefined`.
- `let/const` → Cannot access before initialization.
- Function declaration → Can generally be called before its declaration.

## 3.6 Temporal Dead Zone

**Definition:** TDZ is the period from entering a scope until a `let` or `const` variable is initialized.

```js
console.log(a); // ReferenceError
let a = 10;
```

**Quick trick:** Variable exists in the scope, but is not ready to use.

---

# 4. 🧠 Execution Context and Call Stack

## 4.1 Execution Context

**Definition:** Execution context is the environment in which JavaScript code is evaluated.

Types:

1. Global Execution Context
2. Function Execution Context
3. Eval Execution Context

### Execution lifecycle

```mermaid
flowchart TD
    A["JavaScript Code"] --> B["Global Execution Context"]
    B --> C["Creation Phase"]
    C --> D["Execution Phase"]
    D --> E["Function Called"]
    E --> F["New Function Execution Context"]
    F --> G["Creation Phase"]
    G --> H["Execution Phase"]
    H --> I["Function Returns"]
    I --> J["Context Removed from Stack"]
```

**Memory trick:** Create first, execute next.

## 4.2 Call Stack

**Definition:** A call stack is a LIFO data structure that tracks function execution.

```js
function first() {
    second();
}

function second() {
    third();
}

function third() {
    console.log("Hello");
}

first();
```

### Visual call stack

```mermaid
flowchart TD
    A["Global Context"] --> B["first()"]
    B --> C["second()"]
    C --> D["third()"]
    D --> E["console.log()"]
    E --> F["Return"]
    F --> G["Pop third"]
    G --> H["Pop second"]
    H --> I["Pop first"]
```

**Remember:** LIFO = Last In, First Out.

---

# 5. 🔐 Closures and Lexical Scope

## 5.1 Closure

**Definition:** A closure is a function that retains access to variables from its outer lexical scope, even after the outer function has finished executing.

```js
function counter() {
    let count = 0;

    return function() {
        count++;
        return count;
    };
}

const increment = counter();

console.log(increment()); // 1
console.log(increment()); // 2
console.log(increment()); // 3
```

### Visual flow

```mermaid
flowchart TD
    A["counter() called"] --> B["count = 0"]
    B --> C["Inner function returned"]
    C --> D["Outer function finishes"]
    D --> E["increment() called"]
    E --> F["Access remembered count"]
    F --> G["count becomes 1"]
    G --> H["Return 1"]
```

**Golden trick:** Closure = Function + Remembered lexical environment.

### Real-world uses

- Data privacy
- Counters
- Function factories
- Event handlers
- Memoization

---

# 6. 📦 Arrays and Objects

## 6.1 Array Methods

An array stores multiple values in an ordered collection.

### Most important methods

| Method | Meaning | Example use |
|---|---|---|
| `map()` | Transform each item | Double numbers |
| `filter()` | Select matching items | Get adults |
| `reduce()` | Combine values | Calculate sum |
| `forEach()` | Execute for every item | Print values |
| `find()` | First matching item | Find a user |
| `findIndex()` | First matching index | Find position |
| `some()` | At least one matches | Any failed? |
| `every()` | All match | All passed? |
| `sort()` | Sort array | Sort numbers |
| `slice()` | Extract portion | Copy a portion |
| `splice()` | Add/remove items | Modify array |

### The three most important array methods

```mermaid
flowchart TD
    A["Array"] --> B["map()"]
    A --> C["filter()"]
    A --> D["reduce()"]
    B --> E["Transform"]
    C --> F["Select"]
    D --> G["Combine"]
```

### Memory trick

**Map = Modify | Filter = Select | Reduce = Combine**

```js
const nums = [1, 2, 3, 4, 5];

const doubled = nums.map(n => n * 2);
const even = nums.filter(n => n % 2 === 0);
const sum = nums.reduce((acc, n) => acc + n, 0);

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(even);    // [2, 4]
console.log(sum);     // 15
```

## 6.2 Objects

**Definition:** An object stores related data in key-value pairs.

```js
const user = {
    name: "Suresh",
    age: 22,
    skills: ["JavaScript", "React"]
};
```

### Destructuring

```js
const { name, age } = user;
```

### Spread operator

```js
const updatedUser = {
    ...user,
    age: 23
};
```

### Rest operator

```js
function total(...numbers) {
    return numbers.reduce((sum, n) => sum + n, 0);
}
```

**Memory trick:**

- Spread `...` = Expand.
- Rest `...` = Collect.

## 6.3 Shallow Copy vs Deep Copy

| Shallow copy | Deep copy |
|---|---|
| Copies top-level properties | Copies nested structures too |
| Nested objects may remain shared | Nested data is independent |
| Spread and `Object.assign()` | `structuredClone()` for supported values |

```js
const original = { user: { name: "Suresh" } };

const shallow = { ...original };
shallow.user.name = "Rahul";

console.log(original.user.name); // Rahul
```

**Interview trick:** Spread syntax creates a shallow copy, not a deep copy.

---

# 7. ⏳ Asynchronous JavaScript

## 7.1 Synchronous vs Asynchronous

| Synchronous | Asynchronous |
|---|---|
| Executes sequentially | Can complete later |
| Current operation runs before next | Allows other work while waiting |
| Can block execution | Commonly used for I/O operations |

## 7.2 Callback

**Definition:** A callback is a function passed to another function to be executed later or at a particular point.

```js
function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}

greet("Suresh", () => {
    console.log("Welcome!");
});
```

### Callback hell

```mermaid
flowchart TD
    A["Login"] --> B["Get User"]
    B --> C["Get Profile"]
    C --> D["Get Orders"]
    D --> E["Get Payment"]
```

**Problem:** Deeply nested callbacks become difficult to maintain.

## 7.3 Promises

**Definition:** A Promise represents the eventual completion or failure of an asynchronous operation.

### Promise states

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Fulfilled: resolve()
    Pending --> Rejected: reject()
    Fulfilled --> [*]
    Rejected --> [*]
```

```js
const promise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Success");
    } else {
        reject("Failed");
    }
});

promise
    .then(result => console.log(result))
    .catch(error => console.log(error))
    .finally(() => console.log("Completed"));
```

### Promise methods

| Method | Behaviour |
|---|---|
| `Promise.all()` | Fulfills when all fulfill; rejects when one rejects |
| `Promise.allSettled()` | Waits for every promise to settle |
| `Promise.race()` | Settles with the first settled promise |
| `Promise.any()` | Fulfills with first fulfillment; rejects if all reject |

**Memory trick:**

- All = Everyone must succeed.
- AllSettled = Wait for everyone.
- Race = First settled wins.
- Any = First successful result wins.

## 7.4 Async/Await

**Definition:** Async/await is syntax that makes promise-based asynchronous code easier to read.

```js
async function getUsers() {
    try {
        const response = await fetch("/api/users");
        const users = await response.json();

        return users;
    } catch (error) {
        console.log(error);
    }
}
```

### Flow

```mermaid
flowchart TD
    A["Call async function"] --> B["Execute until await"]
    B --> C["Wait for Promise settlement"]
    C --> D{"Promise result"}
    D -->|Fulfilled| E["Continue execution"]
    D -->|Rejected| F["Throw error"]
    F --> G["catch block"]
    E --> H["Return result"]
```

**Remember:** `async` functions always return a Promise. `await` pauses that async function until the awaited Promise settles; it does not block the entire JavaScript thread.

---

# 8. 🔄 Event Loop

One of the highest-priority interview topics.

## 8.1 Event Loop Architecture

```mermaid
flowchart TD
    A["JavaScript Code"] --> B["Call Stack"]
    B --> C["Runtime APIs"]
    C --> D["Web APIs / Node APIs"]
    D --> E["Queues"]
    E --> F["Microtask Queue"]
    E --> G["Task Queue"]
    F --> H["Event Loop"]
    G --> H
    H --> I["Call Stack when empty"]
```

### Important components

| Component | Meaning |
|---|---|
| Call Stack | Executes functions |
| Runtime APIs | Handle timers, network and other operations |
| Microtask Queue | Promise callbacks and other microtasks |
| Task Queue | Timers and other scheduled tasks |
| Event Loop | Coordinates execution |

### Execution priority

```mermaid
flowchart TD
    A["Synchronous Code"] --> B["Call Stack Empty"]
    B --> C["Drain Microtask Queue"]
    C --> D["Run Next Task"]
    D --> E["Drain Microtasks Again"]
    E --> F["Repeat"]
```

**Memory trick:** Sync first → Microtasks → Next task → Microtasks again.

### Predict the output

```js
console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve().then(() => console.log("3"));

console.log("4");
```

Output:

```text
1
4
3
2
```

Why?

1. Synchronous code executes first.
2. Promise callback enters the microtask queue.
3. Timer callback enters the task queue.
4. Microtasks run before the next task.

---

# 9. 🚀 Advanced JavaScript

## 9.1 `this` Keyword

**Definition:** `this` is a context-dependent value determined by how a regular function is called.

```js
const user = {
    name: "Suresh",
    greet() {
        console.log(this.name);
    }
};

user.greet(); // Suresh
```

### `this` comparison

| Function type | `this` |
|---|---|
| Object method | Calling object |
| Regular function | Depends on invocation |
| Arrow function | Lexical surrounding `this` |
| Constructor with `new` | Newly created object |

**Remember:** For regular functions, check the call site. For arrow functions, check where they were created.

## 9.2 Call, Apply, Bind

| Method | Arguments | Behaviour |
|---|---|---|
| `call()` | Individually | Invokes immediately |
| `apply()` | Array-like | Invokes immediately |
| `bind()` | Individually | Returns a new function |

```js
function greet(city) {
    console.log(`${this.name} from ${city}`);
}

const user = { name: "Suresh" };

greet.call(user, "Bhilwara");
greet.apply(user, ["Bhilwara"]);

const newGreet = greet.bind(user, "Bhilwara");
newGreet();
```

**Memory trick:** Call = Commas | Apply = Array | Bind = New function.

## 9.3 Prototypes

**Definition:** JavaScript objects can inherit properties and methods from other objects through the prototype chain.

```mermaid
flowchart TD
    A["user object"] --> B["Person.prototype"]
    B --> C["Object.prototype"]
    C --> D["null"]
```

**Remember:** If a property isn't found on an object, JavaScript looks up its prototype chain.

## 9.4 Classes and Inheritance

```mermaid
classDiagram
    class Person {
        +name
        +greet()
    }

    class Developer {
        +language
        +code()
    }

    Person <|-- Developer
```

```js
class Person {
    constructor(name) {
        this.name = name;
    }

    greet() {
        return `Hello ${this.name}`;
    }
}

class Developer extends Person {
    constructor(name, language) {
        super(name);
        this.language = language;
    }
}

const dev = new Developer("Suresh", "JavaScript");
```

**Memory trick:** `extends` = Inherit | `super()` = Call parent constructor.

## 9.5 Debouncing vs Throttling

| Debouncing | Throttling |
|---|---|
| Waits until events stop | Limits event frequency |
| Executes after inactivity | Executes at controlled intervals |
| Search suggestions | Scroll handling |

```mermaid
flowchart TD
    A["Repeated User Events"] --> B{"Technique?"}
    B -->|Debounce| C["Wait for quiet period"]
    C --> D["Execute once"]
    B -->|Throttle| E["Check time interval"]
    E --> F["Execute at allowed intervals"]
```

**Memory trick:**

- Debounce = Wait until the user stops.
- Throttle = Control how often something runs.

## 9.6 Currying

**Definition:** Currying transforms a function with multiple arguments into a sequence of functions that each take one argument.

```js
const add = a => b => a + b;

console.log(add(5)(10)); // 15
```

## 9.7 Memoization

**Definition:** Memoization caches results so repeated calls with the same input can avoid recalculating the result.

```js
function memoize(fn) {
    const cache = new Map();

    return function (n) {
        if (cache.has(n)) return cache.get(n);

        const result = fn(n);
        cache.set(n, result);

        return result;
    };
}
```

**Memory trick:** Memoization = Remember previous answers.

## 9.8 Iterators and Generators

- Iterator = Object that produces values one at a time using `next()`.
- Generator = Function that can pause and resume using `yield`.

```js
function* numbers() {
    yield 1;
    yield 2;
    yield 3;
}

const iterator = numbers();

console.log(iterator.next());
```

## 9.9 Map, Set, WeakMap and WeakSet

| Structure | Stores | Important feature |
|---|---|---|
| Map | Key-value pairs | Keys can be any value |
| Set | Unique values | No duplicates |
| WeakMap | Key-value pairs | Object keys are weakly held |
| WeakSet | Unique objects | Object values are weakly held |

---

# 10. 🌐 DOM and Browser

## 10.1 What is DOM?

**Definition:** DOM (Document Object Model) is a programming interface that represents an HTML document as a tree of objects.

```mermaid
flowchart TD
    A["Document"] --> B["html"]
    B --> C["head"]
    B --> D["body"]
    C --> E["title"]
    D --> F["h1"]
    D --> G["button"]
```

## 10.2 Important DOM Methods

| Method | Purpose |
|---|---|
| `getElementById()` | Select by ID |
| `querySelector()` | First matching CSS selector |
| `querySelectorAll()` | All matching CSS selectors |
| `createElement()` | Create element |
| `appendChild()` | Append a node |
| `remove()` | Remove element |
| `addEventListener()` | Attach event handler |

## 10.3 Event Propagation

```mermaid
flowchart TD
    A["Window"] --> B["Document"]
    B --> C["Parent Element"]
    C --> D["Target Element"]
    D --> E["Bubbling to Parent"]
    E --> F["Document"]
    F --> G["Window"]
```

Phases:
1. Capturing: Outer element toward target.
2. Target: Event reaches the target.
3. Bubbling: Target back toward outer elements.

**Memory trick:** Capture = Down | Bubble = Up.

## 10.4 Event Delegation

**Definition:** Event delegation attaches one listener to a parent to handle events from its child elements using event propagation.

```js
document.querySelector("#list").addEventListener("click", (event) => {
    if (event.target.matches("li")) {
        console.log(event.target.textContent);
    }
});
```

**Why use it?** Fewer event listeners and support for dynamically added child elements.

## 10.5 Browser Storage

| Storage | Lifetime | Sent to server automatically? |
|---|---|---|
| localStorage | Until cleared | No |
| sessionStorage | Page session/tab | No |
| Cookies | Configurable expiry | Depending on cookie settings |

**Quick trick:** local = Persistent browser storage; session = Session-limited storage.

---

# 11. 🖥️ Node.js and Full Stack

## 11.1 What is Node.js?

**Definition:** Node.js is a JavaScript runtime that allows JavaScript to execute outside the browser.

```mermaid
flowchart TD
    A["JavaScript Code"] --> B["Node.js Runtime"]
    B --> C["V8 Engine"]
    B --> D["Node APIs"]
    D --> E["File System"]
    D --> F["HTTP"]
    D --> G["Events"]
    B --> H["Backend Application"]
```

## 11.2 Node.js Learning Path

```mermaid
flowchart TD
    A["Node.js"] --> B["Runtime Fundamentals"]
    B --> C["Modules"]
    C --> D["npm"]
    D --> E["File System"]
    E --> F["HTTP Module"]
    F --> G["Express.js"]
    G --> H["REST APIs"]
    H --> I["Authentication"]
    I --> J["MongoDB"]
    J --> K["Production Deployment"]
```

### Topics to master

- Node.js architecture
- V8 engine
- Event loop
- CommonJS and ES Modules
- npm and package.json
- File system
- HTTP module
- EventEmitter
- Streams and buffers
- Middleware
- REST APIs
- Authentication and authorization
- Environment variables
- Error handling

## 11.3 Full-Stack Request Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant API as Express Backend
    participant DB as MongoDB

    User->>UI: Submit login form
    UI->>API: POST /api/login
    API->>API: Validate credentials
    API->>DB: Find user
    DB-->>API: User data
    API->>API: Verify password
    API-->>UI: Return response/token
    UI-->>User: Show dashboard
```

**Remember:** Frontend → API → Backend Logic → Database → Response → UI.

---

# 12. 🧩 JavaScript Coding Patterns

Practise problem-solving alongside concepts.

| Pattern | Example problem |
|---|---|
| String manipulation | Reverse a string |
| Frequency counter | Character frequency |
| Two pointers | Two Sum in sorted array |
| Sliding window | Longest substring |
| Hash map | Find duplicates |
| Recursion | Factorial / Fibonacci |
| Stack | Valid parentheses |
| Sorting | Sort objects by property |
| Searching | Binary search |
| Functional programming | Group and transform arrays |

### Pattern selection flow

```mermaid
flowchart TD
    A["Read Problem"] --> B{"What is required?"}
    B -->|Pair / Two positions| C["Two Pointers"]
    B -->|Contiguous subarray| D["Sliding Window"]
    B -->|Fast lookup / frequency| E["Hash Map"]
    B -->|Nested choices| F["Backtracking"]
    B -->|Repeated subproblems| G["Dynamic Programming"]
    B -->|Next greater / bracket| H["Stack"]
    B -->|Sorted search space| I["Binary Search"]
```

---

# 13. 🎯 Interview Quick Revision

## One-line definitions

| Topic | Interview-ready definition |
|---|---|
| JavaScript | A dynamically typed, high-level programming language. |
| Hoisting | Processing declarations before execution in their scope. |
| Scope | Determines where variables can be accessed. |
| Closure | A function retaining access to its outer lexical environment. |
| Callback | A function passed to another function. |
| Promise | Represents eventual completion or failure of an asynchronous operation. |
| Event Loop | Coordinates the call stack and asynchronous task queues. |
| Prototype | An object through which another object can inherit properties. |
| DOM | Tree-based representation of an HTML document. |
| Debouncing | Delays execution until events stop for a specified period. |
| Throttling | Limits how often a function executes. |
| Memoization | Caches results to avoid repeated computation. |
| Currying | Converts a multi-argument function into nested single-argument functions. |

## Frequently confused concepts

| Concept A | Concept B | Difference |
|---|---|---|
| `==` | `===` | Coercive vs strict equality |
| `var` | `let` | Function vs block scope |
| `null` | `undefined` | Intentional absence vs uninitialized/missing value |
| `map()` | `forEach()` | Returns transformed array vs returns undefined |
| `slice()` | `splice()` | Non-mutating extraction vs mutation |
| Callback | Promise | Function passed in vs async result object |
| `call()` | `bind()` | Invoke now vs create bound function |
| Debounce | Throttle | Wait for inactivity vs control frequency |
| Shallow copy | Deep copy | Nested references may be shared vs nested values copied |
| localStorage | sessionStorage | Persistent vs session-limited |

## Output-based interview practice

```js
console.log(typeof null);
console.log(typeof []);
console.log(typeof NaN);
console.log(1 + "2" + 3);
console.log("5" - 2);
```

Predict before running:

```text
object
object
number
123
3
```

**Why?**
- `typeof null` is a historical JavaScript quirk.
- Arrays are objects.
- `NaN` has type number.
- `+` concatenates when a string is involved.
- `-` converts operands to numbers.

---

# 14. 🔗 Practice Resources

### Documentation

| Resource | Link |
|---|---|
| MDN JavaScript Guide | [Open MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) |
| JavaScript.info | [Learn JavaScript](https://javascript.info/) |
| ECMAScript Specification | [TC39](https://tc39.es/ecma262/) |
| Node.js Documentation | [Node.js](https://nodejs.org/docs/latest/api/) |
| React Documentation | [React](https://react.dev/learn) |

### Coding Practice

| Platform | Practice |
|---|---|
| LeetCode | [30 Days of JavaScript](https://leetcode.com/studyplan/30-days-of-javascript/) |
| HackerRank | [10 Days of JavaScript](https://www.hackerrank.com/domains/tutorials/10-days-of-javascript) |
| GeeksforGeeks | [JavaScript](https://www.geeksforgeeks.org/javascript/) |
| Codewars | [JavaScript Challenges](https://www.codewars.com/) |
| GreatFrontend | [Frontend Practice](https://www.greatfrontend.com/) |

---

# 15. ✅ Progress Tracker

Mark each topic when you can explain it, code it and solve a related question without help.

## Beginner
- [ ] Variables: var, let, const
- [ ] Data types
- [ ] Operators
- [ ] Type conversion and coercion
- [ ] Conditions
- [ ] Loops
- [ ] Functions
- [ ] Arrays
- [ ] Objects

## Intermediate
- [ ] Scope
- [ ] Hoisting
- [ ] TDZ
- [ ] Execution context
- [ ] Call stack
- [ ] Closures
- [ ] this keyword
- [ ] Destructuring
- [ ] Spread and rest
- [ ] Array methods

## Asynchronous JavaScript
- [ ] Synchronous vs asynchronous
- [ ] Callbacks
- [ ] Callback hell
- [ ] Promises
- [ ] Promise methods
- [ ] Async/await
- [ ] Event loop
- [ ] Microtask vs task queue

## Advanced
- [ ] Prototypes
- [ ] Prototypal inheritance
- [ ] Classes
- [ ] Call, apply and bind
- [ ] Debouncing and throttling
- [ ] Currying
- [ ] Memoization
- [ ] Iterators and generators
- [ ] Map and Set
- [ ] Memory management
- [ ] Modules

## Full Stack
- [ ] DOM manipulation
- [ ] Event propagation
- [ ] Event delegation
- [ ] Browser storage
- [ ] Fetch API
- [ ] Node.js
- [ ] Express.js
- [ ] REST APIs
- [ ] Authentication
- [ ] React
- [ ] Database integration

---

# 🏆 The Golden Learning Formula

For every JavaScript topic, follow this five-step process:

```mermaid
flowchart LR
    A["Understand"] --> B["Visualize"]
    B --> C["Code"]
    C --> D["Dry Run"]
    D --> E["Explain in Interview"]
```

1. **Understand:** Learn the concept in simple words.
2. **Visualize:** Draw the flow or execution.
3. **Code:** Write examples without copying.
4. **Dry Run:** Predict output manually.
5. **Explain:** Give a 30–60 second interview answer.

> **Final rule:** Don't just memorize JavaScript. Learn why the output happens, how the engine executes your code, and where you would use the concept in a real project.

### Suggested repository structure

```text
javascript-mastery/
│
├── README.md
│
├── 01-fundamentals/
│   ├── variables.js
│   ├── data-types.js
│   └── functions.js
│
├── 02-intermediate/
│   ├── scope.js
│   ├── hoisting.js
│   └── closures.js
│
├── 03-asynchronous/
│   ├── callbacks.js
│   ├── promises.js
│   └── event-loop.js
│
├── 04-advanced/
│   ├── prototypes.js
│   ├── this.js
│   └── debouncing.js
│
├── 05-dom/
│   ├── dom.js
│   └── events.js
│
├── 06-nodejs/
│   ├── modules.js
│   └── server.js
│
└── 07-interview-practice/
    ├── output-questions.js
    └── coding-problems.js
```

**Happy Learning! 🚀**
