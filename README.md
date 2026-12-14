# Allstar Bitverse v1.0.0 — Signed Gate Manifest Export

This folder contains **ONLY public, zero-secret artifacts** safe to publish to a public GitHub repository, GitHub Pages, or static CDN.

## Contents
- `gate.json` — Ed25519-signed bootstrap manifest (`api`, `ota`, `ts`, `fallbackNote`, `sig`).
- `README.md` — This verification & client public-key reference.

> **SECURITY NOTICE:** Private signing keys live exclusively inside local `.secrets/gate-ed25519.private.pem` (gitignored) and are NEVER exported here.

## Client Build Public Key Snippet (Ed25519 SPKI)

- Public Key SHA-256: `c0922d10f6837f8b3a8bda52acd1fc1b455adfb3cfa6100d21a633fea87932ef`

```js
// Embed ONLY this public key in client bootstrap verification (safe to ship publicly)
const GATE_ED25519_PUBLIC_KEY_SPKI_B64 = 'MCowBQYDK2VwAyEAHkm9i/e/uF6X1njzQ1HWHuUCQ2IGobp/wTqX6DRyA9A=';
```

```pem
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAHkm9i/e/uF6X1njzQ1HWHuUCQ2IGobp/wTqX6DRyA9A=
-----END PUBLIC KEY-----
```

## Verify Locally

```bash
node tools/Sign-Gate-Manifest.js verify --gate deploy/github-gate-export/gate.json --pub .secrets/gate-ed25519.public.pem
```
