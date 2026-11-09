**To:** a.rosca@quadient.com, f.elaoumrani@quadient.com

**Subject:** TLS 1.3 and EMS KDF testing for your FIPS 140-3 certificates #4909, #5440

---

Hello,

I'm reviewing active FIPS 140-3 certificates for TLS interoperability, and I have a few questions about the following modules:

- [#4909](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4909) Quadient Postal Security Device (sunset 12/2/2029). CAVP-tested TLS KDF: KDF TLS (SP 800-135) only.
- [#5440](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5440) Quadient Postal Security Device (sunset 7/26/2031). CAVP-tested TLS KDF: KDF TLS (SP 800-135) only.

Some background:

- TLS KDF testing is optional in ACVP. Products built on a validated module can often run TLS without any TLS KDF tested.
- ACVP has separate TLS KDF tests for TLS 1.0/1.1, TLS 1.2 without EMS, TLS 1.2 with EMS (RFC 7627) and TLS 1.3.
- NIST SP 800-52 Rev. 2 has required TLS 1.3 support since January 1, 2024. Even so, validations can proceed with no TLS KDF tested at all, or without TLS 1.3 KDF testing.

The certificates above are recent and include some TLS KDF testing, but neither the TLS 1.3 KDF nor the TLS 1.2 KDF with EMS.

The #5440 security policy says the module implements TLS 1.3, but the certificate has no TLS 1.3 KDF testing.

My questions:

1. Do products built on these modules use TLS? (never / sometimes / always)
2. Do those products implement TLS 1.2 with EMS outside the module boundary? (never / sometimes / always)
3. Do those products implement TLS 1.3 outside the module boundary? (never / sometimes / always)
4. Are these certificates the latest line for your products? If a different product or certificate with TLS 1.3 KDF testing is in active use, or an upcoming revision, update or full submission will add it, which one?

If not, please consider adding TLS 1.3 KDF and TLS 1.2 EMS KDF testing to these certificates or to your future submissions. Having both on the certificate lets users and auditors quickly confirm the TLS 1.3 capability of a module and the products built on it.

Thank you,
Dimitri John Ledkov
