# 🦕 TypeScript — Learning Roadmap

> [!abstract] 🎯 Goal Learn TypeScript step by step: from basic types to advanced concepts and real-world development.

---

## 01. 🌱 Introduction [[01. Introduction]]

TypeScript = JavaScript + Static Types.

It helps detect errors before running your code.

```ts
// JavaScript
let username = "Alex";

// TypeScript
let username: string = "Alex";
let age: number = 25;
let isAdmin: boolean = false;
```

💡 TypeScript compiles into JavaScript.

---

## 02. 🧱 Basic Types [[02. Basic Types]]

Learn the fundamental types.

```ts
let name: string = "John";
let age: number = 30;
let active: boolean = true;

let numbers: number[] = [1, 2, 3];
let names: string[] = ["John", "Alex"];

let anything: any = "Hello";
let unknownValue: unknown = 42;

let empty: null = null;
let notDefined: undefined = undefined;
```

💡 Prefer specific types over `any`.

---

## 03. 🔀 Type Inference [[03. Type Inference]]

TypeScript can automatically detect types.

```ts
let username = "Alex"; // string
let age = 25;          // number
let active = true;     // boolean
```

You don't always need to write types manually.

---

## 04. 🧩 Functions

Define parameter and return types.

```ts
function add(a: number, b: number): number {
  return a + b;
}

function greet(name: string): string {
  return `Hello ${name}`;
}

function log(message: string): void {
  console.log(message);
}
```

Optional parameters:

```ts
function welcome(name: string, age?: number) {
  return `Hello ${name}`;
}
```

Default parameters:

```ts
function multiply(a: number, b: number = 2) {
  return a * b;
}
```

---

## 05. 📦 Objects & Type Aliases

Define the structure of objects.

```ts
type User = {
  id: number;
  name: string;
  email: string;
  active?: boolean;
};

const user: User = {
  id: 1,
  name: "Alex",
  email: "alex@mail.com"
};
```

💡 `?` means optional property.

---

## 06. 🏗️ Interfaces

Describe object structures.

```ts
interface Product {
  id: number;
  name: string;
  price: number;
}

const product: Product = {
  id: 1,
  name: "Laptop",
  price: 1200
};
```

Extending interfaces:

```ts
interface User {
  name: string;
}

interface Admin extends User {
  permissions: string[];
}
```

💡 Interfaces are especially useful for object contracts.

---

## 07. 🔗 Union & Literal Types

Allow multiple possible types.

```ts
let id: string | number;

id = 10;
id = "ABC";
```

Literal types restrict possible values.

```ts
type Status = "loading" | "success" | "error";

let state: Status = "loading";
```

💡 Useful for application states and predictable values.

---

## 08. 🧠 Type Narrowing

Check a type before using it.

```ts
function printId(id: string | number) {
  if (typeof id === "string") {
    console.log(id.toUpperCase());
  } else {
    console.log(id.toFixed(2));
  }
}
```

💡 TypeScript understands the type inside each condition.

---

## 09. 📚 Arrays & Tuples

Arrays:

```ts
let scores: number[] = [10, 20, 30];

let users: string[] = ["Alex", "John"];
```

Tuples:

```ts
let person: [string, number];

person = ["Alex", 25];
```

💡 Tuples define a fixed structure and position of values.

---

## 10. 🛠️ Enums

Create named constant values.

```ts
enum Role {
  Admin,
  User,
  Guest
}

let myRole: Role = Role.Admin;
```

💡 For simple fixed values, union types are often a lighter alternative.

---

## 11. 🧬 Generics

Create reusable and type-safe code.

```ts
function identity<T>(value: T): T {
  return value;
}

identity<string>("Hello");
identity<number>(100);
```

Generic arrays:

```ts
function getFirst<T>(items: T[]): T {
  return items[0];
}

getFirst<number>([10, 20, 30]);
getFirst<string>(["A", "B"]);
```

💡 represents a type provided when using the function.

---

## 12. 🎭 Utility Types

Built-in tools for transforming types.

```ts
interface User {
  id: number;
  name: string;
  email: string;
}
```

```ts
Partial<User>    // All properties optional
Required<User>   // All properties required
Readonly<User>   // Properties cannot be reassigned
Pick<User, "name" | "email"> 
Omit<User, "id">
```

💡 Utility types reduce unnecessary repetition.

---

## 13. ⚡ Type Assertions

Tell TypeScript what type you expect.

```ts
const input = document.querySelector("input");

const username = input as HTMLInputElement;

username.value = "Alex";
```

⚠️ Assertions don't perform runtime type checks.

---

## 14. 🔄 Async & Promises

Work with asynchronous operations.

```ts
async function getUser(): Promise<string> {
  return "Alex";
}
```

Using `await`:

```ts
async function loadUser() {
  const user = await getUser();

  console.log(user);
}
```

💡 describes the value returned by an asynchronous operation.

---

## 15. 🧱 Classes & OOP

Create objects with shared structure and behaviour.

```ts
class User {
  constructor(
    public name: string,
    private age: number
  ) {}

  greet(): string {
    return `Hello, ${this.name}`;
  }
}

const user = new User("Alex", 25);

console.log(user.greet());
```

Important concepts:

- `public` — accessible everywhere.
- `private` — accessible inside the class.
- `protected` — accessible inside the class and subclasses.
- `extends` — inheritance.
- `implements` — follows an interface contract.

---

## 16. ⚙️ TypeScript Configuration

Learn the basics of `tsconfig.json`.

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "strict": true,
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

Important options:

- `strict` — enables stricter type checking.
- `target` — JavaScript version.
- `module` — module system.
- `outDir` — compiled output folder.
- `rootDir` — source folder.

---
