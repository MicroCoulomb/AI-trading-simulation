# Autonomous Multi-Agent Trading Simulator

This project is an MCP-based trading simulation where four AI traders research markets, make trading decisions, execute account actions, and expose their state through a live dashboard.

It demonstrates how to combine the OpenAI Agents SDK with multiple MCP servers, persistent state, and a simple monitoring UI.

## What It Does

- Runs four autonomous trader agents with different investing styles.
- Uses MCP servers for account operations, market data, research, memory, and push notifications.
- Persists balances, holdings, transactions, logs, and cached market snapshots in SQLite.
- Supports both local market lookup and Polygon-backed market data.
- Displays portfolio value, holdings, transactions, and agent logs in a Gradio dashboard.

## Core Components

- `trading_floor.py`: scheduler that runs all traders on a recurring interval.
- `traders.py`: trader agent orchestration, model selection, MCP wiring, and execution loop.
- `accounts_server.py`: MCP server for balances, holdings, trades, and strategy updates.
- `market_server.py`: local MCP market-price server when Polygon MCP is not used.
- `push_server.py`: MCP server for push notifications.
- `accounts.py`: account and transaction domain model.
- `database.py`: SQLite persistence for accounts, logs, and market cache.
- `app.py`: Gradio dashboard for monitoring traders.
- `reset.py`: resets trader accounts and baseline strategies.

## Architecture

```text
Trader Scheduler
  -> Trader Agents
    -> Researcher Agent Tool
      -> MCP fetch server
      -> MCP Brave Search server
      -> MCP memory server
    -> Trader MCP servers
      -> accounts server
      -> push server
      -> market server or Polygon MCP
  -> SQLite persistence
  -> Gradio dashboard
```

## Pipeline

```mermaid
flowchart LR
    A[Scheduler<br/>trading_floor.py] --> B[Create Four<br/>Trader Agents]
    B --> C[Load Strategy and<br/>Account Context]
    C --> D[Create Researcher<br/>Tool]

    D --> E1[Fetch MCP]
    D --> E2[Brave Search MCP]
    D --> E3[Memory MCP]

    E1 --> F[Trader Research<br/>and Decision]
    E2 --> F
    E3 --> F

    F --> G1[Accounts MCP]
    F --> G2[Market MCP<br/>or Polygon MCP]
    F --> G3[Push MCP]

    G1 --> H[Persist State<br/>in SQLite]
    G2 --> H
    G3 --> H

    H --> I[Gradio Dashboard]
    I --> J[Portfolio Value<br/>Holdings<br/>Transactions<br/>Logs]

    classDef orchestration fill:#0f172a,stroke:#38bdf8,color:#e0f2fe,stroke-width:2px;
    classDef research fill:#052e16,stroke:#4ade80,color:#dcfce7,stroke-width:2px;
    classDef decision fill:#4c1d95,stroke:#c084fc,color:#f3e8ff,stroke-width:2px;
    classDef tools fill:#3f1d0b,stroke:#fb923c,color:#ffedd5,stroke-width:2px;
    classDef storage fill:#083344,stroke:#22d3ee,color:#cffafe,stroke-width:2px;
    classDef ui fill:#3b0764,stroke:#f472b6,color:#fce7f3,stroke-width:2px;

    class A,B,C,D orchestration;
    class E1,E2,E3 research;
    class F decision;
    class G1,G2,G3 tools;
    class H storage;
    class I,J ui;
```

## Tech Stack

- OpenAI Agents SDK
- MCP and FastMCP
- AsyncOpenAI
- Gradio
- SQLite
- Polygon API
- Pydantic
- Plotly
- Brave Search

## How To Run

Key points only:

- Use Python 3.12+ and install dependencies with `uv`.
- Work from this `6_mcp/` directory because the scripts use local relative paths.
- Set the required API keys in `.env`; `OPENAI_API_KEY` is the main requirement, while Brave, Polygon, and Pushover are optional depending on the features you want.
- Reset the trader state before a fresh run with `uv run reset.py`.
- Start the trading loop with `uv run trading_floor.py`.
- Start the dashboard with `uv run app.py`.

## Configuration Notes

- `RUN_EVERY_N_MINUTES` controls scheduler frequency.
- `RUN_EVEN_WHEN_MARKET_IS_CLOSED` allows runs outside market hours.
- `USE_MANY_MODELS` switches from a single shared model to one model per trader.
- `POLYGON_API_KEY` and `POLYGON_PLAN` enable Polygon-backed pricing.
- `BRAVE_API_KEY` enables Brave Search in the researcher MCP stack.
- `PUSHOVER_USER` and `PUSHOVER_TOKEN` enable push notifications.

## Data and State

- Account, log, and market data are stored in `accounts.db`.
- Per-trader memory is stored in `memory/`.
- The system is stateful across runs unless you reset it.

## Purpose

This project is a compact example of agent orchestration rather than a production trading system. Its value is in showing how multiple MCP servers, tool-using agents, persistent memory, and a monitoring interface can work together in a single workflow.
