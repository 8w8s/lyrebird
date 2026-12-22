```
    __                __    _          __
   / /_  __________  / /_  (_)________/ /
  / / / / / ___/ _ \/ __ \/ / ___/ __  / 
 / / /_/ / /  /  __/ /_/ / / /  / /_/ /  
/_/\__, /_/   \___/_.___/_/_/   \__,_/   
  /____/                                 
```

# lyrebird

Lyrebird teaches rustls to speak with a real browser's voice.

Stock rustls handshakes have a recognizable fingerprint: no GREASE, shuffled extension order, no X25519MLKEM768 key share, no ALPS, no compress_certificate, and native cipher and signature ordering. Fingerprinting sites gate on these tells, and DuckDuckGo refuses the stock shape outright. Parity comes from patching rustls itself, tell by tell.

## Done means

A profile reproduces the captured browser handshake byte for byte: GREASE bookends, extension set and order, ALPS, compress_certificate, MLKEM key share, cipher and signature orders, and the h2 SETTINGS, WINDOW_UPDATE and priority shape. JA4 against tls.peet.ws is the CI tripwire. The pinned captures are the strong gate.

## Approach

- Vendored rustls v/0.23.46 with small documented patches in `patches/`, applied by `tools/apply-rustls.sh`. Optional tells are data, not hardcoded.
- Profile data lives in patched rustls as `rustls::client::browser_profiles` (patch `0003`). The probe and embedding engines read one frozen copy.
- Profiles are data and never default. Downstream selects one through epoxy's `EpoxyIdentity`.
- CI applies patches with `patch --fuzz=0`, runs capture byte tests and probe tests, checks native and wasm32 builds, and runs the live JA4 tripwire.

## Checks

```bash
sh tools/apply-rustls.sh
rustup target add wasm32-unknown-unknown
(cd tools/capture && python3 -m unittest discover -p 'test_*.py' -v)
(cd crates/handshake-probe && cargo test)
(cd crates/wasm-baseline && cargo check --target wasm32-unknown-unknown)
```

## Status

Brave (Chromium 158) and Firefox 160 profiles are shipped and live-verified against tls.peet.ws.

- Extension set/order and signature list match the captured browsers. Current JA4 tails: Brave `9682305a41b3`, Firefox `d7d6985f8b1a`.
- h2 shape is 1:1, priority frames included:
  - Brave: `1:65536;2:0;4:6291456;6:262144|15663105|0|m,a,s,p` (`52d84b11737d980aef856699f885ca86`)
  - Firefox: `1:65536;2:0;4:131072;5:16384|12517377|0|m,p,a,s` (`6ea73faa8fc5aac76bded7bd238f6433`)
- The deployed embedding engine reproduced both h2 hashes on 2026-11-27. A fresh plain-Chrome capture that day matched the shipped Brave-derived statics.
- The epoxy seam is live. `EpoxyIdentity` shapes real handshakes, with nightly live-parity checks.
- The epoxy fork's `aws-wasm` branch carries the aws-lc path, browser-verified for Chromium with X25519MLKEM768 first and all 11 captured Brave signature schemes.

## Known constraints

- BoringSSL does not build to wasm32. Byte parity comes from patched rustls.
- With ring, the wasm path offers 9 of the 15 captured ciphers and a signature subset. aws-lc restores ML-KEM and all 11 captured signatures, but the two ECDHE-CBC suites and four static-RSA suites remain unavailable.
- ALPS (0x44cd), CertificateEntry SCT lists (0x0012) and Delegated Credentials (0x0022) stay in the capture-truth order lists but are not emitted. Real servers reject them when rustls cannot answer.
- GREASE values vary per connection by design (RFC 8701).
- rustls is Apache-2.0 OR MIT OR ISC. epoxy-tls is AGPL-3.0-only, so a combined wasm bundle inherits AGPL. This repo distributes rustls patches only.
- The parity ledger in `tools/capture/test_clienthello.py` freezes the remaining gaps. Issue history: [#4](../../issues/4), [#5](../../issues/5), [#6](../../issues/6).

## Related

- [MercuryWorkshop/epoxy-tls](https://github.com/MercuryWorkshop/epoxy-tls): upstream epoxy, the wasm TLS transport these profiles are shaped for.
- [8w8s/epoxy-tls](https://github.com/8w8s/epoxy-tls): our fork carrying the active `EpoxyIdentity` seam.
