# C++ Exchange Order-Book Simulator

Console-based cryptocurrency exchange simulator written in C++, built around an object-oriented design (`OrderBook`, `OrderBookEntry`, `CSVReader`, `Wallet`, and `MerkelMain`).

> **Scope note:** This is an educational OOP exchange simulator backed by historical CSV replay (`20200317.csv`), not a low-latency production matching engine.

## Architecture

| File | Responsibility |
| :--- | :--- |
| `main.cpp` | Application entrypoint. |
| `MerkelMain.h / .cpp` | Interactive CLI loop, menu handling, and timeframe stepping. |
| `OrderBook.h / .cpp` | Historical CSV order storage, filtering, statistics, and basic matching. |
| `OrderBookEntry.h / .cpp` | Order representation (`price`, `amount`, `timestamp`, `product`, `orderType`). |
| `CSVReader.h / .cpp` | Tokenization and parsing of order-book CSV snapshots. |
| `Wallet.h / .cpp` | User currency balances and order affordability checks. |

## Build & Run

```bash
git clone https://github.com/prblmsolvrx/cpp-trading-system.git
cd cpp-trading-system
g++ -std=c++17 -O2 -Wall -Wextra main.cpp MerkelMain.cpp OrderBook.cpp OrderBookEntry.cpp CSVReader.cpp Wallet.cpp -o exchange_sim
./exchange_sim
```

*(Ensure `20200317.csv` is in the working directory when launching.)*

## Planned Engineering Upgrades

- Add `CMakeLists.txt`, remove committed `.DS_Store`, and add an MIT `LICENSE`.
- Add unit tests (`GoogleTest` or `Catch2`) covering `CSVReader`, `OrderBook`, and `Wallet` edge cases.
- Upgrade into a modern C++20 price-time priority limit order book (`std::map` / flat arena price levels) with `Google Benchmark` throughput and p50/p99 latency measurements.
- Add GitHub Actions CI building and testing under `-Wall -Wextra -Werror` and AddressSanitizer/UBSan.
