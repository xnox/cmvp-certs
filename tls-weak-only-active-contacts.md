# Active FIPS 140-3 modules with only weak TLS KDFs and no known successor, by vendor

These modules have only a TLS 1.0/1.1 KDF or a TLS 1.2 KDF without EMS. They have no TLS v1.3 KDF and no TLS v1.2 RFC 7627 (EMS) KDF. Rebrands (same sunset date and any shared ACVP number) are folded under the primary certificate. Contacts come from the vendor panel on each CMVP certificate page. Modules with a known newer certificate that has a tested TLS v1.3 or EMS KDF are left out, as is AWS-LC, where a tested KDF is expected in a future submission. Modules that have passed or are close to their sunset date (Nokia 1830 #4751 and #4860, Outset Medical #4812, HPE Aruba OpenSSL #4929) are also left out.

8 modules from 7 vendors.

## Quadient Technologies France (2)

> **Note:** #5440 is a 2026 re-validation of the same Postal Security Device, and it still has only the TLS 1.2 KDF without EMS. Its security policy says the module implements TLS v1.3, but no TLS v1.3 KDF is CAVP-tested.

Website: http://www.quadient.com

Contacts:

- Adriana Rosca | a.rosca@quadient.com | Phone: 33145366104
- Fikri el Aoumrani | f.elaoumrani@quadient.com | Phone: 33679939705

| Cert | Module | TLS KDF | Sunset | Rebrands dropped |
|---|---|---|---|---|
| [#4909](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4909) | Quadient Postal Security Device | TLS 1.2 KDF no-EMS | 12/2/2029 |  |
| [#5440](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5440) | Quadient Postal Security Device | TLS 1.2 KDF no-EMS | 7/26/2031 |  |

## Honeywell International Inc. (1)

> **Note:** This module is based on BoringCrypto, and Google's newer BoringCrypto certificates ([#5244](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5244), [#5296](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5296)) have TLS 1.3 + EMS KDFs. Honeywell has no newer certificate of its own.

Website: https://sps.honeywell.com/us/en 

Contacts:

- Chalk Cunningham | charles.cunningham@honeywell.com | Phone: +1 8564372573
- Douglas Hinson | douglas.hinson@honeywell.com | Phone: +1 8038358180

| Cert | Module | TLS KDF | Sunset | Rebrands dropped |
|---|---|---|---|---|
| [#4970](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4970) | Honeywell Mobility Edge™ Boring Crypto | TLS 1.0/1.1 KDF | 7/22/2029 |  |

## Kryptus (1)

Website: http://www.kryptus.com

Contacts:

- Global Operations Team | kryptus.emea@kryptus.com | Phone: 41799321923
- Quality Assurance Team | assurance@kryptus.com | Phone: 551931125000

| Cert | Module | TLS KDF | Sunset | Rebrands dropped |
|---|---|---|---|---|
| [#5282](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5282) | ASI-HSM AHX5 kNET Cryptographic Module | TLS 1.2 KDF no-EMS | 5/19/2031 |  |

## Marvell Semiconductor, Inc. (1)

> **Note:** Marvell has a newer HSM certificate with an EMS KDF, but for a different product family: [#5502](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5502) Marvell LS2 HSM Family. Nothing newer exists for NITROX III.

Website: http://www.marvell.com

Contacts:

- Phanikumar Kancharla | pkkancharla@marvell.com | Phone: 408-943-7496

| Cert | Module | TLS KDF | Sunset | Rebrands dropped |
|---|---|---|---|---|
| [#4700](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4700) | NITROXIII CNN35XX-NFBE HSM Family | TLS 1.0/1.1 KDF | 5/29/2029 | 2026/5219 |

## NXP Semiconductors, Inc. (1)

Website: http://www.nxp.com

Contacts:

- Tim 't Hart | tim.t.hart@nxp.com | Phone: 31639186402
- David Herrgesell | david.herrgesell@nxp.com | Phone: 4331242998963

| Cert | Module | TLS KDF | Sunset | Rebrands dropped |
|---|---|---|---|---|
| [#4679](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4679) | JCOP 4.5 on P71D600 | TLS 1.2 KDF no-EMS | 3/10/2029 | 2025/5048 2026/5139 |

## Seagate Technology, LLC (1)

> **Note:** Seagate has a newer self-encrypting drive certificate with an EMS KDF, but for a different drive module: [#5495](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5495) Seagate SSG3 TCG Enterprise SSC SED.

Website: http://www.seagate.com

Contacts:

- Seagate Secure FIPS Team | Seagate.Secure.FIPS.Team@seagate.com | Phone: 720-684-1000

| Cert | Module | TLS KDF | Sunset | Rebrands dropped |
|---|---|---|---|---|
| [#4930](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4930) | Seagate Secure® Self-Encrypting Drive | TLS 1.2 KDF no-EMS | 12/19/2029 |  |

## Utimaco IS GmbH (1)

Website: http://www.utimaco.com

Contacts:

- Erling Wesselhoff | erling.wesselhoff@utimaco.com | Phone: 492411696200

| Cert | Module | TLS KDF | Sunset | Rebrands dropped |
|---|---|---|---|---|
| [#5223](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5223) | u.trust Anchor | TLS 1.2 KDF no-EMS | 3/31/2031 |  |

