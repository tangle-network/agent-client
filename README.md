# @tangle-network/agent-client

Consumer SDK for calling agent endpoints published through [`@tangle-network/agent-gateway`](https://github.com/tangle-network/agent-gateway). OpenAI-compatible chat shape, supports API key, x402 SpendAuth, and MPP credential authentication.

## Install

```bash
npm install @tangle-network/agent-client
```

## Ask one question

Use the app origin, its OpenAI base URL or the Gateway address. For example, `https://disco.tangle.tools`, `https://disco.tangle.tools/v1` and `https://disco.tangle.tools/v1/agents/disco` all reach the [Disco director](https://disco.tangle.tools/agent-api.md).

```ts
import { AgentClient } from '@tangle-network/agent-client'

const disco = new AgentClient('https://disco.tangle.tools')
const turn = await disco.ask('disco', 'Draft a plan for review.', {
  apiKey: process.env.DISCO_API_KEY,
})
if (turn.state === 'succeeded') console.log(turn.content, turn.approvals)
if (turn.url) console.log(turn.state, turn.url)
```

Keep the returned `threadId` to continue a conversation. A `working` or `input-required` turn is already saved. Open its link or read it through the app’s operator API. A complete answer may include actions waiting for approval.

Each POST gets an idempotency key. By default the client sends a message once. For an endpoint that deduplicates turns, pass the same UUID as `turnId` to retry that exact message. A server response with `x-should-retry: false` ends retries. After a network error, check `AgentClientError.requestedTurnId` before sending again.

## Chat and streaming

`chat` returns a string. It reads a stream by default. Pass `stream: false` to request a single JSON completion. Check for `pricing` and `hosting` before reading those fields from discovery. An agent app may omit them.

```ts
import { AgentClient } from '@tangle-network/agent-client'

const client = new AgentClient('https://gtm.tangle.tools')

// Discover agent metadata (no auth)
const info = await client.discover('my-agent')

// Chat (API key)
const response = await client.chat('my-agent',
  [{ role: 'user', content: 'Hello' }],
  { apiKey: 'ak_...' }
)

// Chat (streaming)
for await (const chunk of client.chatStream('my-agent', messages, { apiKey: 'ak_...' })) {
  process.stdout.write(chunk.content ?? '')
}

// Chat (x402 SpendAuth — no account needed)
const response = await client.chat('my-agent', messages, {
  x402Signature: signedSpendAuthJson,
})
```

## When to use this vs `@tangle-network/tcloud`

- Use **`tcloud`** to call Tangle platform services (router.tangle.tools — 671+ models, sandbox, browser, evals).
- Use **`agent-client`** to call a specific published agent app at its own URL (gtm.tangle.tools, taxes.tangle.tools, etc.).

## Related

- [`@tangle-network/agent-gateway`](https://github.com/tangle-network/agent-gateway) — server middleware this SDK talks to
- [`@tangle-network/tcloud`](https://github.com/tangle-network/tcloud) — consumer SDK for Tangle platform services

## License

MIT
