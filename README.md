# Stock Market Trading Engine

This project is a high-performance stock market trading engine written in Rust. It is designed to efficiently match buy and sell orders, simulating a real-world order book and matching engine for financial markets.

## Features

- Fast and efficient order matching engine
- Modular code structure for easy extension
- Written in Rust for safety and performance
- Simulates a real-world stock market order book

## Project Structure

```
stock-market/
├── app.py                  # (Optional) Python integration or utilities
├── README.md               # Project documentation
└── Rust-Trading-Engine/    # Main Rust trading engine
	 ├── Cargo.toml          # Rust project manifest
	 ├── src/
	 │   ├── main.rs         # Entry point for the Rust application
	 │   └── matching_engine/
	 │       ├── engine.rs   # Core matching engine logic
	 │       ├── orderbook.rs # Order book implementation
	 │       └── mod.rs      # Module declarations
	 └── target/             # Build output (auto-generated)
```

## Getting Started

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (latest stable recommended)
- (Optional) Python 3.x if using `app.py`

### Build and Run (Rust Engine)

1. Navigate to the Rust engine directory:
	```sh
	cd Rust-Trading-Engine
	```
2. Build the project:
	```sh
	cargo build --release
	```
3. Run the engine:
	```sh
	cargo run --release
	```

### Python Integration

If `app.py` is used for integration, utilities, or scripting, ensure you have Python 3.x installed. You may need to install additional dependencies as required by your use case.

## Code Overview

- `main.rs`: Entry point, sets up and runs the trading engine.
- `matching_engine/engine.rs`: Core logic for matching buy and sell orders.
- `matching_engine/orderbook.rs`: Data structures and logic for managing the order book.
- `matching_engine/mod.rs`: Module declarations for the matching engine.

## Contributing

Contributions are welcome! Please open issues or submit pull requests for improvements or bug fixes.

## License

This project is licensed under the MIT License. 📄 See the [LICENSE](LICENSE) file for more details.

---

*Last updated: September 30, 2025*
