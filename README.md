# Omnia.js

[![NPM Version](https://img.shields.io/npm/v/omnia.svg?style=flat-square)](https://www.npmjs.com/package/omnia)
[![Build Status](https://img.shields.io/github/actions/workflow/status/TWOJA_NAZWA/omnia/ci.yml?style=flat-square)](https://github.com/TWOJA_NAZWA/omnia/actions)
[![Status](https://img.shields.io/badge/status-in_development-red.svg?style=flat-square)](https://github.com/TWOJA_NAZWA/omnia)

**Omnia.js** is an aspirational project to build the fastest possible backend framework for Node.js. It is being designed for developers who find existing frameworks too slow, too bloated, or too complex for high-demand microservices and APIs.

The core philosophy is that **performance is not a feature, it's the foundation**. Every decision, from the router to the request/response objects, is made with one question in mind: "Is this the absolute fastest way to do this?"

This project is in its early stages. This `README` describes the intended design and goals.

## The Goal & Philosophy

Omnia.js aims to achieve near-native performance by adhering to a few key principles:

1.  **Minimalist Core:** The framework will provide only the bare essentials: a router and request/response handling. Everything else (like advanced body parsing, validation, etc.) will be an on-demand, opt-in utility.
2.  **A Smarter Router:** The core router will be built using a high-performance Radix Tree (prefix tree) instead of slow, regex-based matching. This ensures that routing time remains negligible, even with thousands of routes.
3.  **Zero-Overhead Abstractions:** Request and response objects will be lightweight wrappers around Node's native `req` and `res`. We will avoid unnecessary object creation and proxying.
4.  **On-Demand Parsing:** The request body will *never* be parsed unless you explicitly ask for it by calling `await req.json()` or `await req.text()`. This saves massive resources on `GET` requests and for routes that don't need a body.
5.  **Async-First:** The entire API is designed around `async/await` for modern, non-blocking I/O.

## Roadmap (v0.1.0)

This is the current development plan to reach a stable, production-ready v0.1.0.

* [ ] **Core:** Basic server scaffolding around `node:http`.
* [ ] **Router:** Implement a high-performance, Radix-tree-based router.
* [ ] **Context:** Design minimal `Request` and `Response` objects.
* [ ] **Utilities:** Add on-demand body parsers (`.json()`, `.text()`, `.buffer()`).
* [ ] **Benchmarks:** Create a comprehensive benchmark suite comparing Omnia to Express, Fastify, and `node:http`.
* [ ] **API:** Finalize the v0.1.0 public API.
* [ ] **Docs:** Write initial documentation and guides.

## Aspirational API (What it will look like)

The API is intended to be simple, modern, and predictable.

```javascript
import { Omnia } from 'omnia';
// or const { Omnia } = require('omnia');

const app = new Omnia();

// Simple GET route
app.get('/', async (req, res) => {
  res.json({ message: 'Welcome to Omnia.js' });
});

// Route with parameters
app.get('/users/:id', async (req, res) => {
  const { id } = req.params;
  res.json({ user_id: id });
});

// POST route with on-demand JSON parsing
app.post('/data', async (req, res) => {
  try {
    // Only parse the body when you need it
    const body = await req.json();
    console.log(body);
    res.json({ received: body });
  } catch (err) {
    res.status(400).json({ error: 'Invalid JSON' });
  }
});

// Start the server
app.listen(3000, () => {
  console.log('Omnia.js server running on http://localhost:3000');
});
