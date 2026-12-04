# FinTrade

FinTrade is a stock-trading simulator with a Python desktop client, a Java TCP server, and a MySQL database. The server supports account registration and login, stock listings, trading accounts, limit orders, positions, and trade settlement. It seeds a small set of sample stocks when the database is empty. It is a learning/simulation project and does not connect to a real exchange or market-price feed.

## Architecture

```mermaid
flowchart LR
    GUI[Python Tkinter client]
    TCP[TCP connection<br/>newline-delimited JSON]
    ROUTER[Java TCP server<br/>client handler and request router]
    AUTH[Authentication]
    DOMAIN[Stocks · accounts<br/>orders · positions]
    QUEUE[Incoming order queue]
    ENGINE[Matching engine<br/>one background thread]
    SETTLE[Trade settlement]
    DB[(MySQL<br/>Hibernate / JPA)]

    GUI --> TCP --> ROUTER
    ROUTER --> AUTH
    ROUTER --> DOMAIN
    DOMAIN --> DB
    DOMAIN -->|accepted orders| QUEUE --> ENGINE --> SETTLE --> DB
```

Each TCP connection has a server-side session. The client sends one JSON object per line and receives one JSON response per line. The router dispatches requests to feature handlers; services apply business rules and repositories persist entities through JPA/Hibernate. Passwords are hashed with BCrypt.

### Order and settlement flow

```mermaid
sequenceDiagram
    participant C as Python client
    participant S as TCP server / order service
    participant D as MySQL
    participant Q as Incoming order queue
    participant M as Matching engine
    participant T as Settlement service

    C->>S: PLACE_ORDER (JSON line)
    S->>D: Validate account, stock, funds and shares, then save order
    S-->>C: Order response
    S->>Q: Enqueue accepted order
    Q->>M: Deliver order
    M->>M: Match compatible buy/sell orders for the stock
    M->>T: Matched quantity and execution price
    T->>D: Update balances, positions and order fills, then record trade
```

Orders are saved before being queued. The matching engine processes incoming orders asynchronously; an accepted order can remain open until a compatible opposite order arrives. Active orders are restored to the engine on server startup.

## Repository layout

```text
.
├── compose.yaml                 # MySQL and Java server
├── .env.example                 # Local Compose settings template
├── trading-server/
│   ├── Dockerfile
│   └── src/main/java/ro/scribemed/
│       ├── network/              # TCP server, sessions, JSON routing
│       ├── authentification/     # Registration, login, password hashing
│       ├── stock/                # Stock domain, service, repository, handler
│       ├── tradingAccount/       # Cash account operations
│       ├── order/                # Order validation and lifecycle
│       ├── position/             # Holdings and position queries
│       ├── trade/                # Trade records and settlement
│       └── shared/persistence/   # JPA, queue, order books, matching engine
└── python-client/
    ├── main.py
    └── fintrade_client/
        ├── views/                # Tkinter screens and widgets
        ├── services/             # UI-facing operations
        └── network/              # TCP JSON client
```

## Run locally with Docker Compose

Requirements: Docker with the Compose plugin, and (for the desktop client) Python 3 with Tkinter. On macOS, the included launcher expects Homebrew Python 3.14 and its Tk binding.

1. Copy `.env.example` to `.env` and set database and root passwords. `.env` is local configuration; do not commit real credentials.

   ```bash
   cp .env.example .env
   ```

2. From the repository root, build and start MySQL and the Java server:

   ```bash
   docker compose up --build
   ```

   Compose waits for the database health check before starting the server. MySQL data is kept in the `fintrade-db` Docker volume. The server listens on TCP port `9090`.

3. In a separate terminal, launch the desktop client:

   ```bash
   bash python-client/run.sh
   ```

   The client connects to `127.0.0.1:9090` by default. To point it elsewhere, set `FINTRADE_SERVER_HOST` and/or `FINTRADE_SERVER_PORT` for the client process.

Stop the containers with `Ctrl+C`. To run the server without Compose, set `FINTRADE_DB_USER` and `FINTRADE_DB_PASSWORD`; optionally set `FINTRADE_DB_HOST`, `FINTRADE_DB_PORT`, `FINTRADE_DB_NAME`, and `FINTRADE_TCP_PORT` (default `9090`), then build/run the Maven project in `trading-server/` with Java 21.

## Request protocol

Requests are UTF-8 JSON lines with a `type`, optional correlation `requestId`, and a `payload` object. Responses include the same `requestId`, a `status` (`OK` or `ERROR`), and either `data` or an `error`. Available request types in the server router:

| Type | Purpose |
| --- | --- |
| `PING` | Check server connectivity |
| `REGISTER` | Create a user and trading account |
| `LOGIN` | Authenticate the current TCP session |
| `LIST_STOCKS` | List available stocks |
| `GET_ACCOUNT` | Read the authenticated user's account |
| `PLACE_ORDER` | Submit a buy or sell limit order |
| `LIST_MY_ORDERS` | List the user's orders |
| `GET_MY_POSITIONS` | List the user's positions |

Authenticated operations use the session established by `LOGIN`; keep using the same TCP connection for those requests. The Python client and server both use newline framing and UTF-8 JSON.

## Notes

- Hibernate updates the schema at startup (`hibernate.hbm2ddl.auto=update`).
- The sample stock prices are initial simulator values, not live quotes.
- The Python client README contains additional client-specific details.
