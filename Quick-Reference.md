# Quick Reference

The numbers and stage sequences people look up most. See [[Glossary]] for term definitions, or the [design document](https://github.com/Landos-Foundation/community/blob/main/whitepaper/landos-whitepaper-v0.1.2.md) for the full reasoning behind any of these.

## Staged Entry Model

Minimum 28 days, Claimed → Confirmed. Stages may partially overlap; 7-day duration is adjustable through governance.

| Stage | Duration | What happens |
|---|---|---|
| 1. Notice Period | 7 days min. | Claim visible to the whole hub; objections can surface |
| 2. Neighbor Quorum | 7 days min. | Multiple independent attestations (3-of-5 default) — or 2 Land Witnesses via the Independent Claimant Path |
| 3. Habitation | 7 days min., accumulates indefinitely | GPS/accelerometer presence checks build the habitation score |
| 4. Land Witness Review | 7 days min. | Neutral third-party certification |

## Proof of Land — Validator Weight

| Component | Weight | Notes |
|---|---|---|
| Habitation score | 60% | Time-weighted, decay floor ~2yr inactivity |
| Hub standing | 20% | Contribution-weighted, outcome-adjusted |
| Attestations | 20% | PVS-weighted, diversity-required, no decay |

Land ownership is a validator *qualifier*, never a weight multiplier.

## Node Types

| Type | Stores | Validates | Rewards |
|---|---|---|---|
| Full | Complete chain | Everything, independently | Highest |
| Light (SPV) | Block headers only | Trusts chain proof-of-work | Smaller |
| Relay | Some or all of the chain | Nothing — serves data only | Modest, bandwidth/availability only |

No geographic or regional nodes exist at any tier.

## Ownership Status Spectrum

Unregistered → Claimed → Pending → Partial → **Confirmed** → Contested → Reverted

## The Five Validation Mechanisms

Proof of Habitation · Neighbor Quorum (3-of-5) · AR Boundary Walking (2 validators) · Delegated Vouching · Community Memory

## The Five Griefing-Defense Mechanisms

Land Witness · Interested Party Exclusion · Personal Validation Score (PVS) · Hold Period · Dispute Bond

## LOS Token

- Supply: 1,489,000,000 (fixed at genesis)
- No pre-mine, no foundation allocation — all earned through participation
- Programmatic halving, interval TBD at testnet

## Governance (Post-Activation)

Bicameral: **Token Holder Assembly** (quadratic voting) + **Community Hub Assembly** (one hub, one vote). Both need a 2/3 supermajority; a 90-day timelock applies before any change takes effect.

## Project Phases

| Phase | Status | What it is |
|---|---|---|
| 00 — Design & Documentation | In progress | Design doc, whitepaper, philosophy, community docs |
| 01 — Paper Testnet | In progress | Governance + land-claim rules run by hand on GitHub |
| 02 — Alpha | Not started | Real code: chain, token layer, ZK circuits, mobile app |
| 03 — Public Testnet | Not started | Chain opens to outside participants, soft-threshold bootstrapping |
| 04 — Mainnet / Genesis | Not started | Genesis block locks in; admin-key countdown begins |
| 05 — Governance Activation | Not started | Admin keys retired; real bicameral governance takes over |

Full detail: [Project Phases](https://github.com/Landos-Foundation/community/blob/main/docs/phases/README.md).

---

*Part of the [Landos wiki](Home).*
