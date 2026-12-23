![PhamHoaiPhuc · Software Engineer](banner.svg)

I'm **Pham Hoai Phuc**. I build AI tools for developers and full-stack software for businesses. I'm open to **Software Engineer** and **Applied AI Engineer** roles.

**Program language** · TypeScript, C#, Python<br>
**Framework** · Nest.js, Next.js, ASP.NET Core, Angular, LangChain, StrandsAgent<br>
**Database** · PostgreSQL, MySQL, MongoDB<br>
**Certification** · AWS Certified Solutions Architect – Associate (SAA-CO3)<br>
**Email** · [phuc.ph24012004@gmail.com](mailto:phuc.ph24012004@gmail.com)

## Selected projects

### [Cube](https://github.com/cube-harness/cube) · AI coding agent for the terminal

Cube helps developers explore an unfamiliar codebase, make changes, run tests, and review diffs in one terminal session. Developers choose the model and decide which actions need approval.

- **Coding workflow** · Inspect files, apply targeted edits, run background commands, and follow live logs. Delegate tasks to subagents in separate Git worktrees to keep changes isolated.
- **Models and tools** · Switch between hosted models and local models through Ollama or LM Studio. Extend the agent with project instructions, reusable skills, and MCP tools.
- **Session memory** · Resume or branch conversations, compact long histories, and retrieve project knowledge across sessions.

**Built with** TypeScript, Node.js, Mastra, and SQLite.<br>
[Watch the demo](https://github.com/cube-harness/cube/blob/main/docs/assets/cube.gif) · [Documentation](https://github.com/cube-harness/cube/blob/main/docs/index.md) · [Website](https://cube-agent.pages.dev/)

### [Tessar](https://github.com/tessar-ai/tessar) · Framework and SDK for AI agents

Tessar gives developers a TypeScript runtime for building command-line agents and embedding them in applications. A small core manages execution and conversation state. Plugins add model providers, storage, tools, and tracing.

- **Agent runtime** · Stream responses, call tools with typed inputs, and manage concurrent conversations with separate histories. Checkpoints let agents pause for approval and resume after a restart.
- **Workflows and retrieval** · Run multi-step workflows with parallel branches and persistent state. Build retrieval-augmented generation (RAG) pipelines with document chunking, embeddings, and vector search.
- **Application integration** · Expose agents through an HTTP server, stream events to clients, and trace model calls, tool execution, and retries with OpenTelemetry.

**Built with** TypeScript, Node.js, and Zod. Supports libSQL, PostgreSQL, and MongoDB.<br>
[Developer guide](https://github.com/tessar-ai/tessar/blob/main/examples/guide/README.md) · [SDK packages](https://github.com/tessar-ai/tessar/tree/main/packages) · [Plugins](https://github.com/tessar-ai/tessar/tree/main/plugins)

### [SupplyCoreERP](https://github.com/hphuc-04/SupplyCoreERP) · Pharmaceutical ERP with a built-in AI assistant

SupplyCoreERP brings purchasing, warehouse operations, and sales into one application. Staff can ask the built-in AI assistant questions like “Which warehouses are running low on this medicine?” and use the results to plan purchases.

- **Procurement** · Manage suppliers, purchase requisitions, orders, and returns alongside a medicine catalog with active ingredients, dosage forms, and manufacturers.
- **Inventory and sales** · Track stock balances and movements across warehouses, manage product batches, and process sales orders and recalls.
- **AI assistant** · The chat interface connects to ERP data through a TypeScript MCP server. It compares stock across warehouses, asks for missing details, and lets users approve or reject proposed tool calls.
- **Purchase planning** · The assistant can generate monthly purchase plans from sales history, available stock, incoming orders, and supplier lead times.

**Built with** C#, ASP.NET Core, ABP Framework, Angular, PostgreSQL, and Docker.<br>
[Backend architecture](https://github.com/hphuc-04/SupplyCoreERP/blob/main/src/README.md) · [AI assistant](https://github.com/hphuc-04/SupplyCoreERP/blob/main/src/SupplyCoreERP.Application/Agent/AgentAppService.cs) · [MCP tools](https://github.com/hphuc-04/SupplyCoreERP/tree/main/mcp-server/src/tools)
