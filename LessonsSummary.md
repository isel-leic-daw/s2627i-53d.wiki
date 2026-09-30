
# Lesson 01 - DAW intro and distinguish from IPW and LS

_09-09-2026 (G.2.10)_

**Summary**

- Introduction to course structure, grading, and tools (Moodle, Discord, GitHub)
- Discussion on the role of AI in software development and the importance of genuine understanding
- Overview of the course syllabus: frontend, backend, and complementary topics
- Introduction to web application architecture: client-server model, HTTP, server-side vs. client-side rendering
- Practical demonstration using the `serve` npm module, HTTP requests, redirects, and browser developer tools
- Introduction to the DOM, client-side scripting with JavaScript, and the motivation for frameworks like React

**Topics Covered**

- Course logistics: grading breakdown, tools, repositories
- AI in software development: risks of passive use, value of understanding
- Web application architecture: client, server, HTTP
- Server-side rendering (SSR) vs. client-side rendering (CSR)
- The browser ecosystem: HTML, CSS, JavaScript
- TypeScript as a superset of JavaScript; transpilation
- The `serve` module and static file serving
- HTTP conventions: status codes (`200`, `301`), headers (`Content-Type`, `Location`), redirects
- The DOM and `document` global object
- Client-side scripting and dynamic page manipulation
- Introduction to React and the motivation for frontend frameworks
- `pnpm` vs. `npm`: disk space optimization via symlinks

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260909_101538UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/24a6e3e)

---

# Lesson 02 - Browser as JS host; Vite; TypeScript

_11-09-2026 (F.-1.11 LH3)_

**Summary**

- Reviewed the JavaScript module system, contrasting the legacy script-loading approach with the modern ECMAScript module system (`type="module"`).
- Demonstrated the DOM (Document Object Model) and how `document.getElementById` behaves depending on when a script executes relative to page parsing.
- Explained scope isolation in ES modules versus the single global scope of classic scripts.
- Introduced `export` and `import` syntax for sharing functionality between modules.
- Introduced Vite as a development tool: static serving, hot module replacement (HMR), TypeScript transpilation, and Node module resolution for the browser.
- Gave a first look at TypeScript: static typing, type annotations, primitive types, tuples, function types, and union types.
- Advised students on how to use the lecture guides effectively: read the theory first, use exercises to confirm understanding.

**Topics Covered**

- Legacy script loading vs. ES module system in the browser
- The Document Object Model (DOM) and `document.getElementById`
- Synchronous vs. asynchronous script loading
- ES module scope isolation and the global scope problem
- `export` and `import` syntax
- Module dependency graphs and execution order
- The `serve` module for static file serving
- Vite: purpose, features, and comparison with `serve`
- Hot Module Replacement (HMR) via WebSocket
- Source maps and minification concepts
- Using Node ecosystem modules in the browser via Vite
- Introduction to TypeScript: motivation, type annotations, primitives, tuples, function types, union types

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260911_082541UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/ee45151)

---

# Lesson 03 (_16-09-2026_) - The TypeScript type system

**Summary**

* Why types exist at all: a type **restricts** the values an identifier may hold and the operations allowed on it. Restrictions matter only because programmers make mistakes.
* JavaScript's weak typing means those mistakes surface **only at runtime**; a compiler turns them into errors before execution.
* **TypeScript = JavaScript + types**. Every valid JavaScript program is a valid TypeScript program, and the two can be mixed in the same file.
* There is no TypeScript runtime: the code is **transpiled** to JavaScript (`tsc`) and all type information is erased. What survives is the guarantee that the compiler checked it.
  * *Transpiler* rather than *compiler* because source and target languages sit at a similar level of abstraction.
* Demonstration of JavaScript's **implicit conversions** as the motivation: `+` on mixed operands, `true + true`, `[] + []`, `{} + {}` producing `[object Object]`, and `undefined` arithmetic producing `NaN`.
* Primitive types: `string`, `number`, `boolean`. Composite types: typed arrays (`string[]`, `string[][]`).
* **Tuples** - fixed-length arrays with a declared type per position.
* Functions: types on parameters and on the return value. A declared return type must be satisfied on **every** path through the function.
  * Arrow functions keep the JavaScript syntax; no new notation.
* **Union types** (`number | MyError`) - a value may be of one of several types.
  * Main use case: **reporting errors without exceptions**, returning either the result or an error object. Achieving the same in a nominally typed language such as Kotlin would require an artificial inheritance hierarchy.
* Declaring new types with `type <name> = ...`, including anonymous object types.
* **Structural typing** (*duck typing*): compatibility is decided by **shape**, not by name. A value is assignable if it has all the required properties with compatible types; extra properties are allowed in the source but not missing ones.
  * Applies to assignment and to parameter passing alike.
  * Contrast with Kotlin's **nominal** compatibility, where inheritance is the only way to relate types.
* **Type narrowing** and smart casts: after a `typeof` test the compiler knows the concrete type inside each branch.
* **Generics** - a parameterized type that is only complete once concrete types are supplied, e.g. `type Predicate<T> = (input: T) => boolean` used as `Predicate<string>`.
* **Literal types** - a type whose values are a fixed set of literals (`type PrimaryColor = "red" | "green" | "blue"`), a lightweight replacement for enumerations.
* **Discriminated union types** - a common property identifies which variant an object is, letting the compiler narrow the rest. Natural fit for modelling the outcome of a `fetch` (success vs each error condition) instead of throwing exceptions.
* Intersection types left for self-study.
* `any` as the escape hatch back to untyped JavaScript: use it only where the flexibility is actually wanted.

---
**Resources**

- [Recording (part 1)](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260916_103150UTC-Meeting%20Recording.mp4)
- [Recording (part 2)](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260916_104510UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/7d50c2f)
- [Wiki](https://github.com/isel-leic-daw/s2627i-53d/wiki)

---
