# Research methodology

Applies to the [Patoshi Timing Audit](projects/patoshi-timing-audit/README.md), [PA5](projects/pa5/README.md) and other investigations.

## Standards

1. **Primary data first.** Use original blockchain data or original source files. Treat third-party labels as claims, not facts.
2. **Provenance.** Record where each input came from and checksum it (SHA-256).
3. **Reproduce before criticizing.** Run the published implementation unchanged and match its output first.
4. **Independent implementation.** Re-implement in a second language and compare outputs row by row.
5. **Isolate variables.** Change one methodological choice at a time so each effect can be measured.
6. **State assumptions and limits** beside the results.
7. **Separate categories:** cryptographically verified facts, direct historical evidence, statistical correlation, behavioral pattern, hypothesis, unresolved question.
8. **No identity claims.** Research on early Bitcoin mining is a methodological audit. It does not identify any individual, and third-party attributions are not treated as proof.

## Reproducibility checklist

- Pinned dependencies and versions
- Original datasets preserved, with checksums
- One command to regenerate outputs
- Tests or verification checks that fail loudly
- Figures generated from code
- Attribution to prior work, and a changelog or erratum when something is wrong

## Early Bitcoin research interests

Early network activity, genesis-era mining, header and timestamp structure, coinbase and nonce patterns, historical software comparison, archived forum and mailing-list sources, message-signature verification. Only work with a public repository is presented as published.

## Stylometry (experimental, unpublished)

Exploratory interest in computational authorship analysis: n-gram and frequency features, corpus preparation, statistical similarity. No datasets, results or code are published, so no findings are claimed. Stylistic similarity alone would not be treated as attribution.
