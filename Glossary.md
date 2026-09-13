# Glossary

One line per term, alphabetical. For the full explanation behind any of these, see the [design document](https://github.com/Landos-Foundation/community/blob/main/whitepaper/landos-whitepaper-v0.1.2.md) or the relevant [plain-language doc](https://github.com/Landos-Foundation/community/tree/main/docs).

**AR Boundary Walking** — One of the five validation mechanisms: a physical walk around a parcel's boundary using a phone camera overlay, witnessed by 2 independent validators.

**Coords URI** — Landos's open (CC0), canonical land identifier format. The XREF system maps every other spatial ID system to it.

**Community Hub** — A geographic grouping of registered landowners that emerges organically from registration density, never from political boundaries. Provides validator pools, local dispute resolution, and community memory.

**Community Hub Assembly** — One of the two chambers of real (post-activation) governance: one hub, one vote. Resists geographic concentration of power. See also **Token Holder Assembly**.

**Community Memory** — One of the five validation mechanisms: written neighbor attestations that accumulate as permanent on-chain history.

**Confirmation Depth** — How long a claim has held Confirmed status with no successful challenge. The deeper the confirmation, the harder the claim is to overturn — the same way a long clean title history works in traditional law.

**Conflict Zone** — A geographic area designated through governance during Disputed Territories handling. Freezes pre-existing Confirmed claims, holds new updates as Protected Pending, and quarantines claims with no pre-conflict history. See the [Disputed Territories doc](https://github.com/Landos-Foundation/community/blob/main/docs/disputed-territories.md).

**Delegated Vouching** — One of the five validation mechanisms: on-chain, revocable delegation of vouching authority to a trusted party.

**DID (Decentralized Identifier)** — A W3C-standard identity primitive. Landos uses three separate DIDs per person by role — landowner, validator, governance — so activity in one role can't automatically be linked to another.

**Dispute Bond** — A bond held in escrow when someone disputes a claim, scaled to the claimant's Personal Validation Score and the parcel's confirmation depth. Forfeited (partly to the owner, partly burned) on bad faith; returned if legitimate. Hub-subsidized for claimants who can't afford it.

**Genesis Block** — The permanent, locked-in first block of the real Landos chain: LOS supply, founding statement, governance rules, and the hard-coded governance activation block height.

**Governance Activation Block** — The block height (roughly a year of block production) at which admin keys are permanently retired and full bicameral governance takes over. Block height governs this, not calendar time.

**Hold Period** — A mandatory wait before any action can be taken on a claim against a Confirmed parcel. The owner is notified immediately. One of the five griefing-defense mechanisms.

**Independent Claimant Path** — The registration path for someone with no usable social graph. Two independent Land Witnesses (plus an extended Habitation minimum) substitute for Neighbor Quorum.

**Interested Party Exclusion** — A protocol-enforced rule: no one with a stake in a claim's outcome — the claimant, a beneficiary, anyone connected — can attest to it or serve as its Land Witness.

**Land Record NFT (Deed)** — The user-facing ownership token for a specific Parcel Record. What most people mean when they say "the deed."

**Land Witness** — A neutral third party with no stake in a claim's outcome who certifies it — the closest thing Landos has to a notary, except the certification is permanent and on-chain. See the [Land Witness doc](https://github.com/Landos-Foundation/community/blob/main/docs/land-witness.md).

**LOS (Landos Equity Token)** — The fungible economic token. Not tied to any specific parcel — the "land REIT" layer, capped at 1,489,000,000, no pre-mine, all earned through participation.

**Neighbor Quorum** — One of the five validation mechanisms: an M-of-N multisig-style attestation from neighbors who stake their own reputation on the claim. Default: 3-of-5.

**Node (Full / Light / Relay)** — The three node types. Full nodes store the complete chain and validate everything (highest rewards); light/SPV nodes verify via Merkle proofs against headers only; relay nodes serve data without validating (lowest rewards, no geographic nodes exist).

**Parcel Record** — The foundational protocol primitive: the on-chain fact that a piece of geography exists and has been registered. Not itself a tradeable asset — everything else (the Deed, LOS) builds on top of it.

**Personal Validation Score (PVS)** — A cumulative, slow-growing reputation score for honest participation. Never resets; damaged by bad behavior.

**Proof of Habitation** — One of the five validation mechanisms: GPS and accelerometer data from randomized check-ins over time, proving physical presence.

**Proof of Land** — Landos's consensus mechanism, layered on top of Tendermint BFT. Validator weight = habitation score (60%) + hub standing (20%) + attestations (20%). Land ownership is a qualifier to become a validator, never a weight multiplier.

**Staged Entry Model** — The four-stage, minimum-28-day path from Claimed to Confirmed: Notice Period → Neighbor Quorum → Habitation → Land Witness Review, each stage a minimum 7 days.

**Status Spectrum** — The full lifecycle a claim can be in: Unregistered → Claimed → Pending → Partial → Confirmed → Contested → Reverted.

**Token Holder Assembly** — One of the two chambers of real (post-activation) governance: quadratic voting among LOS holders. Resists whale/plutocratic capture. See also **Community Hub Assembly**.

**XREF** — The cross-reference system mapping other spatial ID systems (H3, What3Words, WGS84, national cadastral IDs) to a canonical Coords URI.

**ZK Attestation Proof** — One of the four zero-knowledge circuits: proves a valid Neighbor Quorum was met without revealing which DIDs signed.

**ZK Identity Proof** — Proves a person is a verified unique human from an approved identity provider, without revealing who they are or which provider verified them.

**ZK Location Proof** — Proves a habitation check-in falls inside a registered parcel boundary without revealing the actual coordinates.

**ZK Score Proof** — Proves a DID's habitation score is above the confirmation floor without revealing the score itself or any check-in timing.

---

*Part of the [Landos wiki](Home). See [[Quick Reference]] for tables and numbers, or the [main repo](https://github.com/Landos-Foundation/community) for the full docs.*
