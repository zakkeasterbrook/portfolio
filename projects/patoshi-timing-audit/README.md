# Patoshi Timing Audit

**Status: Reproducible research** · [Repository](https://github.com/zakkeasterbrook/-patoshi-timing-audit) · [Release v1.0.0](https://github.com/zakkeasterbrook/-patoshi-timing-audit/releases/tag/v1.0.0) · Evidence: public repo

## Objective
Independently check a published early-Bitcoin mining timing test. The audit found that the 2022 script subtracted the wrong block's timestamp: block 265's gap from block 264 is 71 seconds, but the script reported 630 by using block 263. The audit then measured how that and other methodological choices change the result.

## Method
Original block headers (50,000 consecutive mainnet headers, heights 0 to 49,999), unchanged published labels, the original PHP implementation run as published, and an independent Python implementation compared against it. Provenance and checksums are documented in the repository, and CI runs verification.

## Results (from the repository)
| Calculation | Selected sequences | Differences under 300 s |
|:--|--:|--:|
| Published implementation, reproduced | 1,881 | 5 |
| One timestamp assignment repaired | 400 | 144 |
| Stated rule implemented | 754 | 276 |

Counts include negative timestamp differences, and the samples have different denominators, so they are not directly comparable rates.

```mermaid
flowchart TD
  H[50,000 block headers + published labels] --> O[Original PHP, as published]
  H --> P[Independent Python]
  O --> C{Rows match?}
  P --> C
  C --> V1[Reproduced output]
  P --> V2[Repaired assignment]
  P --> V3[Stated-rule implementation]
  V1 --> T[Comparison tables and figures]
  V2 --> T
  V3 --> T
```

## Limits
A block timestamp is chosen by its miner, not an independent record of discovery time. This is a methodological audit. It does not identify any person and does not disprove the wider early-mining-pattern hypothesis.
