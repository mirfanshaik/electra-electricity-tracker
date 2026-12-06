# 🔌 API Documentation — Electra (Electricity Consumption Tracker)

**Project:** Electra — Electricity Consumption Tracker & Bill Calculator  
**Course:** Software Engineering (Project-Based Learning)  
**Version:** 1.0 (Client-Side Prototype) & Planned v2.0 REST Architecture  

---

## 1. Overview
The **Electra** v1.0 prototype is built as a zero-dependency, client-side web application (`index.html`). To achieve responsive 60fps animations, real-time synthesized sound effects, and physical keyboard synchronization without external audio or server dependencies, it leverages **Browser Web APIs** and **CDN Web Endpoints**.

Additionally, to support future full-stack deployment (as outlined in the Software Engineering System Architecture), the planned **RESTful Backend API endpoints** are also documented below.

---

## 2. Browser Web APIs Used in Electra v1.0 Prototype

### 2.1 Web Audio API (`window.AudioContext`)
* **Purpose:** Synthesizes tactile mechanical key-switch clicks, function button clacks (`DEL`, `NEXT`), clear tones (`AC`), ascending confirmation chimes (`=`), and error buzzes in real time without loading external `.mp3` or `.wav` files.
* **Interfaces & Methods Used:**
  * `window.AudioContext` / `window.webkitAudioContext` — Initializes the audio processing graph on first user interaction.
  * `ctx.createOscillator()` — Generates `triangle`, `sine`, and `sawtooth` waveforms for key-press body thumps, high-frequency keycap snaps, and harmonic chimes.
  * `ctx.createGain()` — Applies rapid exponential volume envelopes (`exponentialRampToValueAtTime`) to prevent audio clipping and create crisp mechanical decay.

### 2.2 RequestAnimationFrame API (`window.requestAnimationFrame`)
* **Purpose:** Drives smooth, hardware-synced 60fps rolling number animations on the retro LCD screen whenever **Units Consumed** (`kWh`) and **Estimated Bill** (`₹`) update or reset.
* **Methods Used:**
  * `requestAnimationFrame(step)` — Executes frame-by-frame cubic ease-out interpolation between the previous displayed value and the newly calculated value.
  * `cancelAnimationFrame(id)` — Cancels in-progress animations cleanly if the user triggers a new calculation or error state mid-transition.

### 2.3 DOM, Keyboard & Pointer Events API
* **Purpose:** Synchronizes physical keyboard typing and desktop pointer movement with the 3D handheld calculator chassis.
* **Interfaces & Events Used:**
  * `keydown` (`KeyboardEvent`) — Maps physical keys (`0–9`, `.`, `Enter`, `=`, `Escape`, `Backspace`, `Tab`) to on-screen key depression animations and input field cycling.
  * `mousemove` & `mouseleave` (`MouseEvent`) — Calculates pointer coordinates relative to the calculator chassis to apply subtle 3D perspective tilt parallax (`rotateX` / `rotateY`).
  * `Element.classList` & `document.createElement` — Dynamically triggers LCD backlight pulses, error shakes, and expanding radial ripple bursts on button clicks.

---

## 3. External Web & CDN Endpoints Used

| Service / Endpoint | URL | Purpose |
| :--- | :--- | :--- |
| **Tailwind CSS Play CDN** | `https://cdn.tailwindcss.com` | Provides utility-first responsive layout, spacing, and color styling. |
| **Google Fonts API** | `https://fonts.googleapis.com/css2` | Serves `JetBrains Mono` (for LCD numerals) and `Inter` (for UI labels). |

---

## 4. Planned Backend REST APIs (Future Full-Stack v2.0)
Based on the Three-Tier Architecture and ER Diagram in the project report, the following RESTful API endpoints are designed for full multi-user database persistence:

| HTTP Method | Endpoint | Description | Request / Response Payload |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Authenticates a Regular User or Admin | **Req:** `{ email, password }` <br> **Res:** `{ token, userId, role }` |
| `POST` | `/api/readings` | Saves a new dated electricity meter reading | **Req:** `{ userId, meterValue, readingDate }` <br> **Res:** `{ readingId, status }` |
| `GET` | `/api/readings/:userId` | Retrieves chronological meter reading history | **Res:** `[{ readingId, meterValue, readingDate }]` |
| `POST` | `/api/bills/calculate` | Calculates units consumed and estimated bill | **Req:** `{ prevReading, currReading, tariffId }` <br> **Res:** `{ unitsConsumed, estimatedAmount }` |
| `PUT` | `/api/tariffs/:tariffId` | Updates the active electricity rate per unit (Admin) | **Req:** `{ ratePerUnit, effectiveDate }` <br> **Res:** `{ updated: true }` |
| `GET` | `/api/reports/:userId` | Generates monthly consumption & bill summary | **Res:** `{ period, totalUnits, totalBill }` |