<div align="center">

# Stock Market Order Matching Engine (Rust + Python)

**High-performance limit order book & price-time priority matching engine written in Rust (`rust_decimal`), paired with Python market data utilities.**

[![Rust](https://img.shields.io/badge/Rust-2021%20Edition-orange.svg)](Rust-Trading-Engine/Cargo.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## Architecture

```mermaid
flowchart TD
    MD[Alpha Vantage Market Data - app.py] --> OB[Limit Order Book]
    ORD[Incoming Bid / Ask Orders] --> ME[Rust Matching Engine]
    ME <--> OB
    ME --> FILL[Trade Execution & Fills]
```

## Order Matching Flow

```mermaid
sequenceDiagram
    participant Trader
    participant Engine as Rust Matching Engine
    participant Book as Order Book (Bid/Ask Levels)
    Trader->>Engine: Submit Limit Order (Price, Qty, Side)
    Engine->>Book: Check Crossing Price Levels
    alt Match Found
        Book-->>Engine: Fill Against Best Price-Time Level
        Engine-->>Trader: Execution Report
    else No Immediate Match
        Engine->>Book: Insert Resting Limit Order
    end
```

## Project Structure

- `Rust-Trading-Engine/src/matching_engine/orderbook.rs` — Price-level order book with `rust_decimal` precision
- `Rust-Trading-Engine/src/matching_engine/engine.rs` — Order matching & fill logic
- `app.py` — Market data integration (reads `ALPHAVANTAGE_API_KEY` from environment)

## Quick Start

```bash
# Run Rust Trading Engine
cd Rust-Trading-Engine
cargo build --release
cargo run

# Optional Python Market Data Utility
cp .env.example .env
python3 app.py
```

## Contact
- **Author:** Harsh Pandhe · [harshpandhe.com](https://harshpandhe.com) · [@harsh-pandhe](https://github.com/harsh-pandhe)
