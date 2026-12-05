# Silent Downgrades in Post-Quantum Hybrid Cryptography

**An Exploratory Survey of the Integration Layer**

Corrected research note · Version 1.3 · December 2026

Author: Rachid Marcil ([@gsmarcil](https://github.com/gsmarcil))

## Paper

- [hybrid-pqc-downgrade-v1.3.pdf](hybrid-pqc-downgrade-v1.3.pdf) — the full survey (version 1.3, December 2026)

## Summary

This paper examines integration and negotiation failures that may arise when a
post-quantum key-establishment mechanism is combined with a traditional one.
It covers ten case studies: handshake tests, reviews of secret composition,
and development code, historical fixes, or a code path unavailable in the
examined build.

## Findings

- **One previously published security vulnerability in an examined project:**
  the rustls key-share-prediction downgrade (RUSTSEC-2026-0349 /
  GHSA-w44r-93j7-qv28 / CVE-2026-123611), affecting rustls before 0.23.46 and
  fixed in 0.23.46. An unauthenticated ServerHello could poison the client's
  per-name key-exchange hint, so later connections completed with classical-only
  key exchange. This study did not discover it.
- **One reproducible functional defect:** libcrux's deterministic hybrid
  key-generation interface (`key_gen_derand`, commit `1d6a3ddd`) fails at the
  tested seed lengths (32 / 64 / 96 / 128 bytes) because the whole seed is
  passed to both components instead of distributing 64 bytes to ML-KEM and
  32 bytes to X25519. Suitable for a bug report; not a security vulnerability.
- **No newly discovered reportable vulnerability.** The failure-oracle branch
  of the H-INT hypothesis remains unconfirmed in this sample.

## References

- RUSTSEC-2026-0349; GHSA-w44r-93j7-qv28; CVE-2026-123611
- rustls 0.23.46 release; fix PR rustls/rustls#3355
- RFC 10024: PQ/T Hybrid Key Agreement Mechanisms for TLS 1.3
- RFC 9954: Hybrid Key Exchange in TLS 1.3
- CVE-2026-2673 (OpenSSL)
- Mozilla reports: 2019506, 2008597, 2047968
- OpenSSL PR #31326; pyca/cryptography PR #14390
