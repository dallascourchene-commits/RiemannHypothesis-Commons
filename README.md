# RiemannHypothesis-Commons
# AuraOS RH-R10
### Democratizing mathematical verification

**Advanced mathematics. Ordinary hardware. Knowledge for the Commons.**

AuraOS RH-R10 demonstrates that large-scale formal mathematical verification can be accomplished on consumer hardware through resource-conscious computational architecture, deterministic execution, lossless mathematical data transport and independently qualified verification tools.

On December 10, 2026, the AuraOS research initiative successfully completed independent computational verification of the supplied compact Alpöge–Claude formal proof of the Riemann Hypothesis and Generalized Riemann Hypothesis for Dirichlet L-functions using a consumer-grade Lenovo ThinkPad.

## Full Package to Reproduce Proof: https://github.com/dallascourchene-commits/RiemannHypothesis-Commons/releases/tag/Dataset

## Verified results

| Qualification | Result |
|---|---:|
| Original source integrity | 807/807 |
| Original module compilation | 794/794 |
| Kernel replay | 794/794 |
| Mathematical declarations | 209,643 |
| Original theorem correspondence | 5/5 |
| Independent Rust Nanoda kernel | PASS |
| Lean default kernel | PASS |
| Final comparator | PASS |
| Peak memory consumption | 8.61 GiB |
| Peak swap consumption during final comparator | 50.64 MiB |
| Lossless mathematical export compression | 6.09× |
| Byte-exact regeneration | 100% |
| Cloud computing required for verification | None |

The original mathematical comparator returned:

```
nanoda kernel accepts the solution
Lean default kernel accepts the solution
Your solution is okay!
```

## What this repository contributes

This repository does not claim authorship of the original mathematical proof. It contributes the computational methods, tools, resource-management techniques and reproducibility infrastructure used to independently verify it on ordinary hardware.

The research release includes:

- Resource-bounded mathematical compilation and replay.
- Native Rust mathematical export streaming and auditing.
- Dense sequential expression indexing.
- Lossless compression and byte-exact regeneration.
- Deterministic dependency qualification.
- Independent mathematical kernel integration.
- Memory-aware execution and recovery.
- SHA-256-sealed verification receipts.
- Complete reproducibility instructions and performance evidence.

## Reproduce the results

Download the full reproducibility archive from the Releases section.

The archive contains the original mathematical sources, pinned tools, compressed mathematical exports, verification receipts and instructions required to repeat the verification.

Begin with `README.md` inside the archive and run:

```bash
python3 verify_release.py
```

Then follow the documented Lean, Nanoda and Bubblewrap installation and replay instructions.

Archive integrity verification is distinct from mathematical kernel verification.

## The Aura Commons

This research is part of AuraOS, an Indigenous-led initiative dedicated to democratizing access to advanced computational capabilities.

Our objective is to reduce the barriers between human curiosity and meaningful scientific discovery, regardless of geography, financial resources, institutional affiliation or available hardware.

Scientific knowledge and the tools required to investigate it should be accessible to humanity.

## License

Original AuraOS contributions to this release are made available under the Creative Commons Attribution 4.0 International license (CC BY 4.0), permitting sharing, adaptation and redistribution, including commercial use, with appropriate attribution.

Third-party mathematical proofs, software, dependencies and incorporated materials retain their respective original licenses and attribution requirements.

https://creativecommons.org/licenses/by/4.0/

## Attribution

**Dallas Courchene**  
Founder and Architect, AuraOS  
Aura Commons

Original mathematical proof: Levent Alpöge with Claude, including the compact Lean edition and its upstream contributors.

Independent verification infrastructure builds upon Lean, Mathlib, Nanoda, lean4export, Rust and the wider open research community.

## Our commitment

**Knowledge belongs in the Commons. The capacity to verify knowledge should belong there too.**
