# Codex quick start: Firefox browser wallet

## Start with Codex

Open this repository as the Codex workspace and ask Codex to read `AGENTS.md` (if present), `README.md`, and this guide. Tell it your operating system, target network, and whether you want a local preview or a hosted instance. Let it inspect the current branch, available tools, and configuration before it changes anything. Ask it to report the commands it ran and the observed result.

## Credentials

Give Codex **paths and variable names**, never secret values in a prompt. Put API keys, RPC cookies, OAuth credentials, wallet material, and SSH keys in ignored local files or restricted host secret storage. If a service needs a secret, mount a read-only file from outside the Docker build context. Keep server-side secrets out of Git, image layers, build arguments, and container environment variables. Client API keys embedded in browser or mobile builds can be extracted by users; use only keys intended for public clients. Public payout and receiving addresses are configuration, not private keys. Have Codex check tracked and staged files for secrets before any commit or push.

## Install and verify

Node.js 22+; `npm ci`, `npm run build`, `npm test`. Read `README.md` for temporary extension loading. Rebuilding the WASM engine also needs Rust 1.99 and a WASM-capable clang.

## Configuration for this repository

No API key is needed for the extension build. The optional gateway uses a Zebra RPC cookie file path. Keep wallet backups and keys private.

## Launch and monitor

Use the `gateway` package script only after configuring a synced loopback Zebra RPC and the expected network. Verify gateway status and genesis. Use the browser extension workflow in `README.md`; this is not a hosted node.

## Prompt to give Codex

> Build and test the Firefox wallet, explain the local extension load steps, and verify its configured gateway status without reading wallet secrets.

Ask Codex to state the target repository, branch, network, and proposed changes before any push or hosted deployment. For production, have it follow the repository’s release runbook and verify the running instance after the change.
