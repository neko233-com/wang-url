# wang-url

English | [简体中文](README-CN.md)

URL parsing/stringify, percent encoding/decoding (UTF-8), sorted query string utilities and relative path resolution.

- 2026-12-19: expanded surface, VM/native regression green.

0.2 canonical `UrlCodec`: stock Uri checked parser supports HTTP(S)/WS(S), relative paths and scheme-relative references, printable URI syntax, bounded 65536 characters. Userinfo is retained only as validated raw text (not authorization); no network/DNS, IDNA, arbitrary schemes, path security or SSRF guarantee. Url adds Code/PortText/HasQuery/HasFragment preserving explicit :0 and empty delimiters. PercentDecodeChecked uses form semantics (+ to space) and exact UTF-8, QueryPairsChecked preserves duplicates/order with max1024 pairs; legacy convenience returns empty on failure, use checked APIs distinguish emptiness. Resolve uses exact URI dot-segment resolution, not filesystem authorization; malformed input returns empty. Stock Mac f8303 strict ownership and ten primary tests, no native claim. Use exact reviewed main lock.
