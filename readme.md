# High-Concurrency Crypto Trading Terminal (v1.0)

## Technical Walkthrough
Click the image below to watch the full architectural walkthrough of the High-Concurrency Trading Terminal.

[<img src="image.png" width="100%">](https://youtu.be/KtZ9U5nxXOQ?si=d0kJyO1PY8aprAvI)

## Project Objective
A robust, real-time trading engine designed to manage up to **400 concurrent symbols** across Binance Futures. Developed as a first-generation terminal, the project focuses on high-concurrency data ingestion, risk-weighted execution, and real-time portfolio orchestration. 

---

## Core Engineering Features

### 1. Advanced Risk & Order Management
The terminal prioritizes capital preservation through automated risk calculations:
- **Dynamic Position Sizing:** Automatically calculates trade volume based on a user-defined "Risk in Dollars" and the mathematical distance between Entry and Stop-Loss.
- **Multi-Modal Execution:** Supports three distinct entry strategies:
    - **Market Entry:** Instant execution for high-volatility scenarios.
    - **Setka (Grid) Entry:** A weighted distribution system that splits a single risk-defined position across multiple limit/stop orders based on percentage-based entry points.
    - **Stop-Market Orders:** Precision-timed entries triggered by specific price action.
- **Novel Breakeven (BY) Logic:** A one-click `Bezubytok` feature that dynamically moves Stop-Loss to the entry price and flushes pending orders, effectively "locking in" a risk-free trade as soon as the price moves in the user's favor.

### 2. Signal-to-Trade Pipeline (Telegram Webhook)
The system functions as an automated bridge between screening bots and execution:
- **Python Screener Integration:** Connected to a separate Python-based market screener that identifies high-probability setups.
- **Intelligent Routing:** Webhook ingestion parses incoming Telegram signals. Pairs flagged with `id=1` or `id=2` are automatically routed to specific watchlists.
- **Voice Notifications:** Integrated voice-alert system (via `alert_sound.mp3`) providing low-latency audio feedback on incoming signals, reducing the "time-to-chart" for the trader.

### 3. High-Performance UI/UX Interaction
Designed for "Day Trading" speed, the terminal includes:
- **Chart-Direct Execution:** Functionality to open orders directly through coordinate interaction on the charts.
- **Novel Hot-Key Chart Interaction:** Implements a professional-grade hot-key system for ultra-fast chart-direct execution. Users can open orders instantly by interacting with the chart while holding specific keys:
    - `-m`: Market Order entry.
    - `-e`: Entry Price selection.
    - `-s`: Stop-Loss placement.
    - `-l`: Limit Order / Setka configuration.
- **Rapid System Management:** Global listeners for instant order cancellation (`Cancel All`) and full position flattening, crucial for managing risk during high-volatility events.
- **Coin Selector:** A real-time filtering interface to navigate between the active 270+ symbols currently tracked in the database.

---

## Technical Challenges & Data Engineering

### 1. Concurrency & Stream Management
- **WebSocket Orchestration:** Leverages `Flask-SocketIO` to maintain persistent full-duplex communication.
- **Real-Time PnL Tracking:** Background tasks perform delta-updates every 10 seconds, pushing unrealized PnL and order status updates to the UI without page refreshes.
- **Multi-Tenant Isolation:** Uses **SocketIO Rooms** to ensure isolated data streams for concurrent users.

### 2. Data Persistence & Watchlist Scalability
- **FIFO Rotation Logic:** The database maintains a strict **400-symbol cap**. Once the limit is reached, a First-In-First-Out logic deletes the oldest symbols to make room for new signals, ensuring the engine stays focused on the most recent market activity.
- **Connection Pooling:** Uses `mysql.connector.pooling` to handle high-frequency writes from the Telegram ingestion layer and the trade history logger.

### 3. Security Architecture
- **API Credential Encryption:** Securely stores Binance API keys and secrets with multi-user isolation.
- **Authentication:** Implements `Werkzeug` password hashing for secure user access control.

---

## Architecture Diagram

```mermaid
graph TD
    subgraph External_Data_Sources
        B_API[Binance Futures API]
        T_API[Telegram Bot API]
        PY_SCREEN[Python Screener Bot]
    end

    subgraph Ingestion_Layer
        WEBHOOK[Webhook Handler]
        WS_STR[Binance Stream Manager]
    end

    subgraph Logic_Layer
        APP[Flask Core Engine]
        SOCKET[SocketIO Server]
        CALC[Risk & 'Setka' Calculator]
    end

    subgraph Storage_Layer
        MYSQL[(MySQL Database)]
        POOL[Connection Pool]
    end

    subgraph User_Interface
        UI[Web Dashboard]
        AUDIO[Voice Notifications]
    end

    PY_SCREEN -->|Signals| T_API
    T_API -->|POST Webhook| WEBHOOK
    WEBHOOK --> APP
    B_API <-->|REST/WS| WS_STR
    WS_STR --> APP
    APP <--> POOL
    POOL <--> MYSQL
    APP --> CALC
    CALC -->|Order Execution / BY Logic| B_API
    APP --> SOCKET
    SOCKET -->|Real-time PnL| UI
    APP --> AUDIO
```

---

## Engineering Retrospective & Evolution

### The Monolithic v1.0 Design
The Python/Flask monolith served as a high-fidelity prototype, allowing for rapid iteration of the risk management engine and the "BY" logic. It successfully managed up to 30 concurrent users and 400 symbol streams with minimal latency.

### Current Status: NextJS Migration
As of this documentation, the project has successfully evolved and been **entirely rewritten in NextJS**. This evolution shifted the architecture from a server-side rendered monolith to a modern, client-side focused application with:
- Improved state management for 270+ real-time tickers.
- Enhanced chart interactions using modern React-based visualization libraries.
- Superior modularity in the execution and risk calculation layers.

---

## Legacy Status Note
**Legacy Status & Evolution Note:** This repository contains the legacy v1.0 engine which served as the **architectural foundation** and **functional base** for the project's evolution. While the system has since been migrated to a modern NextJS stack, the core algorithmic logic, risk management strategies, and data pipeline patterns established here were transported directly to the current production version. This legacy codebase represents the "foundational fold"—the essential engineering base upon which all subsequent optimizations, modularity, and feature expansions were built.
This repository documents the original proof-of-concept and technical foundation; subsequent production iterations evolved from this architecture are managed privately.
