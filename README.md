<div align="center">

# Ritesh Jadhav

**Computer Science Engineering Undergraduate • Class of 2028**  
*ITM Skills University • Mumbai, India*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ritesh-jadhav-019007319)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://www.leetcode.com/riteshjadhav283)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/RiteshJadhav283)
[![Email](https://img.shields.io/badge/Email-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:ritesh6798@hotmail.com)

<br/>

```
Distributed Systems • Real-Time Web Architectures • Applied Machine Learning • Embedded Simulation
```

</div>

---

### ⚡ Executive Summary

- **Production Open-Source Experience**: Software Development Intern at **[FOSSEE, IIT Bombay](https://fossee.in/)**, engineering **[OpenHW Studio](https://github.com/OpenHW-Studio)** — an interactive browser-based embedded systems simulation platform.
- **Engineering Philosophy**: Focused on building robust backend systems, distributed transaction workflows, and data-driven prediction models with verifiable correctness and clean architecture.
- **Technical Trajectory**: Combining full-stack product development with distributed systems fundamentals, applied machine learning pipelines, and foundational systems programming.

---

## 🏛️ Production & Open Source Experience

### **Software Development Intern** — [FOSSEE, IIT Bombay](https://fossee.in/) *(OpenHW Studio)*
> *OpenHW Studio is an open-source, web-based embedded systems simulation platform that executes microcontroller firmware and simulates electronic sensors directly in the browser.*

- **Hardware Emulation & Sensor Pipelines**: Integrated interactive simulation workflows for microcontrollers and discrete hardware peripherals (ESP32, DHT22, MQ2, HC-SR04, and raindrop sensors).
- **Real-Time Hardware-State Synchronization**: Designed state-synchronization mechanisms between client-side simulation engines and application runtime state, enabling live pin-level visualization and digital/analog I/O updates.
- **Full-Stack Simulation Tooling**: Developed modular features across frontend canvas interactions, backend API services, automated code assessment runners, and interactive learning workflows.
- **Core Maintenance Team**: Continuing development in a 4-intern core engineering team focused on platform optimization, memory profiling, bug fixes, and simulation stability across modern browsers.

---

## 🚀 Featured Engineering Projects

### 1. [TransactCore — Distributed Financial Transaction Coordinator](https://github.com/RiteshJadhav283/Distributed_Transaction_System_System_Design)
> **Stack:** `FastAPI` • `PostgreSQL` • `Redis` • `SQLAlchemy` • `Pydantic`

An academic distributed transaction coordinator that models atomic multi-party financial transactions under network partitions and system failures.

- **Two-Phase Commit (2PC)**: Implemented strict **Prepare** and **Commit/Abort** phases across distributed account and ledger services to ensure atomicity ($ACID$).
- **Concurrency & Idempotency**: Leveraged Redis for distributed lock acquisition and idempotent request deduplication to prevent double-spending under concurrent client retries.
- **Fault Tolerance & Rollbacks**: Integrated automated compensating transaction logic and audit trails to safely revert partial state updates upon downstream service failures.

```
[Client Request] ──> [FastAPI Coordinator] ──> [Redis: Idempotency & Locks]
                              │
             ┌────────────────┴────────────────┐
             ▼ (Phase 1: Prepare)              ▼ (Phase 2: Commit / Compensate)
    [Account Ledger (PG)]              [Audit & Fraud Service (PG)]
```

---

### 2. [PriceWatch — Real-Time Price Tracking & Alert Engine](https://github.com/RiteshJadhav283/PriceWatch)
> **Stack:** `Node.js` • `Express` • `MongoDB` • `Socket.io` • `React` • `SearchAPI`

A production-style price tracking platform that aggregates multi-platform e-commerce pricing and broadcasts instant price-drop alerts to connected clients.

- **Scheduled Background Workers**: Implemented scheduled cron runners (`node-cron`) to periodically poll product listings without blocking the main event loop.
- **Real-Time WebSocket Push**: Integrated `Socket.io` for bi-directional event streaming, pushing instantaneous price-drop alerts directly to active user sessions.
- **Data Ingestion & Caching**: Engineered automated price extraction with `SearchAPI` and cached responses to minimize external API overhead and respect rate limits.

---

### 3. [Samavesh — Mumbai Urban Transit & Bus Bunching Dashboard](https://github.com/RiteshJadhav283/Samavesh-Frontend)
> **Stack:** `Next.js 16` • `React 19` • `TypeScript` • `Leaflet GIS` • `Recharts` • `Express` • `MongoDB`

A geospatial transit visualization platform built to monitor route adherence, track bus headways, and mitigate bus bunching across Mumbai's public transit network.

- **Geospatial Route Mapping**: Interactive map interface utilizing `Leaflet` and `React-Leaflet` to plot vehicle telemetry, stop sequences, and live headway spacing along transit corridors.
- **Headway & Telemetry Analytics**: Visualized interval variance between consecutive buses using `Recharts` to help operators identify bunching bottlenecks.
- **Modern Next.js Architecture**: Built with Next.js 16 App Router, TypeScript, and server components for performant client-side state rendering.

---

### 4. [Web-Based Arduino Simulator](https://github.com/RiteshJadhav283/Web-Based-Arduino-Simulator)
> **Stack:** `React` • `Konva Canvas` • `AVR8js` • `Vite`

A browser-native visual circuit designer and microcontroller emulator enabling interactive hardware prototyping.

- **Interactive Visual Canvas**: Drag-and-drop circuit canvas built with `Konva` featuring dynamic wire routing, custom bend points, and pin-assignment collision resolution.
- **Microcontroller Emulation**: Integrated `AVR8js` instruction-set emulator to execute compiled Arduino hex code in real time within the browser thread.
- **Automatic Code Generation**: Dynamically translates user-designed wiring layouts into starter C++ Arduino sketches.

---

### 5. [Air Quality Index (AQI) Regression Pipeline](https://github.com/RiteshJadhav283/AQI-prediction-Model)
> **Stack:** `Python` • `Scikit-Learn` • `Pandas` • `NumPy` • `Streamlit`

An end-to-end applied machine learning project predicting city-level AQI across India using multi-pollutant concentrations from the Central Pollution Control Board (CPCB) dataset (2015–2020).

- **Full ML Pipeline**: Conducted exploratory data analysis, missing-value imputation, outlier removal, and correlation analysis across major pollutants ($\text{PM}_{2.5}$, $\text{PM}_{10}$, $\text{NO}_2$, $\text{SO}_2$, $\text{CO}$).
- **Regression Modeling**: Evaluated multiple regression models with `scikit-learn`, measuring $R^2$, RMSE, and MAE to select the optimal predictor.
- **Interactive UI**: Deployed an interactive `Streamlit` interface allowing users to test multi-pollutant inputs and evaluate predicted air quality ratings.

---

## 🎯 Current Exploration & Technical Trajectory

```
┌──────────────────────────────────────────────┐     ┌──────────────────────────────────────────────┐
│          Applied Machine Learning            │     │       Systems & Low-Level Foundations        │
├──────────────────────────────────────────────┤     ├──────────────────────────────────────────────┤
│ • Statistical Learning & Feature Engineering │     │ • POSIX Socket Programming & Networking in C │
│ • Probabilistic Match Outcome Modeling       │     │ • Concurrency Primitives & Memory Layout     │
│   (Predictive EPL match modeling project)    │     │ • Active learning towards OS/Kernel concepts │
│ • Reinforcement Learning for Transit Routing │     │   (Hands-on learning goal; not claiming exp) │
└──────────────────────────────────────────────┘     └──────────────────────────────────────────────┘
```

---

## 🛠️ Technical Toolkit

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | `C` • `C++` • `Python` • `JavaScript (ES6+)` • `TypeScript` • `SQL` |
| **Backend & Distributed Systems** | `Node.js` • `Express` • `FastAPI` • `Redis` • `Socket.io` • `RESTful APIs` |
| **Databases & ORMs** | `PostgreSQL` • `MongoDB` • `SQLAlchemy` • `Mongoose` |
| **Frontend & UI** | `React` • `Next.js` • `Tailwind CSS` • `HTML5 / CSS3` • `Leaflet GIS` • `Konva` |
| **Tools & Infrastructure** | `Git` • `GitHub` • `Docker` • `Linux / POSIX Shell` • `Postman` • `Vite` |

---

<div align="center">

*Focused on continuous engineering rigor, defensible projects, and open-source collaboration.*  
**[Get in touch](mailto:ritesh6798@hotmail.com)** • **[Connect on LinkedIn](https://linkedin.com/in/ritesh-jadhav-019007319)**

</div>
