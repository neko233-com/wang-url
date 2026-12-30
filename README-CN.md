# wang-url

[English](README.md) | 简体中文

URL 解析/序列化、百分号编码/解码（UTF-8）、排序查询串工具和相对路径解析。

- 2026-12-19：扩展 API 面，VM/native 回归通过。

0.2 canonical `UrlCodec`: stock Uri checked parser supports HTTP(S)/WS(S), relative paths and scheme-relative references, printable URI syntax, bounded 65536 characters. Userinfo is retained only as validated raw text (not authorization); no network/DNS, IDNA, arbitrary schemes, path security or SSRF guarantee. Url adds Code/PortText/HasQuery/HasFragment preserving explicit :0 and empty delimiters. PercentDecodeChecked uses form semantics (+ to space) and exact UTF-8, QueryPairsChecked preserves duplicates/order with max1024 pairs; legacy convenience returns empty on failure, use checked APIs distinguish emptiness. Resolve uses exact URI dot-segment resolution, not filesystem authorization; malformed input returns empty. Stock Mac f8303 strict ownership and ten primary tests, no native claim. Use exact reviewed main lock.
