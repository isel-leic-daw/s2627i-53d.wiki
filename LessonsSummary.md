
# Lessons Summary <!-- omit in toc -->

## Table of Contents <!-- omit in toc -->

- [Lesson 01 - DAW intro and distinguish from IPW and LS](#lesson-01---daw-intro-and-distinguish-from-ipw-and-ls)
- [Lesson 02 - Browser as JS host; Vite; TypeScript](#lesson-02---browser-as-js-host-vite-typescript)
- [Lesson 03 - The TypeScript type system](#lesson-03---the-typescript-type-system)
- [Lesson 04 - Introduction to the React library](#lesson-04---introduction-to-the-react-library)
- [Lesson 05 - React components, props and state](#lesson-05---react-components-props-and-state)
- [Lesson 06 - Practical class: React effects](#lesson-06---practical-class-react-effects)
- [Lesson 07 - React effects, refs and context](#lesson-07---react-effects-refs-and-context)
- [Lesson 08 - React context](#lesson-08---react-context)
- [Lesson 09 - Discussions of the first exercise set](#lesson-09---discussions-of-the-first-exercise-set)
- [Lesson 10 - No class](#lesson-10---no-class)
- [Lesson 11 - Discussions of the first exercise set](#lesson-11---discussions-of-the-first-exercise-set)
- [Lesson 12 - Discussions of the first exercise set](#lesson-12---discussions-of-the-first-exercise-set)
- [Lesson 13 - Discussions of the first exercise set](#lesson-13---discussions-of-the-first-exercise-set)
- [Lesson 14 - Gradle, Spring Boot and Servlets](#lesson-14---gradle-spring-boot-and-servlets)
- [Lesson 15 - Servlets, filters and the Spring MVC pipeline](#lesson-15---servlets-filters-and-the-spring-mvc-pipeline)
- [Lesson 16 - Practical class: Spring MVC request data, validation and JSON](#lesson-16---practical-class-spring-mvc-request-data-validation-and-json)
- [Lesson 17 - Spring MVC interceptors and argument resolvers](#lesson-17---spring-mvc-interceptors-and-argument-resolvers)
- [Lesson 18 - Server-Sent Events (SSE)](#lesson-18---server-sent-events-sse)
- [Lesson 19 - Course project: a ChatGPT-like web application](#lesson-19---course-project-a-chatgpt-like-web-application)
- [Lesson 20 - Web API design: resources, URIs and HTTP methods](#lesson-20---web-api-design-resources-uris-and-http-methods)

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

# Lesson 03 - The TypeScript type system

_16-09-2026 (G.2.10)_

**Summary**

- Introduction to TypeScript as a typed superset of JavaScript
- Why type systems exist: restricting values, operations, and catching programmer errors at compile time
- TypeScript compilation/transpilation: TypeScript to JavaScript, with type information erased after verification
- Primitive types, array types, tuple types, function types in TypeScript
- Union types and their practical use for error reporting without exceptions
- Structural typing (duck typing) in TypeScript vs. nominal typing in Kotlin
- Type aliases, object types, and inline type definitions
- Generics in TypeScript
- Type narrowing and smart casts
- Literal types as a substitute for enumerations
- Discriminated union types for modelling HTTP responses and error handling
- Brief mention of intersection types (left for self-study)
- Practical demo: using `tsc` and VS Code with TypeScript files
- Next lecture: introduction to React

**Topics Covered**

- Why JavaScript lacks a type system and the problems this causes
- TypeScript as a typed superset of JavaScript
- Transpilation vs. compilation
- Primitive types: `string`, `number`, `boolean`
- Array types and tuple types
- Function types with typed parameters and return types
- Union types (`number | string`, `number | MyError`)
- Type aliases with the `type` keyword
- Structural typing / duck typing
- Generics (`Predicate<T>`)
- Type narrowing with `typeof` and smart casts
- Literal types and `PrimaryColor` example
- Discriminated union types (`FetchResult` example)
- Tooling: `tsc`, `npm install tsc`, VS Code TypeScript integration
- Exercises assigned for self-study; next lecture covers React

---
**Resources**

- [Recording (part 1)](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260916_103150UTC-Meeting%20Recording.mp4)
- [Recording (part 2)](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260916_104510UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/7d50c2f)

---

# Lesson 04 - Introduction to the React library

_18-09-2026 (F.-1.11 LH3)_

**Summary**

- Reviewed HTTP servers built in previous lessons (Serv and Vite) and their differences
- Introduced Single-Page Application (SPA) architecture and motivation
- Introduced React and ReactDOM as the client-side framework for the course
- Demonstrated project setup: installing React, ReactDOM, and TypeScript type definitions
- Explained the role of `createRoot` and `render` in connecting React to the DOM
- Demonstrated `React.createElement` for building a React element tree
- Introduced JSX/TSX as a syntactic extension to TypeScript that compiles to `createElement` calls
- Explained the Virtual DOM concept and why React only updates changed nodes
- Discussed JSX transform modes: classic vs. automatic
- Assigned hands-on exercise: replicate the demonstrated setup and explore the Virtual DOM

**Topics Covered**

- Recap: Serv vs. Vite as HTTP servers
- SPA architecture: motivation, structure, client/server separation
- React ecosystem: React core, ReactDOM, and why they are separate packages
- Project setup with `pnpm`: `dependencies` vs. `devDependencies`
- TypeScript type packages (`@types/react`, `@types/react-dom`)
- `tsconfig.json` configuration for JSX support
- `createRoot` and `render` API (ReactDOM Client)
- `React.createElement`: element type, props, children
- JSX/TSX syntax and compilation by Vite + TypeScript compiler
- Virtual DOM: concept, motivation, and performance implications
- Classic vs. automatic JSX transform (import requirement difference)
- Expressions in JavaScript/TypeScript: definition and relevance to JSX
- SPA performance benefits: reduced server load, improved UX
- Conventions: `src/` directory, `.tsx` file extension

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260918_082501UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/47bae49)

---

# Lesson 05 - React components, props and state

_23-09-2026 (G.2.10)_

**Summary**

- Reviewed the distinction between the real DOM and React’s Virtual DOM
- Demonstrated why direct DOM manipulation must be avoided when using React
- Explained the role of `createRoot` as the bridge between the DOM and React
- Showed how React reconciles the Virtual DOM with the real DOM (only updating what changed)
- Used `MutationObserver` to observe and prove React’s minimal DOM update behavior
- Introduced JSX-based component functions and the naming convention (capitalized functions)
- Explained how component attributes map to function parameters (props), including destructuring
- Introduced the problem of component state management
- Demonstrated why naive approaches to state (local variables, module-level variables) fail in React
- Introduced `useState` as the correct mechanism for maintaining component state
- Showed a `Counter` component example with two independent instances

**Topics Covered**

- Virtual DOM vs. real DOM
- `createRoot`: the React/DOM boundary
- React reconciliation: minimal DOM updates
- `MutationObserver` API (DOM specification, not React)
- JSX syntax and component functions
- Component naming rules (must start with uppercase)
- Props: attribute-to-parameter mapping and destructuring
- The `key` attribute: purpose, uniqueness requirement, and consequences of misuse
- Component composition and file structure conventions
- State management problem: why local and module-level variables fail
- `useState` hook: syntax, tuple return, initial value, setter function
- `setInterval` and the model/view update loop
- `App` component as application root
- React documentation resources ([react.dev](https://react.dev))

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260923_101755UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/bf1d2f1)

---

# Lesson 06 - Practical class: React effects

_25-09-2026 (F.-1.11 LH3)_

**Summary**

- Practical class, with no lecture: students worked autonomously on the lecture notes [Introduction to React Effects](https://github.com/isel-leic-daw/s2627i-53d/blob/main/00-lecture-notes/notes-06-react-effects.md), with support from the lecturer.

**Topics Covered**

- The `Timer` component: why `setInterval` cannot be called during the render
- The `useEffect` hook: _effect function_, dependency array and _cleanup function_
- Enabling and disabling a component: _mounting_ and _unmounting_
- Making the period configurable: dependency array and _stale observations_
- State setter with an _update function_ (`setCount(currState => currState + 1)`)
- Additional exercise: pause/resume button for the `Timer` component

---
**Resources**

- [Lecture notes: Introduction to React Effects](https://github.com/isel-leic-daw/s2627i-53d/blob/main/00-lecture-notes/notes-06-react-effects.md)

---

# Lesson 07 - React effects, refs and context

_30-09-2026 (G.2.10)_

**Summary**

- Reviewed the `useEffect` hook: motivation, correct usage, and dependency array semantics
- Demonstrated the problem of running side-effectful code directly inside a component function
- Showed how `useEffect` solves the infinite re-render loop caused by state updates inside the component body
- Introduced the cleanup function returned by the effect callback, with a `setInterval`/`clearInterval` example
- Introduced `useRef` as a way to hold mutable state that does not trigger re-renders
- Briefly introduced `useContext` as a mechanism for sharing state across a component tree without prop drilling

**Topics Covered**

- React component rendering model: who calls the component function and how many times
- `useState` recap: state triggers re-render
- `useEffect`: purpose, syntax, dependency array, and cleanup function
- Common mistake: side effects directly in the component function cause infinite loops
- `useRef`: mutable state that does not cause re-renders
- `useContext`: sharing state across a component subtree

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20260930_101050UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/4804ae1)

---

# Lesson 08 - React context

_02-10-2026 (F.-1.11 LH3)_

**Summary**

- Demonstrated the use of `createContext` and `useContext` in React with TypeScript
- Showed how to type a context using a union type (e.g., `"light" | "dark"`)
- Explained how child components inherit context values via `useContext`
- Demonstrated combining `useContext` with `useState` to allow individual components to override the inherited theme
- Debugged a live issue where buttons were unexpectedly changing theme, traced to an unintended nested `ThemeContext.Provider` being created inside the `Panel` component

**Topics Covered**

- `createContext` and its generic type parameter
- `useContext` hook usage in child components
- Typing a React context with a TypeScript union type
- `ThemeContext.Provider` and the `value` prop
- Passing `value` to a context provider (light vs dark)
- TypeScript enforcement of valid context values (e.g., `"gray"` rejected as not assignable)
- Combining `useContext` with `useState` to initialize local state from inherited context
- How `useState` only uses its initial value on the first render
- Live debugging: unintended nested provider causing unexpected re-rendering behavior
- CSS theming classes: `panel-light`, `panel-dark`, `button-light`, `button-dark`

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261002_094112UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/5632a24)

---

# Lesson 09 - Discussions of the first exercise set

_07-10-2026 (G.2.10)_

**Summary**

- Discussions of the first exercise set.

---

# Lesson 10 - No class

_09-10-2026 (F.-1.11 LH3)_

**Summary**

- No class: cancelled due to lack of water supply at ISEL.

---

# Lesson 11 - Discussions of the first exercise set

_14-10-2026 (G.2.10)_

**Summary**

- Discussions of the first exercise set.

---

# Lesson 12 - Discussions of the first exercise set

_16-10-2026 (F.-1.11 LH3)_

**Summary**

- Discussions of the first exercise set.

---

# Lesson 13 - Discussions of the first exercise set

_21-10-2026 (G.2.10)_

**Summary**

- Discussions of the first exercise set.

---

# Lesson 14 - Gradle, Spring Boot and Servlets

_23-10-2026 (F.-1.11 LH3)_

> **Note:** the code for this lesson is in the [`lesson14`](https://github.com/isel-leic-daw/s2627i-53d/tree/main/lesson14) folder. In the recording it is referred to as `lesson12`: the folder was later renamed so that its number matches the lesson number.

**Summary**

- Reviewed the purpose and role of Gradle as a build automation and dependency management tool
- Compared Gradle to equivalent tools in other ecosystems (npm, Maven, NuGet)
- Demonstrated the Gradle Wrapper mechanism and its rationale
- Walked through a Spring Boot project structure created via Spring Initializr
- Demonstrated building and running a Spring Boot application as an uber JAR
- Introduced HTTP Content Negotiation via the `Accept` header
- Briefly introduced Java Servlets (via Tomcat) as the low-level foundation underlying Spring

**Topics Covered**

- Gradle: purpose, concepts (tasks, plugins, dependency management)
- Dependency management: repositories, versioning challenges, Maven Central
- Gradle vs. Maven vs. npm vs. NuGet: cross-ecosystem comparison
- Gradle Wrapper: rationale, structure, version pinning
- Spring Boot project structure (from Spring Initializr)
- Build output: the uber JAR and its contents
- Running a Spring Boot application via `java -jar`
- HTTP Content Negotiation: the `Accept` header
- Java Servlets: `HttpServlet`, `doGet`, `doPost`, request/response objects
- Horizontal vs. vertical scalability

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261023_092443UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/b12ca80)
- [Lecture notes: Build Automation and Continuous Integration](https://github.com/isel-leic-daw/s2627i-53d/blob/main/00-lecture-notes/notes-10-build-and-ci.md)
- [Lecture notes: Spring Boot introductory exercises](https://github.com/isel-leic-daw/s2627i-53d/blob/main/00-lecture-notes/notes-11-spring-boot-intro.md)

---

# Lesson 15 - Servlets, filters and the Spring MVC pipeline

_28-10-2026 (G.2.10)_

> **Note:** the code for this lesson is in the [`lesson15`](https://github.com/isel-leic-daw/s2627i-53d/tree/main/lesson15) folder. In the recording it is referred to as `lesson13`: the folder was later renamed so that its number matches the lesson number.

**Summary**

- Reviewed the Spring Boot project structure and how to run the application via command line using the Uber JAR
- Explained the JAR manifest and how the JVM locates the entry point (`Main-Class`)
- Introduced HTTP server implementations in Java: Jetty and Tomcat, both built on the Servlet API
- Demonstrated a raw Servlet implementation (`HttpServlet`, `doGet`, `doPost`, etc.)
- Introduced HTTP filters as a middleware/pipeline mechanism, equivalent to Express middleware (`next`)
- Explained logging with SLF4J: log levels (debug, info, warning, error, fatal) and why `println` should be avoided in server code
- Introduced Spring MVC (`spring-boot-starter-web`) and how it abstracts over the Servlet layer
- Explained Inversion of Control (IoC) and Dependency Injection (DI) via constructor injection
- Demonstrated the Spring MVC pipeline: `@RestController`, `@GetMapping`, `@PostMapping`, `@PathVariable`, `@RequestParam`, `@RequestBody`
- Showed how to register a custom `HandlerMethodArgumentResolver` (`ClientIpArgumentResolver`) to inject custom types into controller methods
- Briefly introduced Jakarta Validation annotations (`@Size`, etc.) for input validation
- Recommended reviewing the Backend Code Organization guide for structuring Spring projects

**Topics Covered**

- Running a Spring Boot app via Gradle (`build` task) and directly via `java -jar`
- Uber JAR structure and the `MANIFEST.MF` file (`Main-Class`, `Start-Class`)
- Kotlin file-level functions and the compiler-generated class name convention
- Java Servlet API: `HttpServlet`, `doGet`, `doPost`, `doHead`, `doDelete`, etc.
- HTTP methods: `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `CONNECT`, `OPTIONS`, `TRACE`, `PATCH`
- The `HEAD` method: purpose, historical use for cache validation, and the `If-Modified-Since` header
- HTTP filters: `HttpFilter`, `doFilter`, `FilterChain` / `chain.doFilter()` (equivalent to Express `next`)
- Jetty and Tomcat as Servlet-compatible HTTP servers
- Logging with SLF4J: log levels, configuration, and why loggers are essential in server-side code
- Spring MVC dependency (`spring-boot-starter-web`) and its role
- Inversion of Control and Dependency Injection via constructor parameters
- `@Configuration`, `WebMvcConfigurer`, `addArgumentResolvers`, `addInterceptors`
- `@RestController` and the MVC pattern (Model-View-Controller), where the view is JSON
- `@GetMapping`, `@PostMapping` with path parameters and `@PathVariable`
- `@RequestParam` for query string parameters
- `@RequestBody` and automatic JSON-to-Kotlin object deserialization
- Custom `HandlerMethodArgumentResolver`: `supportsParameter`, `resolveArgument`
- `ClientIp` custom argument type resolved from the TCP remote address
- Jakarta Validation annotations (`@Size`, etc.) for request body validation
- Backend code organization: controllers, services, data access layers

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261028_112547UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/dde2729)
- [Lecture notes: Inversion of Control and Dependency Injection](https://github.com/isel-leic-daw/s2627i-53d/blob/main/00-lecture-notes/a-inversion-of-control-and-dependency-injection.md)
- [Lecture notes: Backend Code Organization](https://github.com/isel-leic-daw/s2627i-53d/blob/main/00-lecture-notes/b-backend-code-organization.md)

---

# Lesson 16 - Practical class: Spring MVC request data, validation and JSON

_30-10-2026 (F.-1.11 LH3)_

**Summary**

- Introduced the lab exercises for Lesson 16: a Spring MVC application with random number injection and a Tic-Tac-Toe backend project.
- Reviewed how HTTP request data is obtained in Spring MVC: query parameters, path variables, and request object data.
- Explained Jakarta Validation (`@Valid`, `@NotNull`, `@Size`, `@Min`, etc.) and how Spring uses it to validate incoming request bodies.
- Discussed the Jakarta Beans Validation specification and the concept of Spring-managed beans.
- Demonstrated `@RestController` and automatic JSON serialization/deserialization via Spring's `MessageConverter` infrastructure.
- Introduced the concept of separate input/output model classes (DTOs) versus domain objects.
- Briefly touched on custom `HttpMessageConverter` beans (QR code example).

**Topics Covered**

- Lab exercise 1: Spring MVC endpoint with random number injection per request
- Lab exercise 2: Tic-Tac-Toe project setup (Docker, Postgres, Spring backend organization)
- URI structure recap: scheme, path, query, fragment
- Obtaining request data: path variables vs. query parameters (who defines the name)
- Jakarta Validation: `@Valid`, `@NotNull`, `@Size`, `@Min`, constraint annotations on data classes
- How Spring intercepts requests and rejects invalid bodies before reaching the controller
- `@RestController` and automatic JSON conversion
- `HttpMessageConverter` and content negotiation (`Accept` header)
- JavaBeans specification: origin of the name, purpose (data transfer objects)
- Separation of domain objects from API input/output models (DTOs)
- Brief history: Java, Kotlin island names, JavaBeans/coffee beans etymology

---
**Resources**

- [Recording (part 1)](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261030_092916UTC-Meeting%20Recording.mp4)
- [Recording (part 2)](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261030_102545UTC-Meeting%20Recording.mp4)
- [Tic-Tac-Toe project](https://github.com/isel-leic-daw/s2627i-53d/tree/main/jvm/tic-tac-toe)

---

# Lesson 17 - Spring MVC interceptors and argument resolvers

_04-11-2026 (G.2.10)_

**Summary**

- Reviewed the Spring MVC request pipeline and how HTTP requests reach a controller method
- Introduced interceptors: purpose, configuration, and lifecycle hooks (`preHandle`, `postHandle`)
- Reviewed argument resolvers: purpose and how Spring resolves method parameters of custom types
- Demonstrated the relationship between interceptors and argument resolvers when sharing state per request
- Introduced the assignment requirement: unique `RequestIdentifier` per request, passed via argument resolver and logged via interceptor
- Previewed next lecture topic: Server-Sent Events (SSE)

**Topics Covered**

- Spring MVC request pipeline recap
- `@Configuration` and `WebMvcConfigurer`
- Interceptors: `preHandle` and `postHandle` hooks
- Argument resolvers: resolving custom parameter types in controller methods
- Coordinating interceptors and argument resolvers via request attributes
- Assignment walkthrough: `RequestIdentifier`, logging, and concurrent request handling
- Brief mention of Server-Sent Events for the next session

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261104_124352UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/1a79375)

---

# Lesson 18 - Server-Sent Events (SSE)

_06-11-2026 (F.-1.11 LH3)_

**Summary**

- Introduction to Server-Sent Events (SSE) as an HTTP extension for server-to-client communication
- Motivation: limitations of standard HTTP request-response model for real-time applications
- SSE specification: text/event-stream media type, event format, and long polling technique
- Modern web architecture overview: intermediaries, load balancers, Docker, cloud hosting
- Spring Boot implementation using SseEmitter
- Low-level Servlet implementation for comparison
- Browser-side EventSource API and React client demo

**Topics Covered**

- HTTP limitations: client-initiated communication only
- Polling vs. long polling vs. SSE
- SSE as a standardized long polling technique (specified in the WHATWG HTML Living Standard)
- text/event-stream media type and its role
- SSE event format: fields (event, data, id, retry), line format, blank-line delimiter
- Last-Event-ID header for reconnection
- Scalability trade-offs of persistent connections
- Modern web architecture: reverse proxies, tunnels, load balancing, Docker replicas
- Spring Boot SseEmitter API
- Java ScheduledExecutorService for periodic event emission
- CORS and @CrossOrigin annotation
- Servlet-level SSE implementation
- Browser EventSource API (HTML5 specification)
- React client: state management, addEventListener for typed events, useEffect considerations

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261106_093049UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-daw/s2627i-53d/commit/27b9be3)

---

# Lesson 19 - Course project: a ChatGPT-like web application

_11-11-2026 (G.2.10)_

**Summary**

- Short lesson focused on introducing the course project: building a ChatGPT-like web application using LLM APIs.
- The project requirements, the recommended architecture and key technical concepts were explained: system prompts, token usage, streaming responses and Server-Sent Events.
- Deadlines and discussion scheduling were communicated: requirements document in the repository by 15 November, requirements discussions in the week of 16-20 November, final delivery on 3 December.

**Topics Covered**

- Project brief: building a ChatGPT/Claude-style web application
- Choice of LLM API (OpenAI, Anthropic, Gemini, Perplexity, or local models such as Ollama)
- How LLMs work: stateless interactions, context window, token consumption
- System prompts vs. user prompts
- Conversation history and context compaction
- Streaming responses from the LLM APIs, forwarded to the browser via Server-Sent Events (SSE)
- Recommended architecture: React frontend, Kotlin/JVM backend, PostgreSQL
- Deployment: Docker containers, reverse proxy, load balancer
- Project deadlines and discussion scheduling

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261111_121946UTC-Meeting%20Recording.mp4)

---

# Lesson 20 - Web API design: resources, URIs and HTTP methods

_27-11-2026 (F.-1.11 LH3)_

**Summary**

- Introduced the foundational steps for designing a modern web application, focusing on API-first thinking.
- Reviewed the three pillars of the Web Architecture (W3C, 2004): identification, interaction, and formats.
- Explained what resources are and how URIs identify them.
- Covered the semantics of HTTP methods: GET, POST, PUT, PATCH, DELETE.
- Discussed REST API design principles: resource-oriented URIs, nouns over verbs, uniform interfaces.
- Demonstrated analysis of real API examples (TikTok app, mail API, OpenAPI/Swagger format).
- Introduced idempotency and safety as properties of HTTP methods.
- Previewed next week's topics: infrastructure, reverse proxies, load balancers.

**Topics Covered**

- Web application architecture: client, server, and the API as the "glue"
- The W3C Web Architecture document (2004) and its three pillars
- Resources, URIs, and resource identification
- HTTP methods and their semantics: GET, POST, PUT, PATCH, DELETE
- Safety and idempotency of HTTP methods
- REST API design principles
- OpenAPI/Swagger file structure
- Resource naming conventions: nouns vs. verbs in URIs
- Practical API analysis: TikTok app, mail API, Gemini chat
- Using AI tools to validate API design decisions

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20DAW-LEIC53D%2FDAW%20-%20LEIC53D-20261127_100949UTC-Meeting%20Recording.mp4)

---
