# DerivedAlgGeo wiki

Architecture notes, CI notes, decision records and roadmaps for [derived-alg-geo-lean](https://github.com/chris-dare-dev/derived-alg-geo-lean). The repository's rules are in its [CREDO.md](https://github.com/chris-dare-dev/derived-alg-geo-lean/blob/main/CREDO.md) and [AGENTS.md](https://github.com/chris-dare-dev/derived-alg-geo-lean/blob/main/AGENTS.md).

## Architecture

- [Canonical roots and specialization trees](Architecture-Abstraction-Tree)
- [Structural cutover ledger](Architecture-Cutover-Ledger)
- [Generalization backlog](Architecture-Generalization-Backlog)
- [Dependency direction](Architecture-Layers)
- [Loop-engineering friction log](Architecture-Loop-Engineering-Friction)
- [Mathematical ownership and abstraction boundaries](Architecture-Mathematical-Ownership)
- [Declaration placement](Architecture-Placement)
- [When a proposition-valued class is justified](Architecture-Proposition-Classes)
- [Enhanced spherical twists: conventions and remaining seams](Architecture-Spherical-Twist-Roadmap)
- [Verification history](Architecture-Verification-History)

## CI and runners

- [Bounded audit batching probe, 2026-09-27](CI-Audit-Batch-Probe-2026-09-27)
- [CI1.10: audit and exception record contention, 2026-10-19](CI-Audit-Record-Contention-2026-10-19)
- [Proposed hosted-only CI cutover for CI1.07](CI-Hosted-Cutover)
- [Mac VM runners](CI-Mac-Vm-Runners)
- [Owner CI lane: self-hosted runners in a private mirror](CI-Owner-Lane)
- [CI performance baseline, 2026-09-27](CI-Performance-Baseline-2026-09-27)
- [CI1.07 exact-tree Ubuntu routing sample, 2026-09-27](CI-Routing-Parity-2026-09-27)
- [Ubuntu workstation runners (historical topology)](CI-Ubuntu-Runners)

## Decision records

- [ADR-0001 — The seam is cold: files, not runtime calls](Decision-ADR-0001-The-Seam-Is-Cold) (superseded)
- [ADR-0002 — Identity is minted in the topic repo, never by arXMCP](Decision-ADR-0002-Identity-Is-Minted-Here) (superseded)
- [ADR-0003 — Elaboration and axiom evidence is produced only where the environment lives](Decision-ADR-0003-Evidence-At-The-Environment) (superseded)
- [ADR-0004 — The statement registry lives in the topic repo](Decision-ADR-0004-Registry-Lives-In-The-Topic-Repo) (superseded)
- [ADR-0005 — Seven axes, four values, no aggregate token](Decision-ADR-0005-Trust-Axes) (superseded)
- [ADR-0006 — All contract issues are filed on `bridgeland-stab-lean`](Decision-ADR-0006-Issue-Localization) (superseded)
- [ADR-0007 — Where the contract package lives](Decision-ADR-0007-Contract-Package-Location) (superseded)
- [ADR-0008 — `@[cites]` ships as a shared Lake dependency, not vendored](Decision-ADR-0008-Cites-Is-A-Shared-Lake-Dependency) (superseded)
- [ADR-0009 — The contract package lives with the emitter](Decision-ADR-0009-Contract-Package-Lives-With-The-Emitter) (superseded)
- [ADR-0010 — How a dg category is encoded, and where the H⁰ seam lives](Decision-ADR-0010-The-Dg-Encoding-And-The-H0-Seam)
- [ADR-0011 — Hom-complexes are complexes of abelian groups; `k`-linearity is a refinement](Decision-ADR-0011-Hom-Complexes-Are-Complexes-Of-Abelian-Groups)
- [ADR-0012 — One Mathlib-style source root](Decision-ADR-0012-One-Mathlib-Style-Source-Root)
- [ADR-0013 — Own reusable moduli infrastructure in the monorepo](Decision-ADR-0013-Moduli-Infrastructure-Ownership)
- [ADR-0014 — Stacks, algebraic spaces and moduli: one carrier, natural representability, a stability-free core](Decision-ADR-0014-Stacks-And-Moduli-Ownership)

## Roadmaps

- [Charge Abstraction](Roadmap-Charge-Abstraction)
- [Dg Enhancements](Roadmap-Dg-Enhancements)
- [Enriques Torelli](Roadmap-Enriques-Torelli)
- [Exotic Stability Targets](Roadmap-Exotic-Stability-Targets)
- [Mathematical Ownership](Roadmap-Mathematical-Ownership)
- [Numerical K Theory](Roadmap-Numerical-K-Theory)
- [Projective Families](Roadmap-Projective-Families)
- [Stability Families](Roadmap-Stability-Families)
- [Stacks And Moduli](Roadmap-Stacks-And-Moduli)
- [Theorem22 2 Dependencies](Roadmap-Theorem22-2-Dependencies)
- [Threefold Gap Analysis](Roadmap-Threefold-Gap-Analysis)
