# 🌦️ WeatherScope Async

**Lab Assignment 2 | Web Dev II (Advanced JavaScript & React Architecture)**

A browser-based weather monitoring dashboard built ground-up in **pure JavaScript**. The goal is mastering the **Event Loop, async flow control, and persistent state management** in the browser.

---

## What It Does

- **Live Atmospheric Data:** Pulls real-time conditions (temperature, humidity, wind velocity) from OpenWeatherMap's API
- **Execution Tracer:** Built-in diagnostic panel showing exactly how your code runs—watch the **Call Stack** crunch synchronous code, **Microtasks** (Promises) jump the line, and **Macrotasks** (`setTimeout`) wait their turn
- **Session Persistence:** Stores your search history locally using `localStorage` under the key `lab2_cache`—refresh the page.
- **Fail-Safe Handling:** Network issues? Invalid city names? Caught and handled with proper `try...catch` blocks and user feedback
- **Cyber-Glass Interface:** Responsive layout using CSS Grid, Flexbox, and backdrop-filter blur effects

---

## Implementation

| Layer | Implementation |
|-------|---------------|
| Core Language | Native JavaScript (ES6+) |
| HTTP Client | Fetch API with `async/await` patterns |
| Visual Layer | CSS3 variables, glassmorphism, neon accents |
| Data Persistence | Web Storage API (`localStorage`) |
| Markup | HTML5 semantic structure |

---

## The Event Loop in Practice

When you hit "Scan," here's the actual execution order playing out in the tracer:

1. **Synchronous Phase** — Main thread executes immediate logging ("INITIATING SYNC BLOCK")
2. **Microtask Priority** — Promise callbacks resolve the moment the stack clears
3. **Macrotask Queue** — `setTimeout` fires only after all microtasks drain
4. **Async I/O** — The `fetch` call hands off to browser Web APIs, keeping the main thread free while packets travel

Watch it happen in real-time through the Runtime Monitor panel.

---

## File Layout
weather-scope/

├── index.html       
├── style.css          
├── script.js        
└── README.md   

---

## Getting It Running

1. **Drop the files** anywhere—local folder, static host, whatever works
2. **API access** is ready to go; the KEY constant in `script.js` is already populated with a working OpenWeatherMap credential
3. **Open** `index.html` in any modern engine (Chromium-based, Firefox, WebKit—all good)
4. **Test drive:** Type a location ("Mumbai", "London", "Tokyo") and hit Scan. Watch the data flow *and* the execution logs populate.

---