# RealHandles

Portable identity verification. Prove which accounts are really yours, using a
key you hold, in a format anyone can check without asking us.

## The idea

A RealHandles profile is a **signed manifest**: the list of accounts you have
proven you control, signed by an Ed25519 key that never leaves your browser.
Verification asks one question, "is this signed by the key I already trust?", so
it keeps working even when RealHandles is offline, and a lapsed domain or a
stolen login can never move an identity.

- **The key is the identity.** Not a login, not a domain, not our database.
- **The history is append-only.** Every version is hash-linked to the one before
  it and committed to the Bitcoin blockchain via OpenTimestamps, so nobody can
  rewrite or backdate it. That includes us.
- **Keys can change hands safely.** Rotate to a new key, or recover from a lost
  one, and anyone who trusted the old key can follow the handoff
  cryptographically rather than taking our word for it.

## Open by design

You should not have to trust RealHandles to check a RealHandles proof. The wire
format is a public spec with conformance vectors, and the reference verifier on
npm is the exact code RealHandles runs.

| Repo | What it is |
| --- | --- |
| [spec](https://github.com/realhandles/spec) | The protocol: `SPEC.md`, JSON Schema, and conformance vectors |
| [verify](https://github.com/realhandles/verify) | The reference verifier, published as `@realhandles/verify` |
| [mcp](https://github.com/realhandles/mcp) | An MCP server for looking up and verifying identities |

Written documentation, including how to verify an account, anchor an identity
somewhere you control, and read a signed history, lives at
[docs.realhandles.com](https://docs.realhandles.com).

```bash
npm install @realhandles/verify
```

```ts
import { verifySignedManifest } from '@realhandles/verify';

const file = await fetch('https://realhandles.com/david/realhandles.json').then((r) => r.json());
const { valid, keyId, manifest } = await verifySignedManifest(file);
```

To check an identity's whole history, including any key changes along the way,
pass the entries from `/<handle>/realhandles-chain.json` to `verifyChain` with
the key you pinned the first time you saw them.

## Talk to us

Questions, protocol proposals, and bug reports are welcome in
[Discussions](https://github.com/orgs/realhandles/discussions).

[realhandles.com](https://realhandles.com) to use it, [the docs](https://docs.realhandles.com) to
learn how it works, and [the protocol in full](https://realhandles.com/spec) to implement against
it.
