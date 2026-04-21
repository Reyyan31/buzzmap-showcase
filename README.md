# BuzzMap — Real-Time Event Discovery Platform

> **Production backend built for Nodescale LLC (USA) · Remote engagement · Oct 2025 – Jan 2026**

BuzzMap is a live event-discovery platform for US audiences — users post and discover events around them in real time. I was brought in as the backend engineer to build the entire server-side from scratch, working fully remotely with the US-based engineering team.

🔗 **Live platform:** [buzzmap.org](https://buzzmap.org)

---

## My Role

**Backend Engineer (sole backend developer on the project)**

I designed and built the complete production backend, including architecture decisions, API design, real-time infrastructure, and auth — all delivered to US engineering standards in a fully async remote environment.

---

## What It Does

- Users discover **live and upcoming events near them** using location-based search
- Events update in **real time** — new posts, RSVPs, and changes appear instantly without page refresh
- Secure user accounts with **social login (OAuth 2.0)**
- High-traffic endpoints protected with **rate limiting** and **Redis caching**
- Designed to handle concurrent users across multiple geographic regions

---

## 📸 Screenshots

<table>
  <tr>
    <td><img src="buzzmap-1.jpeg" alt="BuzzMap Screenshot 1" width="100%"/></td>
    <td><img src="buzzmap-2.jpeg" alt="BuzzMap Screenshot 2" width="100%"/></td>
  </tr>
  <tr>
    <td><img src="buzzmap-3.jpeg" alt="BuzzMap Screenshot 3" width="100%"/></td>
    <td><img src="buzzmap-4.jpeg" alt="BuzzMap Screenshot 4" width="100%"/></td>
  </tr>
</table>

## Key Problems I Solved

### ⚡ Real-Time Event Feeds
Implemented WebSocket connections so clients receive live updates the moment a new event is posted or modified — no polling, no page refresh needed.

### 📍 Geolocation APIs
Built location-aware endpoints that query events within a radius, sorted by proximity. Handled coordinate indexing for efficient geo queries at scale.

### 🔐 Auth & Security
Delivered OAuth 2.0 social login alongside traditional JWT auth, with rate limiting on all public endpoints to prevent abuse — matching the security expectations of a US production system.

### 🚀 Remote Delivery Standards
Working async with a US team meant strict PR discipline, API versioning from day one, structured error responses, and Swagger/OpenAPI documentation — no hand-holding, just shipping.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB |
| Cache / Pub-Sub | Redis |
| Real-Time | WebSockets |
| Auth | OAuth 2.0 · JWT |
| API Docs | Swagger / OpenAPI |
| Version Control | Git / GitHub |

---

## Architecture Overview

```
Client
  │
  ├── REST API (Express.js)
  │     ├── Auth routes (OAuth 2.0 / JWT)
  │     ├── Event routes (CRUD + geo search)
  │     └── Rate limiting middleware
  │
  ├── WebSocket Server
  │     └── Real-time event feed broadcasts
  │
  ├── MongoDB  ──── Geo-indexed event data
  └── Redis    ──── Session cache · Rate limiting · Pub/Sub
```

---

## Results

- ✅ Delivered full production backend within contract timeline
- ✅ Zero critical incidents post-launch
- ✅ Passed US client code review with PR discipline and API documentation standards
- ✅ Platform live and serving real users at [buzzmap.org](https://buzzmap.org)

---

## About This Repo

> The source code for BuzzMap is proprietary and owned by Nodescale LLC. This repository exists to document my contribution, the technical decisions made, and the problems solved — as is standard practice for professional portfolio showcases.

**Experience letter from Nodescale LLC available on request.**

---

*Built by [Reyyan Alam](https://github.com/Reyyan31) · Backend Engineer · Node.js & APIs · Cloud & DevOps*
