# Cyber-Guardian patches to pi-subagents

Internal fork of [`nicobailon/pi-subagents`](https://github.com/nicobailon/pi-subagents) **v0.30.0**.
Pinned by git tag in the `pi-cg` roster (`git:github.com/Cyber-Guardian/pi-subagents@v0.30.0-cg.1`).

## Behavioral changes vs upstream 0.30.0

1. **Remove `ChainItem` `if`/`then`/`else`/`not` `allOf` conditionals for provider compatibility.**
   `src/extension/schemas.ts` `ChainItem` no longer carries the `allOf` block that guarded the
   expand↔collect↔parallel relationship with `if`/`then`/`else` and `not` keywords. Some
   tool-calling backends reject these keywords entirely — notably **Fireworks kimi**
   (`accounts/fireworks/routers/kimi-k2p6-turbo` and all kimi routers) return
   `400 {"error":{"type":"invalid_request_error","message":"JSON Schema not supported: ..."}}`
   and refuse to load the whole `subagent` tool. The runtime already validates the
   expand/collect/parallel relationship during chain execution, so the declarative guards are
   redundant. Upstream fixed the sibling `AcceptanceOverride` bare-`required` issue in 0.28.0
   (same kimi class); this patch closes the remaining chain-schema gap.

This patch is **inert on providers that accept full JSON Schema 2020-12** (Anthropic, OpenAI):
removing validation-only conditionals does not change the accepted input set, only the rejected
edge cases — which the runtime already catches. Rebase on upstream is safe as long as the
`ChainItem` `allOf` does not return; if upstream removes it too, this fork patch becomes a
no-op and the fork can retire in favor of the `npm:` upstream pin.
