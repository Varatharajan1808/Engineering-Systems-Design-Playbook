# JavaScript Roadmap: Part 1 — Introduction & Fundamentals

**Goal:** Understand how JavaScript actually works under the hood, not just the syntax.

---

## 1. What Is JavaScript?

JavaScript is a **dynamic, weakly-typed, prototype-based, single-threaded** language with a **non-blocking event loop**. It runs in browsers (V8/SpiderMonkey/JavaScriptCore) and on servers (Node.js).

```
HOW JS EXECUTES:
════════════════
  Source Code (.js)
       ↓
  Parser (creates AST — Abstract Syntax Tree)
       ↓
  Interpreter (Ignition in V8) → Bytecode (runs immediately)
       ↓
  If a function is called MANY times ("hot"):
       ↓
  JIT Compiler (TurboFan in V8) → Optimized Machine Code (runs 10-100× faster)
       ↓
  If assumptions break (e.g., type changes):
       ↓
  DEOPTIMIZATION → Falls back to interpreter (performance cliff!)
```

---

## 2. Variables: var, let, const

### var (Legacy — Avoid in Modern Code)
```javascript
var x = 10;
var x = 20;     // No error! Re-declaration allowed. This causes bugs.
console.log(x); // 20

// var is FUNCTION-scoped, not block-scoped:
if (true) {
    var leaked = "I'm visible outside!";
}
console.log(leaked); // "I'm visible outside!" — var LEAKS out of blocks!
```

### let (Modern — Use for Reassignable Variables)
```javascript
let y = 10;
y = 20;          // OK — reassignment allowed
// let y = 30;   // ERROR! Re-declaration in same scope is NOT allowed

if (true) {
    let blocked = "I stay inside";
}
// console.log(blocked); // ERROR! let is BLOCK-scoped
```

### const (Modern — Use for Everything Else)
```javascript
const z = 10;
// z = 20;        // ERROR! Cannot reassign const

// BUT: const objects/arrays CAN be MUTATED (the reference is constant, not the value):
const user = { name: "Surya" };
user.name = "Raj";     // ALLOWED! We didn't reassign `user`, just changed its content.
user.age = 25;         // ALLOWED! Adding new properties is fine.
// user = {};          // ERROR! Can't point `user` to a different object.

const arr = [1, 2, 3];
arr.push(4);            // ALLOWED! arr still points to the same array.
// arr = [5, 6];        // ERROR! Can't reassign.
```

### The Rule
```
ALWAYS use const.
Use let ONLY when you need to reassign.
NEVER use var.
```

---

## 3. Data Types

### Primitives (Immutable, Stored by Value)
```javascript
// 7 primitive types:
typeof 42;           // "number"  (64-bit float — ALL numbers are floats!)
typeof "hello";      // "string"
typeof true;         // "boolean"
typeof undefined;    // "undefined" (variable declared but not assigned)
typeof null;         // "object"    ← FAMOUS BUG from 1995, never fixed!
typeof Symbol();     // "symbol"    (unique identifiers)
typeof 9007199254740991n; // "bigint" (arbitrary precision integers)

// NUMBER GOTCHAS:
0.1 + 0.2;           // 0.30000000000000004 (IEEE 754 float precision!)
Number.MAX_SAFE_INTEGER; // 9007199254740991 (2^53 - 1)
9007199254740992 === 9007199254740993; // true! (UNSAFE — beyond precision)

// Fix: Use Math.round, toFixed, or BigInt for large integers.
(0.1 * 10 + 0.2 * 10) / 10; // 0.3 ✓ (integer math, then divide)
```

### Reference Types (Mutable, Stored by Reference)
```javascript
const a = { x: 1 };
const b = a;        // b and a point to THE SAME object in memory
b.x = 999;
console.log(a.x);   // 999 — a was also modified!

// To create a TRUE COPY:
const c = { ...a };             // Shallow copy (spread operator)
const d = structuredClone(a);   // Deep copy (nested objects too)
```

---

## 4. Type Coercion — JavaScript's Most Dangerous Feature

```javascript
// Implicit coercion (JS "helpfully" converts types):
"5" + 3;      // "53"   (number → string, because + is also concatenation!)
"5" - 3;      // 2      (string → number, because - is ONLY math)
"5" * "3";    // 15     (both → number)
true + true;  // 2      (true → 1)
[] + [];       // ""     (both → "")
[] + {};       // "[object Object]"
{} + [];       // 0      (depends on context!)

// EQUALITY CHAOS:
"0" == false;  // true  (coercion!)
"0" === false; // false (strict — no coercion)
null == undefined; // true  (special case)
null === undefined; // false

// THE RULE: ALWAYS use === and !== (strict equality). NEVER use == or !=.
```

---

## 5. Strings

```javascript
// Template literals (backticks) — the modern way:
const name = "Surya";
const greeting = `Hello, ${name}! 2 + 2 = ${2 + 2}`; // "Hello, Surya! 2 + 2 = 4"

// Essential string methods:
"Hello World".length;            // 11
"Hello World".toUpperCase();     // "HELLO WORLD"
"Hello World".includes("World"); // true
"Hello World".indexOf("World");  // 6
"Hello World".slice(0, 5);       // "Hello" (start, end-exclusive)
"Hello World".split(" ");        // ["Hello", "World"]
"  spaces  ".trim();             // "spaces"
"Hello".padStart(10, "-");       // "-----Hello"
"abc".repeat(3);                 // "abcabcabc"
"Hello World".replace("World", "JS"); // "Hello JS"
"Hello World".replaceAll("l", "L");   // "HeLLo WorLd"

// Strings are IMMUTABLE:
let s = "hello";
s[0] = "H";       // Silently fails! s is still "hello"
s = "H" + s.slice(1); // "Hello" — creates a NEW string
```

---

## 6. Operators

```javascript
// Nullish coalescing (??) — use default ONLY if null/undefined:
const val = null ?? "default";      // "default"
const val2 = 0 ?? "default";       // 0 (zero is NOT nullish!)
const val3 = "" ?? "default";      // "" (empty string is NOT nullish!)
// Compare with || which treats 0, "", false as falsy:
const val4 = 0 || "default";       // "default" — WRONG if 0 is a valid value!

// Optional chaining (?.) — safe property access:
const user = { address: { city: "Chennai" } };
user?.address?.city;    // "Chennai"
user?.phone?.number;    // undefined (no error, even though phone doesn't exist)

// Spread operator (...):
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5]
const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3 }; // { a: 1, b: 2, c: 3 }

// Destructuring:
const [first, second, ...rest] = [1, 2, 3, 4, 5]; // first=1, second=2, rest=[3,4,5]
const { name: userName, age = 25 } = { name: "Surya" }; // userName="Surya", age=25 (default)
```
