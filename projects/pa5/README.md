# PA5: Predictive Atom 5

**Status: Research (preliminary, not peer reviewed)** · [Repository](https://github.com/zakkeasterbrook/PA5) · Release v0.1.0 · Apache-2.0 · Evidence: public repo

## Objective
Investigate whether the winning decision of a transformer attention readout can be certified before reading the full key-value cache, using centroids and analytic residual bounds, with a dense fallback so the full cache stays available.

## Reported results (from the repository)
- Synthetic, single-threaded NumPy experiment with 524,288 attention entries: 94.5% fewer modeled cache reads and a 4.92x CPU speedup on concentrated attention.
- 96 of 96 large synthetic fixtures matched the dense reference; 62 of 96 dual-mode decisions were accepted without fallback.
- 36,176 local inequalities checked with exact rational arithmetic, with no violations observed.
- Diffuse and tied cases were substantially slower.

## Caveats (stated in the repository)
Synthetic data, not end-to-end pretrained-model inference. A post-publication audit on 24 November 2026 found an extreme-scale float64 counterexample: the real-arithmetic theorem is unchanged but the prototype is not a universally certified floating-point algorithm. The audit and erratum are published alongside the code.

```mermaid
flowchart LR
  Q[Query] --> Cn[Centroid + residual bounds]
  Cn --> D{Decision certified?}
  D -- yes --> Out[Return winner]
  D -- no --> K[Read original keys]
  K --> D2{Certified?}
  D2 -- yes --> Out
  D2 -- no --> Dense[Dense reference calculation]
  Dense --> Out
```
