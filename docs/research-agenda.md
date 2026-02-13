# Astral research agenda

_Drafted 2026-02-13. Based on a conversation reviewing the v0 implementation of astral-location-services and astral-sdk, the "Towards Stronger Location Proofs" post, and the broader vision for verifiable location computation._

_Source conversation: Claude Code session `b7e7e54d-1e4a-4825-b342-abf678f74fe8` in `~/tmp-astral`. That session includes the full technical review, product strategy discussion, and the reasoning behind this agenda._

---

## The core insight

The signed computation result is the primitive. Where it lands — onchain, in an agent's context, in a geofence check — is a deployment decision.

Astral's infrastructure solves a general problem: verifiable spatial reasoning over untrusted location data. The current implementation (PostGIS in a TEE, EAS attestations, delegated signing) is one instantiation. The research agenda should establish the theoretical foundations while the engineering work continues on the implementation.

## Paper 1: Composable location proofs (framework paper)

**Working title:** "Towards Stronger Location Proofs: A Framework for Composable Location Evidence"

**Status:** Draft exists as a Flashbots forum post. Needs tightening for academic submission.

**Source material:** `docs/towards-harder-location-proofs.md`

**Core contribution:** The distinction between location evidence (portable, objective artifacts) and location proofs (contextual credibility assessments). The evidence function framework that allows heterogeneous PoL systems to contribute independent evidence while verifiers define their own sufficiency thresholds.

**What's missing for submission:**

1. **A concrete instantiation.** The formalism is all definitions and properties. Reviewers need: "We implemented evidence function E with these specific dimensions, applied it to real PoL system outputs, here's what the credibility vectors looked like." The verify module in astral-location-services (proofmode + witnesschain plugins) is a partial implementation — connect it explicitly.

2. **Threat model analysis.** The forgery-cost condition is stated as a design property but not analyzed. The paper needs: "Here are the attacks. Here's how composite evidence degrades under each. Here's the forgery-cost bound."

3. **Evaluation.** Even a small-scale evaluation — two PoL systems, a set of claims, credibility vectors computed — would move this from position paper to research contribution.

**Mapping from theory to implementation:**

| Paper concept | Implementation |
|---|---|
| Location claim | `from`/`to` geometry inputs to compute API |
| Location stamps | Proofmode/Witnesschain plugin outputs |
| Evidence function | Verify module's credibility assessment |
| Credibility vector | Response from `/verify/v0/proof` |
| Verifiable computation | PostGIS in TEE + signed attestation |

**Target venues:** SBC (Science of Blockchain Conference), GIScience, ACM SIGSPATIAL workshop, or a geospatial computing venue. Could also work as a workshop paper at IEEE S&P or USENIX Security if framed around the trust model.

## Paper 2: Verifiable geospatial computation (systems paper)

**Working title:** "Verifiable Geospatial Computation via Trusted Execution Environments"

**Status:** The system is built and running. Paper needs to be written from scratch.

**Core contribution:** A system architecture for performing geospatial computations (distance, area, containment, intersection) inside a TEE, producing cryptographically signed attestations of results. PostGIS provides the spatial engine; the TEE provides computation integrity; EAS provides the attestation format.

**Paper structure:**

1. **Problem statement.** Location-dependent systems trust self-reported coordinates. GPS spoofing is trivial. There's no general-purpose mechanism for "prove these two things are this far apart" that an arbitrary system can consume and verify.

2. **Architecture.** PostGIS in TEE, stateless computation model, signed results via EAS delegated attestations. The self-contained container approach (DB inside the TEE) and why it matters for verifiability.

3. **Trust model.** What the TEE actually provides today vs. what it will provide with full remote attestation. Be honest about the current state (signed by a key that could be anywhere) and the target state (TEE attestation that the computation ran in a verified environment).

4. **Evaluation.** Latency benchmarks for each operation. Comparison to equivalent Turf.js computations (local, unverified) to quantify the cost of verifiability. Throughput under load. Attestation verification costs.

5. **Discussion.** The computation oracle framing — this is the same pattern as Chainlink for price data, but for spatial data.

**Target venues:** ACM CCS workshop, USENIX Security, ACM SIGSPATIAL, or IEEE S&P workshop on decentralized systems.

## Paper 3: Spatial accountability for autonomous systems (safety paper)

**Working title:** "Spatial Accountability for Autonomous Systems: Verifiable Location Constraints as a Safety Primitive"

**Status:** Conceptual. Framework exists, needs formalization for the autonomous systems context.

**Core argument:** As autonomous systems gain physical-world agency, spatial verification becomes safety-critical infrastructure. We present a framework for enforceable spatial constraints on autonomous agents — from delivery drones to weapons systems — built on verifiable geospatial computation.

**The spectrum of applications (each is the same technical problem at different stakes):**

1. **Delivery verification.** Agent claims it delivered to address X. Recipient disputes. Verifiable spatial computation resolves it: was the agent within the delivery geofence during the claimed time window?

2. **Civilian drone compliance.** Drone operator must prove fleet stayed within approved flight corridors. Regulator needs after-the-fact verification. Flight path (LineString) + corridor (Polygon) → signed containment result.

3. **Autonomous vehicle geofencing.** Operators like Waymo run in approved operational design domains. Regulators verify compliance. Same primitive.

4. **Military logistics.** Supply drones in conflict zones need verifiable flight path records for accountability.

5. **Autonomous weapons governance.** Human-in-the-loop approval requires verified knowledge of where the system is and what's within the operational boundary. The evidence function becomes the governance policy — what threshold of spatial certainty is required before authorizing action?

**Key formalization:** The weighting scheme from the location proofs framework becomes the governance policy. Different stakes require different thresholds. The forgery-cost condition maps to: "Is it harder to spoof the location evidence than the value of an unauthorized action?"

**Target venues:** AAAI/ACM AIES (Conference on AI, Ethics, and Society), SafeAI workshop at AAAI, IEEE symposium on security and privacy, or a policy venue. This paper crosses technical and governance communities.

## Cross-cutting research questions

These apply across all three papers:

- **Latency vs. trust.** How fast can verifiable spatial computation be? The stateless model means no caching. If an agent needs a geofence check before authorizing a physical action, that's a hot path. What's the floor?

- **Credibility vector dimensions.** What belongs in the vector? Spatial accuracy, temporal integrity, forgery resistance, source independence, privacy preservation — how do you normalize across heterogeneous PoL systems?

- **Correlation modeling.** Two PoL systems that use the same underlying signal (e.g., both derive from GPS) provide redundancy, not independence. How do you detect and account for this?

- **Privacy.** Can you prove "I was within this region" without revealing exactly where? Zero-knowledge spatial proofs are an open problem with direct applications here.

- **The cold start problem.** You need location proofs coming in to make the compute/verify pipeline valuable, and you need the pipeline to be valuable to incentivize proofs. What bootstraps this?

## Suggested timeline

**Now → Paper 1 submission:** Tighten the existing draft. Add the implementation mapping, a minimal evaluation using proofmode + witnesschain, and the threat model section. This is the fastest path to getting the framework into the literature.

**Parallel → Paper 2 drafting:** The system exists. Write it up. Benchmarks are the main new work needed.

**After papers 1 and 2 → Paper 3:** Build on the established framework and system to make the safety argument. This paper cites the other two.

## Related repositories

- **astral-location-services** — the compute service: https://github.com/AstralProtocol/astral-location-services
- **astral-sdk** — the TypeScript SDK: https://github.com/DecentralizedGeo/astral-sdk
- **research** — Astral research repo (contains the location proofs post): https://github.com/AstralProtocol/research

## Wider framing note

The current codebase and documentation lean heavily into Ethereum terminology (EAS, chain IDs, schema UIDs, "onchain"). The research papers should lead with the general primitive — verifiable location computation — and present blockchain delivery as one integration path. The same system that serves as a "geofencing oracle for Ethereum" serves equally as "location-based services for the agent economy." The positioning should reflect this.
