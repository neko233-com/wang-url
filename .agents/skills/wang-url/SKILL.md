---
name: wang-url
description: "Parse and encode URL components and deterministic query pairs."
---

<!-- wang-library-agent-skill:v1 -->
# wang-url

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-url`, manifest version `0.2.0`, entry `src/UrlCodec.wang`.
- Source revision: `a9445b473b334a8767d14402e585558972fd114e` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/UrlCodec.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `UrlCodec = { git = "https://github.com/neko233-com/wang-url", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import UrlCodec;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `Stringify`, `PercentEncode`, `PercentDecode`, `QueryPairs`, `Resolve`

- Separate structure from percent decoding; use QueryPairs when duplicate/order matters and explicit base resolution for relative URLs.

## Boundaries

- Parsing is not authorization or SSRF defense. Never treat arbitrary resolved destinations as trusted endpoints.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Url.test.wang`.
- Example from repo root: `wang test tests/Url.test.wang --strict -j 1` and `wang test tests/Url.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

0.2 canonical `UrlCodec`: stock Uri checked parser supports HTTP(S)/WS(S), relative paths and scheme-relative references, printable URI syntax, bounded 65536 characters. Userinfo is retained only as validated raw text (not authorization); no network/DNS, IDNA, arbitrary schemes, path security or SSRF guarantee. Url adds Code/PortText/HasQuery/HasFragment preserving explicit :0 and empty delimiters. PercentDecodeChecked uses form semantics (+ to space) and exact UTF-8, QueryPairsChecked preserves duplicates/order with max1024 pairs; legacy convenience returns empty on failure, use checked APIs distinguish emptiness. Resolve uses exact URI dot-segment resolution, not filesystem authorization; malformed input returns empty. Stock Mac f8303 strict ownership and ten primary tests, no native claim. Use exact reviewed main lock.
