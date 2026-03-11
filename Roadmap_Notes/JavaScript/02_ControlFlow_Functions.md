# JavaScript Roadmap: Part 2 — Control Flow & Functions

---

## 1. Conditionals

```javascript
// Standard if/else
if (score >= 90) {
    grade = "A";
} else if (score >= 80) {
    grade = "B";
} else {
    grade = "C";
}

// Ternary (for simple conditions — keep it readable!)
const status = age >= 18 ? "adult" : "minor";

// Switch (strict comparison ===)
switch (day) {
    case "Monday":
    case "Tuesday":
        console.log("Weekday");
        break;  // Without break, execution FALLS THROUGH to next case!
    case "Saturday":
        console.log("Weekend");
        break;
    default:
        console.log("Unknown");
}
```

---

## 2. Loops

```javascript
// for — when you know the count
for (let i = 0; i < 5; i++) {
    console.log(i); // 0, 1, 2, 3, 4
}

// for...of — iterate over VALUES (arrays, strings, maps, sets)
for (const item of [10, 20, 30]) {
    console.log(item); // 10, 20, 30
}

// for...in — iterate over KEYS (object properties)
// WARNING: for...in on arrays gives STRING indices, not numbers!
const obj = { a: 1, b: 2, c: 3 };
for (const key in obj) {
    console.log(key, obj[key]); // "a" 1, "b" 2, "c" 3
}

// while / do-while
let n = 0;
while (n < 3) { n++; }          // Checks BEFORE each iteration
do { n++; } while (n < 3);      // Checks AFTER (always runs at least once)

// Loop control
for (let i = 0; i < 10; i++) {
    if (i === 3) continue;  // Skip this iteration
    if (i === 7) break;     // Exit the loop entirely
    console.log(i);         // 0, 1, 2, 4, 5, 6
}
```

### Common Mistake: Closure in Loops
```javascript
// BUG: All callbacks print 5 (var is function-scoped, shared across iterations)
for (var i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), 100); // 5, 5, 5, 5, 5
}

// FIX: Use let (block-scoped — creates a new i for each iteration)
for (let i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), 100); // 0, 1, 2, 3, 4 ✓
}
```

---

## 3. Functions — The Deep Dive

### Function Declaration (Hoisted)
```javascript
greet("Surya"); // Works! Declarations are hoisted to the top of their scope.

function greet(name) {
    return `Hello, ${name}!`;
}
```

### Function Expression (NOT Hoisted)
```javascript
// greet("Surya"); // ERROR! Cannot access before initialization.
const greet = function(name) {
    return `Hello, ${name}!`;
};
```

### Arrow Functions
```javascript
const add = (a, b) => a + b;           // Implicit return (no braces)
const square = x => x * x;              // Single param: no parentheses needed
const log = () => console.log("Hi");    // No params: empty parens required
const multiLine = (a, b) => {           // Multi-line: braces + explicit return
    const sum = a + b;
    return sum * 2;
};

// CRITICAL DIFFERENCE: Arrow functions do NOT have their own `this`!
const obj = {
    name: "Surya",
    regularMethod() {
        console.log(this.name);          // "Surya" — `this` = obj
        setTimeout(function() {
            console.log(this.name);      // undefined! — `this` = window (or undefined in strict)
        }, 100);
        setTimeout(() => {
            console.log(this.name);      // "Surya" — arrow inherits `this` from outer scope ✓
        }, 100);
    }
};
```

### Default Parameters, Rest, Spread
```javascript
function createUser(name, role = "viewer", ...permissions) {
    return { name, role, permissions };
}

createUser("Surya", "admin", "read", "write", "delete");
// { name: "Surya", role: "admin", permissions: ["read", "write", "delete"] }

createUser("Guest");
// { name: "Guest", role: "viewer", permissions: [] }
```

### Higher-Order Functions
```javascript
// A function that TAKES a function as an argument:
function repeat(fn, times) {
    for (let i = 0; i < times; i++) fn(i);
}
repeat(i => console.log(`Iteration ${i}`), 3);

// A function that RETURNS a function:
function multiplier(factor) {
    return (number) => number * factor;
}
const double = multiplier(2);
const triple = multiplier(3);
console.log(double(5));  // 10
console.log(triple(5));  // 15
```

---

## 4. `this` — JavaScript's Most Confusing Concept

```
HOW `this` IS DETERMINED:
═════════════════════════
  1. Global scope:         this = window (browser) / global (Node)
  2. Object method:        this = the object that CALLED the method
  3. Constructor (new):    this = the newly created object
  4. Arrow function:       this = inherited from enclosing scope (lexical)
  5. .call() / .apply():   this = whatever you pass as first argument
  6. .bind():              this = permanently bound to first argument
  
  RULE: `this` is determined by HOW a function is CALLED, not WHERE it's defined.
  (Except arrow functions — they lock `this` at DEFINITION time.)
```

```javascript
const user = {
    name: "Surya",
    greet() { return this.name; }
};

user.greet();              // "Surya" — called as object method
const fn = user.greet;    
fn();                      // undefined — called as standalone function!

// Fix with bind:
const bound = user.greet.bind(user);
bound();                   // "Surya" — permanently bound
```

---

## 5. Error Handling

```javascript
try {
    const data = JSON.parse(invalidJson);
} catch (error) {
    console.error("Parse failed:", error.message);
    // error.name:    "SyntaxError"
    // error.message: "Unexpected token..."
    // error.stack:   Full stack trace
} finally {
    // Runs ALWAYS — whether error occurred or not
    cleanup();
}

// Custom errors:
class ValidationError extends Error {
    constructor(field, message) {
        super(message);
        this.name = "ValidationError";
        this.field = field;
    }
}

throw new ValidationError("email", "Invalid email format");
```
