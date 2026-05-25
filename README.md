# mcp-server-template

A production-ready TypeScript template for building a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

> MCP is becoming the standard interface for connecting LLMs to your custom data
> sources, tools, and APIs in 2026. This template gives you a working server
> scaffold with the integration patterns we have shipped across multiple
> production engagements.

## What is MCP?

Model Context Protocol is an open standard (announced by Anthropic in Nov 2024,
now broadly adopted) for letting LLMs interact with external systems via a
typed, declarative interface. Think of it as **the function-calling layer
standardised**: your LLM client can connect to any MCP server and use its tools
without bespoke glue code per integration.

See our glossary entry: [/glossary/mcp](https://ai-native-agency.com/glossary/mcp).

## What's in the box

```
├── src/
│   ├── server.ts              # Main MCP server entry
│   ├── tools/
│   │   ├── document-search.ts # Example: search company docs
│   │   ├── case-lookup.ts     # Example: lookup case by ID
│   │   └── audit-log.ts       # Example: write to audit log
│   ├── resources/
│   │   ├── policy.ts          # Example: expose policy documents
│   │   └── glossary.ts        # Example: expose internal glossary
│   ├── prompts/
│   │   └── intake-classifier.ts  # Example reusable prompt
│   └── lib/
│       ├── auth.ts            # IAM hooks
│       ├── audit.ts           # Audit log helpers
│       └── rate-limit.ts      # Per-tool rate limiting
├── tests/
├── examples/
│   └── claude-desktop-config.json  # How to connect from Claude Desktop
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DEPLOYMENT.md
│   └── SECURITY.md
└── package.json
```

## Quick start

```bash
npx create-mcp-server my-server --template ai-native-agency/mcp-server-template
cd my-server
npm install
npm run dev
```

In Claude Desktop, add to your config:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["/absolute/path/to/my-server/dist/server.js"]
    }
  }
}
```

Restart Claude Desktop. The new tools, resources, and prompts will appear in
Claude's tool palette.

## Built-in patterns

### 1. Tools with typed arguments

```typescript
server.tool(
  "document-search",
  {
    query: z.string().describe("Search query in natural language"),
    limit: z.number().int().min(1).max(50).default(10),
  },
  async ({ query, limit }) => {
    // Implementation
    return { documents: [...] };
  },
);
```

### 2. Resources exposed by URI

```typescript
server.resource(
  "policy://*",
  async (uri) => {
    const policyId = uri.replace("policy://", "");
    const policy = await loadPolicy(policyId);
    return { contents: [{ uri, text: policy.text }] };
  },
);
```

### 3. Pre-built prompts

```typescript
server.prompt(
  "intake-classifier",
  { input: z.string() },
  ({ input }) => ({
    messages: [
      { role: "system", content: "You are an intake classifier..." },
      { role: "user", content: input },
    ],
  }),
);
```

### 4. Audit log integration

Every tool call, resource read, and prompt invocation is logged to your audit
sink (configurable: stdout, file, HTTP POST, etc.).

### 5. IAM hooks

`src/lib/auth.ts` exposes hooks for OAuth, JWT, or custom auth. Wire to your
IdP via the included integration patterns.

## Production checklist

Before deploying to production, verify:

- [ ] All tools have typed inputs (Zod schemas)
- [ ] All resources have authentication
- [ ] Audit log is enabled and writing to a durable sink
- [ ] Rate limiting is configured per tool
- [ ] Sensitive data (PII, PHI) has explicit redaction at the response layer
- [ ] Error responses don't leak internal details
- [ ] The MCP server is deployed in a VPC or private network
- [ ] You have a runbook for adding new tools without breaking clients

## Why we open-sourced this

We have shipped MCP servers for clients across healthcare, finance, and SaaS.
The patterns above (typed tools, audit logging, IAM hooks, rate limiting) are
the difference between a demo MCP server and one your security team will
approve in production.

## Related resources

- [Model Context Protocol official spec](https://modelcontextprotocol.io)
- [Our glossary entry on MCP](https://ai-native-agency.com/glossary/mcp)
- [AI Workflow ROI Calculator](https://ai-native-agency.com/tools/ai-workflow-roi-calculator)
- [Money pages: how we ship AI workflows](https://ai-native-agency.com/portfolio)

## License

Apache 2.0.

## Contributing

PRs welcome. For substantial changes, open an issue first.

## Maintainers

[AI-Native Agency](https://ai-native-agency.com) — book a Discovery call at
[/for-us-companies](https://ai-native-agency.com/for-us-companies#contact).
