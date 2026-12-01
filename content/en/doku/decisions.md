title: Decision log
summary: BYOC's key architecture and product decisions with date, chosen option, rationale and rejected alternatives – grouped by area and linked to the detailed documentation.
group: konzept
order: 195
quelle: Architecture decision records (ADRs), review decisions and decision sections of the concepts
de: entscheidungen
---

This log collects the decisions that shape BYOC. Each entry states the date, the chosen option, the rationale and –
briefly – the rejected alternatives. The detailed reasoning is on the linked page.

- **Date** is the day on which the decision was taken or fixed in a review.
- Later decisions may refine earlier ones; in that case both are listed.
- Decisions remain valid until an explicit revision. Planned reviews are noted.
- "Later" denotes an expansion stage that is already planned but not yet implemented.

## Technology and stack

| Date | Decision | Rationale | Rejected |
|---|---|---|---|
| 2026-11-12 | **Rust as the only language of the core** with a fixed library stack: tokio/axum, openraft, foca, rustls with aws-lc-rs as the only crypto provider. [Rust stack](rust-stack.html) | Memory safety, one binary from Raspberry Pi to server, auditable supply chain | `ring` and OpenSSL as provider; raft-rs and chitchat only as fallback |
| 2026-11-12 | **Third-party components only across process boundaries** (own process, own user, sandbox), never linked. [Rust stack](rust-stack.html) | Separates attack surfaces and licences, keeps components replaceable | Linking e.g. storage libraries directly |
| 2026-11-12 | **API-first:** Rust types are the source of the public API (OpenAPI 3.1); every function equally available via API, CLI, MCP and portal. [API-first](api-first.html) | One enforcement point, verifiable parity, no UI-only features | Hand-maintained specification; Protobuf as public API (internal only) |
| 2026-11-12 | **Portal as a Svelte 5 SPA with Vite**, embedded in the agent binary; review at the end of 2027. [Portal](portal.html) | Small bundles on every node, few dependencies, accessibility | React (fallback), Leptos, Yew, Dioxus, Vue, HTMX |
| 2026-11-12 | **Control plane:** Raft per cell for desired state, gossip only for membership; control group chosen automatically; witness as lightweight voter. [Control plane](control-plane.html) | One truth per cell, no second consensus system; gossip never triggers destructive actions | Central database; decisions from gossip alone |
| 2026-11-12 | **Two nodes with witness:** acknowledgement only once both data nodes have the entry; operation with the witness vote only as a declared, audited degraded mode; in profile `erhoeht` always both. [Control plane](control-plane.html) | No data loss when one data node fails | Witness vote as the normal case |
| 2026-11-12 | **Own identity service** (OIDC/OAuth 2.1, passkeys) with relationship store and Cedar for authorisation at the target. [Identity](identity.html) | Multi-tenant, no central third-party database, runs on small hardware | Keycloak, Zitadel, Kanidm; OpenFGA, OPA, SpiceDB |
| 2026-11-12 | **Network:** automatic WireGuard underlay, tenant overlay as own solution `cp-vnet` (VRF, VXLAN, nftables). [Network](network.html) | No second consensus, fits the memory budget of small nodes, standard Linux tools | OVN/OVS (optional later), Cilium for VPCs |
| 2026-11-14 | **Storage:** own block storage (`cp-blk`, ublk and dm-crypt), object storage initially Garage behind an own S3 front end, Ceph only as optional external driver; replication 2+witness below three hosts, otherwise 3. [Storage](storage.html) | Uses the platform's Raft, PKI and failure domains; one data path from homelab to cell | Ceph as default, DRBD/LINSTOR, Longhorn, SeaweedFS |
| 2026-11-14 | **AI inference only with external engines** (llama.cpp first, vLLM for GPU servers) behind a uniform engine interface; proprietary GPU/NPU runtimes only as a signed extension enabled by the operator. [AI platform](ai-platform.html) | Replaceability; the standard image stays free of proprietary drivers | Own inference engine; proprietary runtimes in the standard image |
| 2026-11-14 | **AI access only with platform identities**, models only in safe formats (safetensors, GGUF), provenance mandatory from `standard-c5`. [AI platform](ai-platform.html) | One permission and audit path, no code execution on load | Separate AI keys; pickle formats |
| 2026-11-16 | **Platform DNS:** own, purely authoritative server; connection via delegation and forwarding to two fixed VIPs per region; DNSSEC per zone. [Platform DNS](dns.html) | The cluster maintains its own names, lean in-house development | Third-party DNS server; full third-party library (only the wire format is used) |
| 2026-11-19 | **DNS VIPs without quorum:** the holder keeps the VIP as long as its signatures are valid; the newer lease wins, double assignment is shown; upper limit per region, default 24 h (2026-11-21). [Platform DNS](dns.html) | Name resolution stays reachable during a network split | Immediate release after lease expiry |

## Security and cryptography

| Date | Decision | Rationale | Rejected |
|---|---|---|---|
| 2026-11-12 | **BSI TR-02102 is authoritative**, crypto profiles `bsi-strict` (default) and `compatible`; hybrid post-quantum key agreement from the first release. [Cryptography](cryptography.html) | Protection against "harvest now, decrypt later", traceable normative basis | Purely classical algorithms by default |
| 2026-11-12 | **Own post-quantum layer for WireGuard:** additional key from a hybrid TLS 1.3 channel; mandatory in profile `bsi-strict` since 2026-11-14, the target is an own TR-compliant IPsec underlay. [Network](network.html) | WireGuard alone is not TR-compliant; layer without an extra service | Rosenpass; IKE daemon as third-party component; WireGuard only in `compatible` |
| 2026-11-12 | **Platform root as k-of-n shares offline** in `bsi-strict`, not destroyed so that new regions remain possible. [Cryptography](cryptography.html) | No online root, no HSM requirement in the homelab | Destroying the root; HSM as mandatory |
| 2026-11-12 | **Own WebAuthn implementation**, ES256 only in the MVP. [Identity](identity.html) | No second crypto provider in the supply chain | Off-the-shelf WebAuthn library |
| 2026-11-12 | **Trust levels T0–T4** govern roles and placement; minimum levels depend on the operating profile; attestation (T4) from P2. [Security model](security-model.html) | Suitability from hardware evidence instead of self-reporting | Binding to the crypto profile |
| 2026-11-12 | **No login out of the box;** diagnostics via time-limited, recorded sessions, tier-0 SSH only with short-lived certificates after passkey sign-in. [OS image](os-image.html) | Traceable access without permanent credentials | Password login; permanently open SSH access |
| 2026-11-13 | **Central crypto interface:** all primitives via one module, only this module depends on the crypto library; new direct calls are CI errors. [Cryptography](cryptography.html) | Crypto agility and auditability in one place | Direct use of the library in every module |
| 2026-11-13 | **A single root helper service** with a fixed command set; the agent runs unprivileged, signing keys live in separate services. [Security model](security-model.html) | Smallest root attack surface, private WireGuard key never in the agent | Agent with root privileges; polkit rules |
| 2026-11-15 | **MCP clients:** client metadata may only be fetched from approved domains; an empty list means "off". [API-first](api-first.html) | Interoperability without an open SSRF surface | Completely open fetching |

## OS, boot and installation

| Date | Decision | Rationale | Rejected |
|---|---|---|---|
| 2026-11-12 | **cpOS: image-based OS from Debian 13 with mkosi**, `/usr` via dm-verity, A/B slots, signed UKI. [OS image](os-image.html) | Native Pi boot, the distribution's security team, a recipe is maintained instead of packages | Fedora CoreOS, Flatcar, Talos-like own OS, NixOS, Ubuntu Core, Buildroot; Yocto as fallback |
| 2026-11-12 | **TPM binding via a signed PCR policy.** [OS image](os-image.html) | Updates unlock without resealing, foreign kernels do not | Binding to fixed measurements |
| 2026-11-13 | **Secure Boot with the installation's own keys**, no shim/MOK escape; mandatory in profile `erhoeht`; network boot loader built and signed per installation. [Boot and adoption](boot-adoption.html) | No project-wide trust anchor, the operator holds the chain | Shared project anchor; MOK |
| 2026-11-12 | **Adoption with confirmation code:** 6 digits, in profile `erhoeht` 8 digits or 4 words; auto-adoption off by default; node identifier assigned by the platform (2026-11-13). [Boot and adoption](boot-adoption.html) | Protection against foreign nodes and man-in-the-middle | MAC match alone; identifier from hardware attributes |
| 2026-11-13 | **Discovery intake only via the boot service**; intake via the agent can be switched on per region (default off), blocked in `erhoeht`. [Boot and adoption](boot-adoption.html) | Untrusted input only in the sandboxed process | Agent as default intake |
| 2026-11-13 | **Initial setup without a passkey** via setup token and confirmation code, then a one-time invitation link for passkey registration under the final address. [Boot and adoption](boot-adoption.html) | Passkeys are only valid for the final name | Passkey before the portal address is fixed |
| 2026-11-14 | **A kernel oops leads to a reboot** in all profiles; the A/B boot counter catches loops. [OS image](os-image.html) | Defined state instead of continuing after a kernel error | Continuing after an oops |
| 2026-11-15 | **Installation without TPM 2.0 aborts**, except in profile `homelab`. [Conformity](conformity.html#homelab-schutzarten) | Regulated profiles remain unweakened | Passphrase fallback in all profiles |
| 2026-11-16 | **The installer only overwrites foreign data explicitly** (approval, named target device, warning in the dry run); setup only with a DNS name. [Boot and adoption](boot-adoption.html) | No data loss through operating errors; passkeys need a name | Silent overwriting; setup via IP only |

## Operating profiles

| Date | Decision | Rationale | Rejected |
|---|---|---|---|
| 2026-11-12 | **Two axes:** operating profile (`homelab`, `standard-c5`, `erhoeht`) × crypto profile; regulated profiles only with `bsi-strict`. [Compliance requirements](compliance-requirements.html) | Strictness as default without making homelab operation impossible | A single profile for all sizes |
| 2026-11-12 | **Profile `erhoeht`:** all nodes at least T3, critical roles T4 once attestation is available. [Security model](security-model.html) | Protection need "very high" for public authorities and critical infrastructure | Same minimum levels as `standard-c5` |
| 2026-11-12 | **`homelab` also with quarantine, staged rollout and encryption of data at rest.** [IT-Grundschutz modelling](it-grundschutz.html) | Possible without extra effort, hence default | Relaxed defaults in the homelab |
| 2026-11-23 | **Homelab without TPM 2.0: protection mode of the state partition selectable** (`keyfile` as default, `passphrase`, `none`); `keyfile` and `none` marked "insecure", trust level at most `basic`. [Conformity](conformity.html#homelab-schutzarten) | Older devices boot without console input, the limitation stays visible | Passphrase only; excluding homelab without TPM entirely |
| 2026-11-25 | **The hardening check classifies these protection modes as justified deviation (ABW) with the note "UNSICHER"**, not as FAIL. [Conformity](conformity.html) | Approved mode of operation, visible on the node; acceptance runs stay meaningful | Classification as FAIL |

## Supply chain and release

| Date | Decision | Rationale | Rejected |
|---|---|---|---|
| 2026-11-12 | **Two signing paths:** public transparency signature for releases and own offline keys (ECDSA P-384, TUF pattern) for the nodes' update chain. [Release signing](release-signing.html) | Nodes verify offline, without depending on internet services | A single signing path |
| 2026-11-12 | **Dependencies:** no LGPL libraries linked, MPL-2.0 only for build tools outside the artefacts. [Licence and governance](license-governance.html) | Clear licensing of the shipped binaries | Weak copyleft in runtime code |
| 2026-11-13 | **OpenSCAP reference ANSSI-BP-028** "intermediary" for all images, additionally "enhanced" in profile `erhoeht`. [Conformity](conformity.html) | Independent second opinion on the own hardening check | Own check only |
| 2026-11-15 | **Platform updates only by importing signed bundles**, distributed via at least two holders; the unit is the whole release as an A/B switch, rolling one node at a time, leader last, health gate with rollback. [Rollout controller](rollout.html) | Air-gap capable, no online requirement, controlled way back | Online fetching; package-by-package updates |
| 2026-11-16 | **Version format `MAJOR.MINOR.PATCH`**; update metadata of bundles transported offline is valid until the manifest expires; return only to the existing slot. [Release bundle](release-bundle.html) | Unambiguous comparisons, air-gap import, protection against downgrade | Calendar versions; short metadata validity |

## Licence and governance

| Date | Decision | Rationale | Rejected |
|---|---|---|---|
| 2026-11-12 | **Core under AGPL-3.0-or-later**; clients and SDKs Apache-2.0 OR MIT, documentation CC BY 4.0, examples MIT-0. [Licence and governance](license-governance.html) | Closes the SaaS gap, clients freely embeddable | Apache-2.0, MPL-2.0, GPL-3.0; EUPL-1.2 only as an option to examine |
| 2026-11-12 | **DCO instead of CLA**; organisational structure is deliberately out of scope. [Licence and governance](license-governance.html) | Low barrier to contribution, no transfer of rights | Contributor licence agreement |
| 2026-11-12 | **CRA working assumption: open-source steward**; the reporting process is built as if the obligation already applied. [Vulnerability management](vulnerability-management.html) | Prepared for the reporting obligations regardless of the role | Waiting for legal clarity |
| 2026-11-19 | **Alpha name BYOC** (Build Your Own Cloud); components keep the prefix `cp`; product name in the portal configurable, also cluster-wide (2026-11-22). [Vision](vision.html) | Catchy name; operators can name their portal themselves | Fixed name in the portal |

## CI and verification infrastructure

| Date | Decision | Rationale | Rejected |
|---|---|---|---|
| 2026-11-12 | **Tests without hardware virtualisation:** multi-node logic in containers, network boot individually in emulated VMs, end-to-end on real hardware. [OS image](os-image.html) | Runs on ordinary build machines | Requiring virtualisation-capable build servers |
| 2026-11-13 | **Exceptions to the parity check only with a tracked work package**, none for mutating operations until the MVP. [Conformity](conformity.html) | Parity stays enforceable | Blanket exceptions |
| 2026-11-13 | **Every guideline with an automated verification type needs a CI check;** CI-20 (recovery exercise) is new. [Conformity](conformity.html) | No guideline without a check | Guidelines by review only |
| 2026-11-29 | **CI on self-operated, open-source infrastructure**; every run executes the full check chain, without paid quotas. [Compliance by Design](compliance-by-design.html) | Independence from platform vendors, same checks locally and in CI | Hosted CI quotas |

How the decisions on profiles and checks are demonstrated technically is described on the page
[Conformity](conformity.html); the guidelines against which every new decision must be measured are in
[Compliance by Design](compliance-by-design.html).
