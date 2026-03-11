# JavaScript Roadmap: Part 3 — Data Structures

---

## 1. Arrays — Complete Reference

```javascript
const arr = [1, 2, 3, 4, 5];

// MUTATING methods (change the original array):
arr.push(6);          // Add to end → [1,2,3,4,5,6]
arr.pop();            // Remove from end → returns 6
arr.unshift(0);       // Add to start → [0,1,2,3,4,5]
arr.shift();          // Remove from start → returns 0
arr.splice(2, 1);     // Remove 1 element at index 2 → [1,2,4,5]
arr.splice(2, 0, 3);  // Insert 3 at index 2 → [1,2,3,4,5]
arr.sort((a, b) => a - b); // Sort numerically (DEFAULT sort is string-based!)
arr.reverse();        // Reverse in place

// NON-MUTATING methods (return a new array):
arr.slice(1, 3);      // [2, 3] — extract from index 1 to 3 (exclusive)
arr.concat([6, 7]);   // [1,2,3,4,5,6,7]
arr.flat();           // Flatten nested arrays: [[1,2],[3]] → [1,2,3]
arr.includes(3);      // true
arr.indexOf(3);       // 2 (first occurrence, -1 if not found)
arr.findIndex(x => x > 3); // 3 (index of first match)
arr.find(x => x > 3);      // 4 (value of first match)
```

### The Big 4: map, filter, reduce, forEach
```javascript
const nums = [1, 2, 3, 4, 5];

// MAP: Transform every element → new array
const doubled = nums.map(n => n * 2);         // [2, 4, 6, 8, 10]

// FILTER: Keep elements that pass a test → new array
const evens = nums.filter(n => n % 2 === 0);  // [2, 4]

// REDUCE: Accumulate all elements into a single value
const sum = nums.reduce((acc, n) => acc + n, 0); // 15
// Step by step: acc=0+1=1, acc=1+2=3, acc=3+3=6, acc=6+4=10, acc=10+5=15

// FOREACH: Execute side effect for each element (returns nothing)
nums.forEach(n => console.log(n)); // Prints: 1, 2, 3, 4, 5

// Chaining:
const result = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    .filter(n => n % 2 === 0)    // [2, 4, 6, 8, 10]
    .map(n => n * n)             // [4, 16, 36, 64, 100]
    .reduce((sum, n) => sum + n, 0); // 220
```

### Common Gotcha: Sort Without Compare Function
```javascript
[10, 9, 2, 1, 100].sort();
// Returns: [1, 10, 100, 2, 9] — WRONG! Default sort is LEXICOGRAPHIC (string-based)

[10, 9, 2, 1, 100].sort((a, b) => a - b);
// Returns: [1, 2, 9, 10, 100] — Correct numeric sort ✓
```

---

## 2. Objects

```javascript
const user = {
    name: "Surya",
    age: 25,
    greet() { return `Hi, I'm ${this.name}`; }
};

// Access
user.name;           // "Surya" (dot notation)
user["name"];        // "Surya" (bracket notation — use for dynamic keys)

// Modify
user.role = "admin"; // Add new property
delete user.age;     // Remove property

// Check existence
"name" in user;                  // true
user.hasOwnProperty("name");    // true (doesn't check prototype chain)

// Iteration
Object.keys(user);     // ["name", "role", "greet"]
Object.values(user);   // ["Surya", "admin", ƒ]
Object.entries(user);  // [["name","Surya"], ["role","admin"], ["greet",ƒ]]

// Computed property names
const key = "color";
const obj = { [key]: "red" }; // { color: "red" }

// Object.freeze (truly immutable — but SHALLOW)
const frozen = Object.freeze({ a: 1, b: { c: 2 } });
// frozen.a = 99;    // Silently fails (or throws in strict mode)
frozen.b.c = 99;     // WORKS! Freeze is shallow. Nested objects are NOT frozen.
```

---

## 3. Map & Set

### Map (Better than Objects for Key-Value Pairs)
```javascript
const map = new Map();
map.set("name", "Surya");
map.set(42, "forty-two");          // ANY type as key! (object keys are always strings)
map.set({ id: 1 }, "object key"); // Even objects as keys!

map.get("name");    // "Surya"
map.has(42);        // true
map.size;           // 3
map.delete(42);

// Iteration (preserves insertion order — objects don't guarantee this!)
for (const [key, value] of map) {
    console.log(key, value);
}

// When to use Map vs Object:
// Map: Frequent additions/deletions, non-string keys, need .size, ordered iteration
// Object: Static shape, JSON serialization, destructuring, prototype methods
```

### Set (Unique Values Only)
```javascript
const set = new Set([1, 2, 3, 3, 3]); // {1, 2, 3} — duplicates removed!
set.add(4);
set.has(3);     // true
set.delete(3);
set.size;       // 3

// Remove duplicates from array:
const unique = [...new Set([1, 1, 2, 3, 3, 4])]; // [1, 2, 3, 4]
```

---

## 4. WeakMap & WeakSet (Garbage-Collection Friendly)

```javascript
// WeakMap: Keys MUST be objects. Keys are weakly held (can be garbage collected).
const cache = new WeakMap();
let element = document.getElementById("btn");
cache.set(element, { clicks: 0 });

element = null; // The DOM element is garbage collected.
// The WeakMap entry is AUTOMATICALLY removed! No memory leak.

// Use case: Caching metadata for DOM elements without preventing GC.
```

---

## 5. JSON

```javascript
const obj = { name: "Surya", age: 25, skills: ["JS", "TS"] };

// Serialize (object → string)
const str = JSON.stringify(obj);
// '{"name":"Surya","age":25,"skills":["JS","TS"]}'

// Pretty print (with indentation)
JSON.stringify(obj, null, 2);

// Parse (string → object)
const parsed = JSON.parse(str);

// GOTCHAS:
// Functions, undefined, and Symbols are SILENTLY DROPPED by JSON.stringify.
JSON.stringify({ fn: () => {}, val: undefined }); // '{}'
// Dates become strings: JSON.parse can't reconstruct Date objects automatically.
// Circular references throw an error.
```
