# Prime Certificate: 10^11128 + 903259903

An 11,129-digit prime proven using [fastECPP (CM 0.4.4)](https://www.multiprecision.org/cm/) by Andreas Enge.

## The number

```
10^11128 + 903259903
```

## Files

- `cert-revp` — ECPP certificate (CM/EM format)
- `cert-revp.primo` — Primo-format certificate
- `revp.txt` — The number in plain text

## Verification

With CM:
```bash
LD_LIBRARY_PATH=/path/to/ecpp-local/lib ecpp-check -f cert-revp
```

With PARI/GP:
```gp
primecert(read("cert-revp.out"))
```

## System

Proven on an AMD Ryzen 9 5900X (12 cores / 24 threads) using MPI parallelism.
Total wall time: ~18.5 hours.
