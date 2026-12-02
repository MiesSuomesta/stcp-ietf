# STCP Standards Track finalization

Date: 2026-12-02
Target: individual Internet-Draft draft-paxsudos-stcp-00, intended Standards Track, targeting Proposed Standard.
Baseline RFCXML blob: e58758e5dc67150bcf08024b230100e3ac758633.

This is an engineering review, not IETF approval. Preserve existing implementation and accepted golden artifacts. Historical reviews remain historical.

## Before initial submission

- [ ] Reconcile status language, author contact metadata, date and consensus metadata (do not imply IETF consensus).
- [ ] Verify wire format against pinned current Linux and Zephyr sources, including descriptor flags, lengths, compression metadata, and key exchange.
- [ ] Separate normative requirements from implementation defaults; remove stale timer constants and tick-age descriptions only after source verification.
- [ ] Update implementation evidence with reproducible release identifiers and references.
- [ ] Include relevant normative and informative references; render RFCXML, inspect boilerplate and run submission checks.
- [ ] Explicitly identify unresolved technical limitations rather than claiming conformance.

## Before Proposed Standard readiness

- [ ] Complete normative handshake, duplicate handling, state transitions, close/reset and malformed-frame behavior.
- [ ] Specify UDP datagram boundaries, size limits, fragmentation avoidance, loss recovery and congestion safety. Fixed frame windows and retry pacing alone do not establish congestion control.
- [ ] Resolve security threat model, active MITM exposure, authenticated deployment requirements, key freshness, nonce/counter exhaustion and replay handling. External authentication must actually bind the communicating endpoints; do not imply that unauthenticated key exchange authenticates identity.
- [ ] Specify compression format, negotiation, resource limits and security implications.
- [ ] Verify interoperable behavior and negative cases against pinned implementations.
- [ ] Retain no-IANA-allocation position unless a concrete registry need is established.

## Existing evidence reviewed

- tests/interoperability/linux-zephyr-crypto-kat-2026-11-07.md: reported Linux native KAT 6/6, Zephyr device PSA KAT 7/7, Zephyr Rust KDF host PASS. Not full production-path or independent security validation.
- tests/interoperability/linux-zephyr-ethernet-ben2-2026-11-07.md: reported TCP-carried STCP full duplex at 1 and 5 MiB per direction, matching counters.
- tests/interoperability/linux-zephyr-lte-ben2-2026-11-07.md: reported TCP-carried STCP full duplex at 5 MiB per direction.
- Historical November 1 UDP failures must remain documented. Later release evidence should be added with provenance rather than retroactively changing historical results.

## Immediate next action

Pin the current release source revisions and inspect Linux and Zephyr wire/crypto/session implementations. The current draft still contains historical RTO values, open UDP framing rules and stale statements about KAT availability. No new normative wire behavior is asserted by this review. No new benchmark campaign is required unless a specific conformance gap warrants a targeted test.
