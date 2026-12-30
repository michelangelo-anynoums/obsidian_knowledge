# ⚙️ TypeScript — Setup & Compilation

> [!abstract] 🎯 Goal Set up a TypeScript environment, configure the compiler, write `.ts` files and execute the generated JavaScript.

---

## 01. 📦 Requirements

Install:

- **Node.js** — JavaScript runtime.
- **npm** — Package manager (included with Node.js).
- **VS Code** — Code editor (optional).

Check installation:

```bash
node -v
npm -v
```

---

## 02. 🚀 Create a Project

Create a project folder:

```bash
mkdir my-typescript
cd my-typescript
```

Initialize npm:

```bash
npm init -y
```

Install TypeScript:

```bash
npm install -D typescript
```

Install Node.js type definitions:

```bash
npm install -D @types/node
```

---

## 03. 🛠️ Initialize TypeScript

Generate the configuration file:

```bash
npx tsc --init
```

This creates:

```bash
tsconfig.json
```

Configure the compiler:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",

    "rootDir": "./src",
    "outDir": "./dist",

    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

💡 `tsconfig.json` controls how TypeScript compiles your project.

---

## 04. 📁 Project Structure

Create the following structure:

```
my-typescript/
│
├── src/
│   └── index.ts
│
├── dist/
│
├── node_modules/
│
├── package.json
├── package-lock.json
└── tsconfig.json
```

- `src/` → Your TypeScript source code.
- `dist/` → Compiled JavaScript.
- `node_modules/` → Installed dependencies.
- `tsconfig.json` → Compiler configuration.

---

## 05. ✍️ Write TypeScript

Create:

```js
src/index.ts
```

Add some code:

```js
const username: string = "Alex";
const age: number = 25;

function greet(name: string): string {
  return `Hello, ${name}!`;
}

console.log(greet(username));
console.log(`Age: ${age}`);
```

Your first TypeScript program! 🎉

---

## 06. ⚡ Compile TypeScript

Compile the project:

```bash
npx tsc
```

TypeScript generates JavaScript inside `dist/`.

```
dist/
└── index.js
```

💡 The TypeScript compiler (`tsc`) converts `.ts` files into `.js` files.

---

## 07. ▶️ Run JavaScript

Execute the compiled file with Node.js:

```bash
node dist/index.js
```

Output:

```
Hello, Alex!
Age: 25
```

**Important:** Node.js executes the generated JavaScript, not the TypeScript source in this workflow.

---

## 08. 🔄 Automatic Compilation

Instead of compiling manually every time:

```bash
npx tsc --watch
```

Now TypeScript recompiles automatically whenever you save a file.

Stop watching:

```
Ctrl + C
```

---

## 09. 🏃 Development Mode

Install `tsx`:

```
npm install -D tsx
```

Run TypeScript directly:

```
npx tsx src/index.ts
```

💡 `tsx` is convenient for development because it runs TypeScript without requiring a separate compilation step.

Note: `tsx` does not replace TypeScript's type-checking compiler.

Check types separately:

```
npx tsc --noEmit
```

---

## 10. 📜 Add npm Scripts

Inside `package.json`, add:

```json
{
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "tsx src/index.ts",
    "watch": "tsc --watch",
    "check": "tsc --noEmit"
  }
}
```

Now you can use:

|Command|Description|
|---|---|
|`npm run dev`|Run TypeScript|
|`npm run build`|Compile TypeScript|
|`npm start`|Run compiled JavaScript|
|`npm run watch`|Automatic compilation|
|`npm run check`|Check types without generating files|

---

## 11. 🧪 Compilation Workflow

The typical development workflow:

```
       index.ts
          │
          ▼
    TypeScript (tsc)
          │
          ▼
       index.js
          │
          ▼
      Node.js
          │
          ▼
        Output
```

Remember:

- `.ts` → TypeScript source.
- `.js` → JavaScript output.
- `tsc` → TypeScript compiler.
- `tsconfig.json` → Compiler settings.
- `npm` → Package manager.
- `tsx` → Direct TypeScript execution.

---

## 12. 🧰 Useful Commands

|Command|Purpose|
|---|---|
|`npx tsc --init`|Create configuration|
|`npx tsc`|Compile project|
|`npx tsc --watch`|Watch and compile|
|`npx tsc --noEmit`|Type-check only|
|`npx tsc --version`|Check TypeScript version|
|`npm install`|Install dependencies|
|`npm run build`|Run build script|

---
