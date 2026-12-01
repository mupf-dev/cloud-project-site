title: Conformity
summary: How BYOC establishes and demonstrates regulatory conformity – guidelines, machine-readable policy rules, named CI checks with implementation status, hardening check on the node, image scan, release evidence and what the operating and crypto profiles guarantee.
group: konzept
order: 190
quelle: Concepts 65, 66, 68 and 102, compliance master data (guidelines, policy rules, CI checks) of the project repository
de: konformitaet
---

The pages [Compliance requirements](compliance-requirements.html), [IT-Grundschutz modelling](it-grundschutz.html) and
[Compliance by Design](compliance-by-design.html) describe **what** the platform has to fulfil and **by which rules** it is
designed. This page describes the other half: **how conformity is established technically and demonstrated continuously** –
from the pull request through the built image to the running node.

> **Note:** It is always the operator who is audited or certified, never the software. The platform provides secure
> defaults, checks and machine-readable evidence that an operator can take over into their ISMS. This page is not legal
> advice.

## The evidence chain

Every requirement passes through the same chain. A link without a successor counts as a gap.

| Stage | Content | Form |
|---|---|---|
| Framework | C5:2026, ISO/IEC 27001/27017, Grundschutz++, CRA, NIS2, GDPR, BSI TR-02102 and TR-03183 | sources with version |
| Requirement | `REQ-<block>-<no>` with priority and affected components | requirements catalogue |
| Guideline | CBD-01 to CBD-36, each with a verification type | structured data |
| Check | policy rules `CP-…` and named CI checks CI-01 to CI-20 | rules as data, automated runs |
| Evidence | check report per run, hardening report per image and node, SBOM, signatures | machine-readable, later also as OSCAL |

Two principles hold the chain together: **"evidence is part of the feature"** – a feature only counts as implemented once
it produces automatically generated evidence – and **"deviations are objects, not comments"**: where a rule is
deliberately not met, there is an entry in the deviation register with justification, compensation, approval and deadline.
A check that finds a deviation without a valid register entry fails. It also fails once a deadline has passed.

## Compliance-by-design guidelines

The 36 architecture guidelines are described in detail on the page [Compliance by Design](compliance-by-design.html). For
conformity, these properties matter most:

- **Secure by default:** the delivered state is the most secure setting that can be operated without additional hardware.
  Every relaxation is an audited API action.
- **Homelab fallback:** no security function may be secure only with data-centre infrastructure. Where that is not possible,
  there is a documented secure substitute – or an explicitly marked, less secure profile option.
- **Stricter wins, but configurable:** where frameworks differ, the stricter requirement is the default, as long as it can be
  switched off via a profile.

The guidelines are also maintained **as data**: per guideline a short text, the verification type and the responsible CI
checks. A dedicated rule ensures that **every guideline with an automated verification type** (per pull request, nightly or
per release) refers to at least one existing CI check. Since 2026-11-13 all guidelines are mapped; a missing mapping is an
error.

## Policy as code

The checks against source code, configuration and built artefacts are written as **machine-readable rules**. Each rule
states what it checks, which files are affected, with which severity (error or warning) it applies and which norm
references it contributes to: Grundschutz++, IT-Grundschutz Compendium 2023, ISO/IEC 27001 Annex A, CIS or ANSSI, BSI
guidelines, plus guideline, CI check and requirement ID. There are currently 37 rules in five groups:

| Group | Rules | What is checked (selection) |
|---|---|---|
| Cryptography (`CP-CRY`) | 9 | default profile is `bsi-strict`; hybrid post-quantum group first; TLS endpoints TLS 1.3 only via the profile provider; no hard-wired versions; crypto primitives only via the central crypto interface; only one module depends directly on the crypto library; operating profiles `standard-c5`/`erhoeht` only with `bsi-strict`; private key material only in justified places and never in the consensus log, logs or API types |
| Supply chain (`CP-SUP`, `CP-SEC`) | 7 | banned crypto libraries and weak hash functions; only the official package source; advisories, yanked versions, wildcard versions and binaries blocked; licence allowlist without copyleft for linked code; committed lockfiles; SBOM for all binaries; `unsafe` forbidden by default; no private key material in the repository |
| Services (`CP-SVC`) | 9 | baseline sandboxing of all platform services; no service runs as root except the one helper with a fixed command set; full sandbox and minimal capabilities for unprivileged services; boot service without access to node keys; execution only from the signed `/usr`; system call filters; AppArmor profiles in *enforce* mode |
| Image (`CP-IMG`) | 9 | minimal image without login, SSH, sudo and package manager; Secure Boot, signed dm-verity and signed PCR policy; kernel hardening via the command line; reproducible build from a pinned package snapshot without network; sysctl hardening profile; hardening report, OpenSCAP scan and SBOM of the built image |
| Master data (`CP-META`) | 3 | deviation register complete and without expired deadlines; guideline coverage; all references (CI check, guideline, requirement, Grundschutz++ citation, deviation) exist |

Every CI run produces an **evidence report in JSON** that links rules, result, findings and the associated CI checks. This
report is the precursor of the planned OSCAL export per release.

## Named CI checks

The guidelines are backed by 20 named checks. They run per pull request (PR), nightly (N) or as a release gate (R).
"Partial" means part of the check already runs automatically and the rest is in progress.

**Implementation status: 1 December 2026** – 2 implemented, 9 partial, 9 planned.

| ID | Check | Stage | Status |
|---|---|---|---|
| CI-01 | Parity of API, CLI, MCP and portal including permission parity, agent actor and out-of-band confirmation | PR, N | partial |
| CI-02 | Security lint of the API description (permission, effect, data class, untrusted and personal fields, step-up) | PR | partial |
| CI-03 | Generated tenant isolation tests and analysis of the authorisation policies | PR, N | planned |
| CI-04 | Audit completeness per mutating operation | PR | planned |
| CI-05 | Secret hygiene: scanner, deny rules, canary run, image scan | PR, N, R | partial |
| CI-06 | Dependencies: licences, ban lists, sources, advisories, lockfiles | PR | implemented |
| CI-07 | Crypto conformity: lint incl. key export, handshake matrix per profile, hybrid share, HSTS | PR, N | partial |
| CI-08 | Release evidence: SBOM/CBOM, signature, provenance, update metadata, rebuild | R | partial |
| CI-09 | Compliance mapping: coverage, catalogue pin, deviation register, OSCAL validation | PR | partial |
| CI-10 | Secure defaults of a fresh installation (policy as code) | N | partial |
| CI-11 | Control-plane simulation and invariants, including no private key in the consensus log, logs or the API | PR, N | partial |
| CI-12 | Fuzzing register and nightly run | PR, N | partial |
| CI-13 | Rules for `unsafe` | PR | implemented |
| CI-14 | Threat model lint | PR | planned |
| CI-15 | Documentation lint: mandatory "Security & Compliance" section, cited IDs exist | PR | planned |
| CI-16 | Confirmation and step-up tests | PR | planned |
| CI-17 | Egress and telemetry check of an unconfigured installation | N | planned |
| CI-18 | Portal: Content Security Policy without inline scripts, no tenant HTML | PR | planned |
| CI-19 | Crypto-erasure without key residue | N, R | planned |
| CI-20 | Recovery exercise: test restore of a test cell from encrypted backup without a living platform | N | planned |

Exceptions in the parity check (CI-01) are only allowed with a tracked work package; for mutating operations no exceptions
are allowed until the MVP. CI-20 becomes mandatory once the platform's backup function is in place.

## Hardening check on the node

The OS image contains a **hardening check** (`hardening-check`) that runs in the live system – in CI inside the freshly
built image booted in a virtual machine, in operation on every node. It covers around 90 checkpoints in the areas boot and
integrity, kernel, sysctl, modules, mount points, file permissions, accounts and login, software and services, service
sandboxing and logging. Each line of the report links a checkpoint with the requirement (IT-Grundschutz SYS.1.3,
Grundschutz++, CIS benchmark for Debian), the target, the measured actual value and a classification:

| Classification | Meaning |
|---|---|
| **PASS** | target met |
| **ABW** | justified deviation (German *Abweichung*): the target is deliberately not met, the justification is in the report, a valid entry in the deviation register is mandatory |
| **FAIL** | target not met and no approved deviation |
| **N/A** | structurally not applicable, such as package-manager controls in an image without a package manager |
| **OFFEN** | known open item (German for *open*), assigned to a planned work package |

The check only succeeds without FAIL. Images with a test or lab profile deliberately produce a FAIL and can therefore
never be shipped. A policy rule evaluates the report of the built image: no FAIL, and every ABW line must match a register
entry. On the node, the hardening state can be queried via the API.

Classification as ABW is **not a silent pass**: it requires an approval with a deadline and remains visible in the report
and in the compliance export. For profile options that the operator chooses deliberately (see below), the actual-value
column additionally carries the note "UNSICHER" (*insecure*).

## Image scan and image evidence

In addition to its own hardening check, every image is checked by an **independent tool** as a second opinion:
**OpenSCAP** with the ComplianceAsCode content for Debian 13. The reference profile is **ANSSI-BP-028 "intermediary"** for
all images; images for the operating profile `erhoeht` are additionally checked against **"enhanced"**. The scan runs in a
separate container against the image content and, for runtime values such as kernel parameters, additionally in the booted
image. Remaining findings must be assigned to a registered deviation, otherwise the result is red.

Every image also receives an **SBOM in CycloneDX format** in which every component carries package URL, licence, hash and
supplier (fields according to BSI TR-03183-2), and the repository is checked for committed key material. The structure and
hardening of the image are described in [OS image](os-image.html).

## Release signing and reproducibility

Release evidence is the gate before every publication (CI-08):

- **Signature:** the nodes' update chain is signed with offline keys following the TUF pattern; nodes verify offline against
  the root embedded in the image (see [Release signing](release-signing.html)).
- **Reproducibility:** an independent rebuild in different paths and at a different time must yield bit-identical binaries
  and SBOMs; the image is built from a pinned package snapshot without network access.
- **SBOM and VEX:** CycloneDX and SPDX per component, plus VEX statements on the exploitability of known vulnerabilities (see
  [Vulnerability management](vulnerability-management.html)).
- **Bundles:** updates are imported as signed bundles that can be transported offline (see
  [Release bundle](release-bundle.html)).

## Operating and crypto profiles {#profile}

Conformity is not equally strict for every installation. Two independent axes determine which guarantees apply. The
regulated operating profiles are only permitted with the crypto profile `bsi-strict` – this is validated in code.

### Operating profiles

| Guarantee | `homelab` | `standard-c5` | `erhoeht` |
|---|---|---|---|
| Target group | private, lab, getting started | hosting providers, companies | public authorities, critical infrastructure |
| Crypto profile | `bsi-strict` (default) or `compatible` | `bsi-strict` only | `bsi-strict` only |
| Quarantine of new nodes, staged rollout, encryption of data at rest | yes | yes | yes |
| TPM 2.0 for disk installation | recommended; without TPM a selectable protection mode (see below) | mandatory, otherwise abort | mandatory, otherwise abort |
| Critical roles (voter, key management, identity, cell CA) | lower trust levels too, with a visible warning | at least T3, with attestation T4 | T4 (until then T3 with warning) |
| Other nodes | any | according to role rules | at least T3 |
| Secure Boot with own keys | where the firmware allows | where the firmware allows | mandatory |
| OpenSCAP reference | ANSSI-BP-028 intermediary | intermediary | intermediary and enhanced |
| DNSSEC for platform zones | off by default | on by default | on by default |
| Provenance for AI models | warning | mandatory | mandatory |
| In addition | adoption window for several devices permitted | just-in-time administration, key splitting, non-repudiation | longer confirmation code for adoption, no discovery intake via the agent, two-node operation always confirms on both data nodes |

The protection needs behind the profiles are shown in [IT-Grundschutz modelling](it-grundschutz.html); trust levels T0 to
T4 are explained in the [Security model](security-model.html).

### Crypto profiles

`bsi-strict` is the default and follows BSI TR-02102: TLS 1.3 without 0-RTT, hybrid post-quantum key agreement, ECDSA
signatures, AES-256; the WireGuard underlay only runs with the additional post-quantum layer. `compatible` allows
additional algorithms for legacy clients and devices without AES acceleration and is visible in the compliance report as a
deliberate decision. Details are in [Cryptography](cryptography.html).

### Homelab: protection modes of the state partition {#homelab-schutzarten}

A node's state partition is normally encrypted with LUKS2 and bound to the TPM 2.0. Many older homelab devices have no
usable TPM 2.0. For this case the operating profile `homelab` – and **only** this profile, **only** without TPM 2.0 and
only for an installation to disk – offers a choice of protection mode. Decided on 2026-11-23.

| Protection mode | Effect | Marking |
|---|---|---|
| `tpm` | LUKS2, unlocked via the TPM against a signed PCR policy | default whenever a TPM 2.0 is present |
| `keyfile` | LUKS2 with a random key file on the EFI partition of the same disk; the node boots without input, a passphrase serves as fallback | **default without TPM 2.0 in the `homelab` profile**; marked "insecure" |
| `passphrase` | LUKS2, passphrase entry at the console on every boot, also after updates | note in the plan; the node visibly waits for unlocking |
| `none` | no encryption of the state partition | marked "insecure" |

For `keyfile` and `none`: **whoever has the disk has the state.** The platform makes this visible in several places. The
setup plan shows a warning, and the node carries a dedicated status condition. Its trust level is capped at `basic` (T1) at
most, so the placement rules of the security model apply automatically, for example for workloads that need protection.
The hardening check lists the protection mode as ABW with the note "UNSICHER", not as FAIL. It is an approved mode of
operation, not an error.

For `keyfile` there is a way back: the action "remove key file" (with dry run and audit entry) deletes the file and the key
slot, after which the node unlocks with the passphrase. For `none`, the only way back is a reinstallation. On devices
**with** a TPM 2.0, an unencrypted state partition is never accepted; booting then fails closed. The target for devices
without a TPM is network-bound unlocking by trusted nodes of the cell.

## Relation to the frameworks

| Framework | Contribution of the platform | Typical evidence |
|---|---|---|
| **BSI C5:2026** | technical basic criteria as the yardstick for defaults and functions, e.g. tenant separation, supply chain, post-quantum cryptography | profile `standard-c5`, check reports, shared responsibility matrix |
| **ISO/IEC 27001/27017** | structure of the requirements catalogue; every policy rule names Annex A controls | rule references in the evidence report |
| **IT-Grundschutz / Grundschutz++** | modelling of the "platform" sub-scope; hardening according to SYS.1.3 and KONF requirements | hardening report, Grundschutz++ citations per rule, OSCAL (planned) |
| **NIS2 / BSIG** | building blocks for operators' risk management measures: logging, vulnerability and patch management, cryptography, access control | audit log, update state per node, check reports |
| **Cyber Resilience Act** | product obligations: secure defaults, vulnerability handling, reporting process, SBOM, update integrity | SBOM/VEX, signed and reproducible releases, security policy |
| **GDPR** | privacy by default, no telemetry without opt-in, crypto-erasure, marked personal fields | egress check (planned), erasure certificates |
| **BSI TR-02102** | authoritative for all cryptographic algorithms | crypto rules, handshake matrix, crypto inventory |
| **BSI TR-03183** | mandatory SBOM fields | SBOM per binary and image |
| **CIS, ANSSI-BP-028** | check frameworks for hardening the OS image | hardening report, OpenSCAP result |

Which frameworks apply with which relevance and how conflicts are resolved is described in
[Compliance requirements](compliance-requirements.html). The decisions behind profiles and checks can be traced in the
[Decision log](decisions.html).
