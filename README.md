# Hi, I'm Say Huan

Software engineer in Singapore, 6 years in. By day I work on backend and platform engineering for a consumer VPN service — provisioning, deployment and the internal tooling that keeps a large node fleet shipping safely. By night I build small, complete systems end to end and run them live, mostly around one question: *what breaks under real load, and can I prove the fix with numbers?*

**At work:** Go services (gRPC/REST), MySQL, Redis, ClickHouse, AWS, Docker, Kubernetes, GitLab CI.
**In my own builds:** PostgreSQL first, plus Go, .NET and TypeScript — every project below is deployed and reachable.

**How I build:** daily AI-assisted development (Claude Code, Codex, Gemini), MCP server development, LLM APIs, and RAG over my own documents — with tests, CI and live demos, not screenshots.

## Projects — all live

1. **settle** — a mini payment platform on a double-entry ledger; every payment is a balanced debit/credit pair, verified by recomputation. Go + PostgreSQL. [Live](https://settle.eveningstack.com) · [Repo](https://github.com/TanSayHuan1999/settle)
2. **slotwise** — multi-tenant appointment booking where double-booking is impossible at the database layer (exclusion constraint; a 10-way race test admits exactly one). .NET + PostgreSQL. [Live](https://slotwise.eveningstack.com) · [Repo](https://github.com/TanSayHuan1999/slotwise)
3. **pg-lens-mcp** — a read-only MCP server that lets an AI agent inspect and explain PostgreSQL queries safely. TypeScript, published on npm. [npm](https://www.npmjs.com/package/@sayhuan99/pg-lens-mcp) · [Repo](https://github.com/TanSayHuan1999/pg-lens-mcp)
4. **relayhook** — webhook delivery with retries, exponential backoff, HMAC signing and a dead-letter queue. Go + PostgreSQL. [Live](https://relayhook.eveningstack.com) · [Repo](https://github.com/TanSayHuan1999/relayhook)
5. **modelgate** — a self-hosted, OpenAI-compatible LLM gateway: named routes, provider fallback, per-key rate limits and budgets, a full request/cost ledger. Go + PostgreSQL. [Live](https://modelgate.eveningstack.com) · [Repo](https://github.com/TanSayHuan1999/modelgate)
6. **breakwater** — a session broker that survives a VPN reconnect storm: the naive version admitted 779 clients into a 300-slot node, the hardened one exactly 300, measured. Go + PostgreSQL. [Live](https://breakwater.eveningstack.com) · [Repo](https://github.com/TanSayHuan1999/breakwater)

## Contact

[LinkedIn](https://www.linkedin.com/in/say-huan-675a521b7) or here on GitHub.
