[README.md](https://github.com/user-attachments/files/29213680/README.md)
# Travlr Getaways — Full Stack Web Application

A full stack travel booking application. It serves a customer-facing site and a separate administrative single-page application (SPA). I built it across CS 465 to practice full stack development, authentication, and API design.

## Tech Stack

- **Frontend (customer):** Express with Handlebars templating (server-rendered HTML)
- **Frontend (admin):** Angular single-page application (SPA)
- **Backend:** Node.js and Express REST API
- **Database:** MongoDB (NoSQL) with Mongoose
- **Authentication:** JSON Web Tokens (JWT), with hashed and salted passwords

---

## Architecture

I built the frontend three ways, and each one solved a different problem. The customer site started as **Express HTML** rendered through Handlebars. The server builds a full page and ships it to the browser. That works well for content that rarely changes, but every click means a new request and a full reload. I layered in **JavaScript** so the browser could handle events, update the DOM, and fetch data without reloading the whole page for small interactions. For the admin side I built an Angular **SPA**. The browser loads the app once, then swaps components and pulls only the data it needs through API calls. The SPA costs more on the first load and takes more work to build, but it gives the admin a smooth, app-like experience, which fits a dashboard where someone runs create, read, update, and delete operations all day.

I chose a **MongoDB** backend because the trip data maps cleanly onto its document model. A trip has varied fields and nested structure, and MongoDB stores that as a JSON-like document with no fixed table schema. I changed the shape of the data several times during development and never had to run a migration. MongoDB also fits a JavaScript stack. Documents come back as objects, so I worked in one data format from the database through Express and into Angular.

## Functionality

**JSON** (JavaScript Object Notation) is a text format for data. Its syntax comes from JavaScript object literals, but the two are not the same. JSON holds only data: strings, numbers, booleans, arrays, and objects. It has no functions, no methods, no logic, and its keys must be quoted strings. JavaScript is a programming language. JSON is a way to write structured data as text. JSON connects the two halves of the app. When the Angular SPA asks for trips, Express queries MongoDB and serializes the result to JSON before sending it over HTTP. The frontend parses that JSON back into objects and renders them. A form submission runs the same path in reverse: the frontend serializes the user input to JSON, posts it to an endpoint, and the backend parses and saves it. Because any language can read JSON and a person can read it too, it serves as the contract between frontend and backend.

I refactored code several times to cut duplication and tighten the app. The clearest case: I pulled repeated trip markup into a single Angular trip-card component, then reused it everywhere a trip needed to appear instead of copying the same HTML into each view. I also moved the API calls into shared service files, so the data-fetching logic lived in one place rather than scattered across components. Reusable UI components pay off in plain ways. You write and test the logic once. A change in the component shows up everywhere it runs. The codebase stays smaller, and anyone debugging it has one source of truth for each piece of the interface.

## Testing

API testing focuses on the app's **endpoints**, the URLs paired with HTTP **methods** that the frontend uses to read and change data. Each method maps to a CRUD operation: GET reads, POST creates, PUT updates, DELETE removes. To test an endpoint I sent it a request and checked the response: did it return the right data, the right HTTP status code, and did it handle bad input as well as good input. I confirmed both the payload and the status code on each route.

**Security** raised the difficulty. Once authentication guards the admin routes, a protected endpoint needs a valid JSON Web Token. Testing those routes means I first authenticate to get a token, then attach it to the requests that follow. A real test plan checks both directions. A request carrying a valid token should succeed. A request with a missing, expired, or wrong token should come back rejected with an unauthorized status. Without that second check, you only prove the happy path and never prove the lock works. Tying methods, endpoints, and security together is how I verified the app both functions and stays protected.

## Reflection

This course moved me closer to my career goals by walking me through a full, working application from the database up to a secured interface. I picked up skills across the whole stack: server-side rendering with Express and Handlebars, building a dynamic SPA in Angular, designing and consuming a REST API, modeling and querying data in MongoDB, and securing a login with JWT and hashed passwords. The engineering habits mattered as much as the tools. I refactored for reuse, split code into components and services, and tested endpoints under authentication instead of assuming they worked. Employers hiring full stack developers ask for these exact skills. I can now point to an application I built end to end, with real authentication, and that makes me a stronger candidate as I move into the field.
