# Project Showcase

Autonomous multi-agent trading simulation built around the Model Context Protocol (MCP), where trader agents research markets, execute equity trades, persist account state, and surface results through a live monitoring dashboard.

- Simulates four distinct AI traders with different investment styles, each running as an autonomous agent that can research, decide, and trade against its own portfolio. This makes the project a concrete example of agent orchestration beyond a single assistant workflow.
- Uses MCP servers for account operations, market data, push notifications, web research, and memory, showing how tools and resources can be composed into a modular agent system. The architecture is simple but demonstrates real multi-server coordination with clear separation of concerns.
- Persists balances, holdings, transactions, logs, and cached market snapshots in SQLite, giving each trader stateful behavior over time instead of one-off outputs. That makes the simulation suitable for portfolio tracking, repeated experimentation, and agent evaluation.
- Supports both local market lookup and Polygon-backed market data, with the trader prompts adapting to available data quality. This keeps the system usable in different environments while still reflecting realistic trading constraints.
- Includes tracing and live dashboarding with logs, portfolio value charts, holdings, and transaction history in Gradio. The interface turns agent behavior into something inspectable, which is useful for demos, debugging, and explaining autonomous decision flows.

Tech stack: OpenAI Agents SDK, MCP, FastMCP, AsyncOpenAI, Gradio, SQLite, Polygon API, Pydantic, Plotly, Brave Search

# Project Card

Multi-agent autonomous trading simulator that combines MCP-powered tools, persistent portfolio state, and a live dashboard to demonstrate real agent orchestration in finance.

- Four AI traders operate with distinct strategies and shared supporting infrastructure.
- MCP servers handle trading actions, market lookup, web research, memory, and notifications.
- Gradio and SQLite make portfolio behavior persistent, trackable, and easy to inspect in real time.

Main tech stack: OpenAI Agents SDK, MCP, FastMCP, Gradio, SQLite
