# MIFARE Classic Access Card Audit

This is a write-up of two security assessments I carried out on my own access card. The first was done in May 2026 using a Flipper Zero. The second was a deeper re-audit in June 2026 using a Proxmark3, carried out after obtaining written authorisation.

The card is a MIFARE Classic 1K compatible card. I recorded the chip as a Fudan FM11RF08S. Every sector uses the factory default key, and every data block is empty, which suggests the access control system authenticates on UID only. That chip has published weaknesses, documented by Quarkslab in 2024.

Card details and the organisation name are withheld. The finding had not been remediated at the time of writing, so identifying the site would be irresponsible.

---

## Overview

**Author:** Logan Terry ([Jumpy224](https://github.com/Jumpy224))  
**First assessment:** May 2026, Flipper Zero, read only  
**Re-audit:** June 2026, Proxmark3 (Iceman firmware), written authorisation obtained  
**Status:** Disclosed to the organisation. Acknowledged. No remediation taken at time of writing.

---

## Summary

All 16 sectors use the factory default key `FFFFFFFFFFFF`, so any common RFID tool can read the whole card. Key recovery and a full dump took about 2 seconds on a Proxmark3.

The more significant finding is that every data block is empty. There is nothing on the card for a reader to check except its UID, which strongly suggests the system authenticates on UID alone. If so, the card's encryption adds no protection, and the security is comparable to a basic 125 kHz ID card such as the EM4100.

I cloned my own card in under 2 minutes using a Proxmark3 and a blank magic card. The clone's UID, ATQA and SAK match the original.

---

## Background

MIFARE Classic uses a proprietary stream cipher called Crypto-1, which has been publicly broken since 2008. Attacks such as darkside, nested and hardnested can recover sector keys from many MIFARE Classic cards.

The Fudan FM11RF08S is a MIFARE Classic compatible chip with a countermeasure known as a static encrypted nonce, intended to resist those attacks. In 2024 Quarkslab published attacks that defeat it, and found a hardware backdoor key that lets all of a card's keys be recovered in a few minutes.

There are three separate problems here:

1. The system appears to authenticate on UID only. The UID can be read by any NFC device and written to a blank magic card.
2. All 16 sectors use the factory default key. No attack is needed, because any tool with a default key dictionary can read the card.
3. The chip has published weaknesses. Even with strong, unique keys, they could be recovered in minutes.

Changing the keys only addresses problem 2.

---

## Assessment 1, May 2026

**Tool:** Flipper Zero  
**Scope:** Read only, my own card, no cloning, no door testing

The Flipper's built-in key dictionary authenticated to every sector using `FFFFFFFFFFFF`. The full 1K dump completed in a few seconds. Every sector trailer was identical:

```
Key A:        FF FF FF FF FF FF  (factory default)
Access bits:  FF 07 80           (factory default)
User byte:    69                 (factory default)
Key B:        FF FF FF FF FF FF  (factory default)
```

The data blocks appeared empty, which suggested UID-only authentication.

I stopped at the read. I did not clone the card or test it at a door, because doing so without written authorisation could be an offence under the Computer Misuse Act 1990. The read alone was enough to demonstrate the default key problem.

I reported the finding to the organisation. They acknowledged it and took no action.

---

## Assessment 2, June 2026

**Tool:** Proxmark3 (Iceman firmware)  
**Scope:** Key recovery, full dump and a proof-of-concept clone of my own card. Written authorisation was obtained before starting. Testing against the organisation's readers and touching any third-party card were out of scope.

### Commands run

```
hf 14a info          # card identification
hf mf info           # key state, PRNG type, magic detection
hf mf autopwn        # automated key recovery and full dump
hf mf view           # inspect dump contents
hf mf cload          # write dump to magic card
hf 14a info          # verify clone UID matches original
```

### Finding 1: Chip with published weaknesses

The Proxmark3 reported a static nonce on the card:

```
[#] Static nonce: [REDACTED]
[+] Static nonce: yes
```

I recorded the chip as a Fudan FM11RF08S. The output above does not identify the exact model on its own. Quarkslab's 2024 research shows that keys on this chip can be recovered in minutes through its backdoor key, even when they are not defaults. I did not need that attack here, because the default keys already gave full access.

### Finding 2: Default keys on all 16 sectors

Every sector trailer in the dump was identical:

```
FF FF FF FF FF FF  FF 07 80 69  FF FF FF FF FF FF
```

Key A and Key B are both `FFFFFFFFFFFF` in every sector, so the card was issued without being re-keyed. `hf mf autopwn` recovered the keys and dumped the card in about 2 seconds because the keys were in its default dictionary. This confirms the finding from Assessment 1 with a more capable tool.

### Finding 3: Likely UID-only authentication

Apart from the manufacturer block and the sector trailers, every block in the dump was zeroed:

```
Sector 0, Block 1:  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Sector 0, Block 2:  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[all 47 data blocks identical]
```

No credential data is stored on the card, so the UID is the only card-specific value available to a reader. The most likely explanation is that entry decisions are based on the UID alone. This write-up contains no reader-side results, because testing the readers was out of scope.

If this is correct, changing the keys would not fix it. The readers would need to be reconfigured or replaced.

### Finding 4: Clone produced in under 2 minutes

```
hf mf autopwn       # 2 seconds, full key recovery and dump
hf mf cload         # dump written to Gen1A magic card
hf 14a info         # UID, ATQA, SAK all match original
```

The clone has the same UID, ATQA, SAK and data as the original. A reader that checks only the UID would have no way to tell them apart.

Time from first read to finished clone: under 2 minutes.  
Equipment: consumer hardware and a blank card.

### Finding 5: Clone carrying an NFC payload

As an additional test, I wrote a URL into the empty data sectors of the clone using NDEF. The clone kept the original UID while also offering the URL to NFC-capable phones.

In a real attack, that URL could point to a phishing page. A cardholder or a UID-only reader would be unlikely to notice the difference.

---

## Impact

**Demonstrated on my own card**

1. The card can be read and cloned in under 2 minutes using consumer equipment.
2. A clone can carry the original UID and an added NFC payload at the same time.

**Inferred from the findings**

3. A clone would be accepted by the organisation's readers, if they check only the UID.
4. A card could be read at close range, such as through a pocket or bag, without the cardholder noticing.
5. If other cards were issued the same way, they would be exposed to the same problem.
6. A cloned card carrying a malicious URL could be used for phishing.

---

## Remediation notes

The findings sit at different levels. The default keys are a configuration issue. UID-only authentication, if confirmed, is a design decision in how the readers were set up. The chip's weaknesses are in the hardware and cannot be configured away.

Re-keying the cards would address the default keys only. It would not make the readers use the encrypted sectors, and keys on this chip could still be recovered in minutes.

Addressing all three together means moving to cards and readers that support strong mutual authentication, such as MIFARE DESFire EV2 or EV3, and configuring the readers to use it rather than falling back to the UID.

Short of a full replacement, the most useful change would be to store a credential in the encrypted sectors, protect it with unique non-default keys, and configure the readers to check it instead of the UID alone. This raises the effort needed but does not fix the weaknesses in Crypto-1 or the chip.

---

## Disclosure timeline

| Date | Event |
|---|---|
| May 2026 | Default key vulnerability found and reported to the organisation |
| May 2026 | Organisation acknowledged the report, no action taken |
| June 2026 | Written authorisation obtained for a deeper re-audit |
| June 2026 | Re-audit completed, clone of my own card produced |
| June 2026 | Updated findings reported to the organisation |
| June 2026 | Write-up published |
| December 2026 | Write-up revised to correct technical details and separate tested results from inferences |

---

## References

- Garcia et al., [Dismantling MIFARE Classic](https://doi.org/10.1007/978-3-540-88313-5_7) (2008)
- Philippe Teuwen, Quarkslab, [MIFARE Classic: exposing the static encrypted nonce variant](https://eprint.iacr.org/2024/1275) (2024)
- [Proxmark3 Iceman firmware](https://github.com/RfidResearchGroup/proxmark3)

---

## Licence

CC BY 4.0. Reuse with attribution.
