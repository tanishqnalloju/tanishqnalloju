Member of Technical Staff at Moative, where I build LLM pipelines for healthcare billing.

I build tooling that keeps coding agents on a written spec until the change is verified. I also build small data desks that turn public economic data into answers you can check.

## Open source

| Project | What it does | Built with |
|---|---|---|
| [gbx](https://github.com/tanishqnalloju/gbx) | Rust CLI that drives Codex, Claude Code, and Grok as coding-agent backends over the Agent Client Protocol. YAML harnesses define the agent loop, modes set what the agent may do, and typed System One questions gate routing, tool use, and completion. | Rust, Tokio, ACP over stdio JSON-RPC |
| [tstack](https://github.com/tanishqnalloju/tstack) | Thirteen Agent Skills for multi-step agent tasks. Specs, plans, and progress live in project files, so a fresh session can continue without the chat history. The agent stops for your approval on the spec and again before it pushes, opens a PR, or deploys. | Markdown, Agent Skills format |
| [typesafe-rust-sdk](https://github.com/tanishqnalloju/typesafe-rust-sdk) | Unofficial async Rust client for TypeSafe AI System One. It sends typed `noul`, `choice`, and `score` questions and returns structured answers. It retries `429` and `529` responses with exponential backoff and never logs the API key. | Rust, Tokio, reqwest |

## Live desks

The source for these desks is private. Each link opens the running app.

| Desk | What it answers | Data and runtime |
|---|---|---|
| [fx-analysis](https://fx-analysis.tanishqnalloju.com) | How strong the rupee is in real terms | Cloudflare Workers and KV |
| [kingindex](https://kingindex.tanishqnalloju.com) | How a household income compares with national medians | World Bank PPP and PIP data |
| [ppp-calculator](https://ppp.tanishqnalloju.com) | What a salary is worth in another country after adjusting for purchasing power | World Bank consumption PPP data |

[tanishqnalloju.com](https://tanishqnalloju.com)
