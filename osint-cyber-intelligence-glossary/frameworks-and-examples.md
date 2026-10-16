<a id="top"></a>

# Frameworks & Investigative Examples

**16 framework and taxonomy sections · 15 worked examples · Evidence register template**

Use these models and examples alongside the glossary to compare concepts and interpret evidence.

[Start here](README.md) · [OSINT & Cyber Intelligence Glossary](glossary.md) · [Acronyms](acronyms.md) · [References](references.md)

---

## Contents

[Frameworks & taxonomies](#frameworks) · [Worked examples](#worked-examples) · [Evidence register](#evidence-register)

<details>
<summary>Browse all frameworks and examples</summary>

**Frameworks and taxonomies**

- [F1. Master subject taxonomy](#framework-1)
- [F2. Intelligence taxonomy: collection versus analytical level](#framework-2)
- [F3. MITRE ATT&CK Enterprise tactics — v20 checked October 2026](#framework-3)
- [F4. Diamond Model and kill-chain representations](#framework-4)
- [F5. Structured threat intelligence: STIX/TAXII and MISP](#framework-5)
- [F6. FIRST TLP 2.0 handling categories](#framework-6)
- [F7. Vulnerability priority: distinct measurement questions](#framework-7)
- [F8. Digital-forensic evidence-handling lifecycle](#framework-8)
- [F9. OSINT input-entity taxonomy for pivots](#framework-9)
- [F10. Analytic confidence and source reliability](#framework-10)
- [F11. Deep-research and intelligence-analysis operating procedure](#framework-11)
- [F12. Threat actor taxonomy — separate attributes, never force one label](#framework-12)
- [F13. Privacy and lawful investigative collection classes](#framework-13)
- [F14. Security telemetry and detection schema examples](#framework-14)
- [F15. Persistent confusion checklist](#framework-15)
- [F16. Reference investigation object model](#framework-16)

**Worked examples**

- [Example 1: Domain-to-infrastructure pivot without over-attribution](#example-1)
- [Example 2: The same handle on two sites](#example-2)
- [Example 3: A dramatic post is not a primary source](#example-3)
- [Example 4: Vulnerability priority is not a single score](#example-4)
- [Example 5: Attribution from a malware family](#example-5)
- [Example 6: DFIR timestamps conflict](#example-6)
- [Example 7: Original media versus a social screenshot](#example-7)
- [Example 8: Threat hunting without alert dependence](#example-8)
- [Example 9: The dark-web listing](#example-9)
- [Example 10: Blockchain cluster heuristic](#example-10)
- [Example 11: Prompt injection during automated research](#example-11)
- [Example 12: Corporate ownership through layered registries](#example-12)
- [Example 13: Multiple reports repeating one claim](#example-13)
- [Example 14: Mapping a real incident to ATT&CK](#example-14)
- [Example 15: Evidence collection under cloud ephemerality](#example-15)

</details>

<a id="frameworks"></a>

## Frameworks and taxonomies


These are **not interchangeable taxonomies**. An attacker-behavior model does not describe technical weaknesses in the same way as a vulnerability catalog; a handling label does not indicate source trustworthiness. See the original specifications in the [Source Register](references.md#source-register).

<a id="framework-1"></a>

### F1. Master subject taxonomy

| Layer | Core question | Representative subdomains | Typical output |
|---|---|---|---|
| Intelligence direction | Why are we investigating? | PIR, SIR, authorization, risk, stakeholders | Collection plan |
| Discovery and collection | What do available sources say? | Search, public registers, archives, APIs, HUMINT, media, DNS | Captured observations |
| Identity and entity resolution | What refers to the same real-world entity? | Names, handles, corporate IDs, infrastructure links | Entity graph with confidence |
| Evidentiary assessment | Which claims survive verification? | Provenance, original records, corroboration, falsification | Evidence register |
| Threat modeling | Who might act, how, against what? | Actors, motives, TTPs, vulnerabilities, environment | Competing threat hypotheses |
| Technical reconstruction | What actually happened? | DFIR, host logs, RAM, packets, cloud audit, timelines | Incident timeline |
| Detection and response | What should defenders observe or do? | SIEM, YARA/Sigma, EDR, hunting, IR, containment | Tested detection / response |
| Decision and dissemination | What does it mean and what next? | Confidence, scenarios, indicators and warning, TLP | Assessed report |
| Governance and protection | What may we lawfully collect or disclose? | Privacy, proportionality, OPSEC, retention | Handling decision |

<a id="framework-2"></a>

### F2. Intelligence taxonomy: collection versus analytical level

| Axis | Categories | Common pitfall |
|---|---|---|
| Collection discipline | OSINT, HUMINT, SIGINT, GEOINT, FININT, MASINT, TECHINT | Mistaking a source type for an analytic conclusion |
| Analytical horizon | Strategic, operational, tactical, technical | Conflating technical IOC detail with strategic intelligence |
| Information maturity | Raw data → observation → reported claim → corroborated fact → inference → assessment | Calling a single unverified post “intelligence” |
| Source access | Public, authenticated/permissioned, proprietary, classified | Publicly reachable does not mean free to redistribute |
| Product form | Alert, watchlist, advisory, profile, assessment, estimate, forecast | Omitting uncertainty and source dates |
| Dissemination | Recipient-specific policy, contractual/legal restrictions, FIRST TLP 2.0 | Treating a TLP label as a security classification |

<a id="framework-3"></a>

### F3. MITRE ATT&CK Enterprise tactics — v20 checked October 2026

The live Enterprise matrix as checked on **2026-10-16** includes **15 tactical categories**. The October 13, 2026 release is v20. These are *why* an adversary uses techniques, rather than a claim that every operation follows a fixed linear order. [R05], [R06].

| # | Tactic | Guiding question |
|---:|---|---|
| 1 | Reconnaissance | What can the actor learn about the target? |
| 2 | Resource Development | What resources can the actor prepare or acquire? |
| 3 | Initial Access | How could the actor establish an entry point? |
| 4 | Execution | How could unauthorized code run? |
| 5 | Persistence | How could access survive interruption? |
| 6 | Privilege Escalation | How could authority increase? |
| 7 | Stealth | How could malicious activity remain inconspicuous? |
| 8 | Defense Impairment | How could protective or detection mechanisms be degraded? |
| 9 | Credential Access | How could secrets and authentication material be acquired? |
| 10 | Discovery | What can the actor learn inside the environment? |
| 11 | Lateral Movement | How could the actor reach other systems? |
| 12 | Collection | What data can be assembled for objectives? |
| 13 | Command and Control | How can compromised resources receive instructions? |
| 14 | Exfiltration | How could data leave the environment? |
| 15 | Impact | How could operations, integrity, or availability be harmed? |

**Version trap:** Older diagrams may group relevant activities under “Defense Evasion” or show fewer tactics. Preserve the ATT&CK release identifier when sharing matrices, detections, or historical coverage.

#### ATT&CK, D3FEND, ATLAS, CWE, CAPEC, and CVE

| System | Primary object | Intended question | Do not confuse with |
|---|---|---|---|
| MITRE ATT&CK | Tactic / technique / sub-technique / group / software | How is adversary behavior observed? | A universal actor attribution proof |
| MITRE D3FEND | Defensive technique / artifact ontology | Which defensive mechanisms can address behaviors? | A mandatory control framework |
| MITRE ATLAS | AI-system adversary tactic and technique | How are AI systems and workflows attacked or misused? | A generic LLM leaderboard |
| CWE | Weakness class | What kind of design or implementation weakness exists? | A specific CVE record |
| CAPEC | Attack-pattern class | What generalized attack pattern uses weaknesses? | A log of actual exploitation |
| CVE | Identified vulnerability record | Which disclosed vulnerability is referenced? | Its severity, exploit probability, or patch status |
| NVD | Enriched CVE-related records | What additional affected-platform/severity data are available? | The originating product vendor |

<a id="framework-4"></a>

### F4. Diamond Model and kill-chain representations

The Diamond Model treats an intrusion *event* as a relationship among four features:

```mermaid
flowchart TD
    A[Adversary] --- C[Capability]
    A --- I[Infrastructure]
    C --- V[Victim]
    I --- V
```

**Interpretation:** Shared infrastructure can connect two events, but does not prove they share the same adversary. Alternative explanations include hosting reuse, purchased access, and false flags.

The classic seven-stage **Cyber Kill Chain** is:

`Reconnaissance → Weaponization → Delivery → Exploitation → Installation → Command & Control → Actions on Objectives`

It is a teaching and analysis model, **not** a claim that all attacks are linear or pass through each stage.

The **Pyramid of Pain**, in a simplified low-to-high operational cost ordering, includes:

`Hashes → IP addresses → Domain names → Network/host artifacts → Tools → TTPs`

This is a conceptual prioritization, not a calibrated cost model. Behavior-level detection can be more durable than blocking a single short-lived hash.

<a id="framework-5"></a>

### F5. Structured threat intelligence: STIX/TAXII and MISP

| Component | Function | Example |
|---|---|---|
| STIX SDO | Threat-related semantic entity | Campaign, indicator, intrusion set, identity, malware |
| STIX SCO | Technical observable entity | IP address, domain, file, process, URL |
| STIX SRO | Relationship or sighting | “intrusion-set uses malware”, observed indicator sighting |
| STIX pattern | Machine-readable condition | Match a domain or hash within specified object properties |
| STIX Bundle | Exchange container | Package of objects without automatically asserting common provenance |
| TAXII API root | Server API scope | Root endpoint describing TAXII resources |
| TAXII collection | Group of objects available by API | Maintained partner CTI feed |
| MISP event | Container for shared threat data | Incident-related attributes and objects |
| MISP taxonomy | Classification vocabulary | Confidence, handling, or thematic tags |
| MISP galaxy | Contextual cluster framework | Actor, malware, campaign or other knowledge group |

**Illustrative relation (not an allegation):**

`source report → observed data → indicator → detection rule → sighting → validated incident → assessed campaign`

At each transition, evidence and time matter. [R09], [R10], [R27].

<a id="framework-6"></a>

### F6. FIRST TLP 2.0 handling categories

| Marking | Meaning in practice | Important limitation |
|---|---|---|
| `TLP:RED` | Disclose only to participants of the original exchange | Not suitable for forwarding |
| `TLP:AMBER+STRICT` | Sharing limited to recipient organization | Designation within TLP 2.0, not a separate fifth color |
| `TLP:AMBER` | Limited sharing in recipient organizations and clients on need-to-know basis | Not for uncontrolled public posting |
| `TLP:GREEN` | May share within the community | Not through publicly accessible channels |
| `TLP:CLEAR` | No TLP-specific distribution restrictions | Copyright, privacy, contract, and law still apply |

The four base TLP colors are **RED, AMBER, GREEN, CLEAR**; `AMBER+STRICT` is a permitted restrictive designation. **TLP v1.0 `WHITE` is deprecated** in v2.0. Refer to [R11] for the normative boundaries.

<a id="framework-7"></a>

### F7. Vulnerability priority: distinct measurement questions

| Item | What it represents | Typical interpretation |
|---|---|---|
| CVE | A stable identifier for a vulnerability | Identity, not severity |
| CWE | Class of underlying weakness | Root-cause category |
| CVSS 4.0 | Standardized technical severity characteristics | 0–10 severity **score with vector** |
| EPSS | Probability of exploitation observed in the wild over the following 30 days | Model probability, not technical severity |
| CISA KEV | Catalog inclusion based on evidence of exploitation in the wild | Strong exploitation-prioritization signal |
| SSVC | Decision tree tailored to stakeholder role and urgency | Recommended action category, not another severity score |
| CSAF | Machine-readable security advisory | Product and vulnerability coordination |
| VEX | Product-specific affectedness status | “Not affected” must be tied to asserted scope and justification |

CVSS 4.0 has four metric groups: **Base, Threat, Environmental, Supplemental**. The Supplemental group provides context but does not directly change the computed severity score. Naming conventions include `CVSS-B`, `CVSS-BT`, `CVSS-BE`, and `CVSS-BTE`. [R12], [R13], [R14], [R15].

<a id="framework-8"></a>

### F8. Digital-forensic evidence-handling lifecycle

```mermaid
flowchart LR
    A[Identify] --> B[Preserve]
    B --> C[Collect / Acquire]
    C --> D[Examine]
    D --> E[Analyze]
    E --> F[Report / Present]
    F --> G[Review and improve]
```

| Stage | Required record | Frequent failure |
|---|---|---|
| Identify | Asset/source, legal authority, relevance | Unclear scope |
| Preserve | Custody, source state, clocks, preservation action | Overwriting volatile evidence |
| Acquire | Tool version, method, timestamps, acquisition hashes | Unverified or undocumented extraction |
| Examine | Extraction steps, parsing settings, known limitations | Treating a parser artifact as ground truth |
| Analyze | Hypotheses, alternate explanations, timeline reconciliations | Mistaking correlation for causation |
| Report | Exact findings, confidence, methods, error sources | Unsupported attribution |
| Review | Reproducibility, lessons learned, retention policy | Inability to reconstruct steps |

**Important update:** NIST SP 800-61 Rev. 3 (April 2025) connects incident response to the six NIST CSF 2.0 Functions: **Govern, Identify, Protect, Detect, Respond, Recover**, rather than relying only on the older standalone four-phase incident-handling depiction. NIST SP 800-86 and RFC 3227 remain useful historical forensic references; apply current organizational policy and law. [R02], [R03], [R04], [R22], [R23].

<a id="framework-9"></a>

### F9. OSINT input-entity taxonomy for pivots

| Starting point | Common lawful pivots | Required check |
|---|---|---|
| Domain | DNS, RDAP, CT logs, archives, websites, hosting | Ownership timing and shared infrastructure |
| IP / ASN | RDAP, BGP, reverse DNS, passive observations | Dynamic assignment and provider intermediaries |
| Organization | Registers, filings, tenders, employment and public websites | Legal entity versus similarly named company |
| Public professional account | Public posts, verified employment, official profiles | Usernames and pictures are nonunique |
| Document | Publisher site, content, hashes, file metadata | Original versus repost/recompression |
| Image or video | Prior appearances, landmarks, shadows, capture context | Exact file provenance and timestamps |
| CVE | Vendor advisory, CWE, CVSS, EPSS, KEV, patch status | Product version and actual exposure |
| File hash | Original artifact, sandbox, malware family, detections | Shared or benign file collision of *meaning* |
| Onion service | Official/source captures, threat reporting, history | Clone pages, scams, wrong service identity |
| Blockchain address | On-chain transactions, entity labels, exchange records | Address ≠ legal person without corroboration |

**FOSS discovery hub (not an endorsement):** The live catalogue at [R30] organizes public-source implementation repositories by categories; [R31] groups by target input, [R32] tracks emerging projects, and [R33] covers agentic OSINT/MCP workflows. Check each project's source, license, maintenance, network behavior, and terms before operational use.

<a id="framework-10"></a>

### F10. Analytic confidence and source reliability

**Source reliability** answers *“How well placed and historically dependable is the source?”*  
**Information credibility** answers *“How well supported is this particular claim?”*  
**Analytic confidence** answers *“How strong is the overall judgment given evidence, reasoning, and gaps?”*  
**Probability** answers *“How likely is the event or proposition?”*

A reliable source can be wrong on a specific observation; a weak source can occasionally report a true fact. A repeated assertion from copied reports remains **one underlying evidentiary stream**.

| Label | Appropriate reporting treatment |
|---|---|
| Verified fact | Directly supported by inspectable evidence with resolved material identity and timing |
| Reported claim | Attribute to the speaker/source and do not silently convert into fact |
| Inference | Show the evidence and logical link |
| Hypothesis | State expected confirming **and disconfirming** observations |
| Conflict | Present both claims, their sources, and possible reasons for disagreement |
| Unknown | Record the gap and what an authorized, sensitive search could establish |
| High confidence | Multiple reliable, sufficiently independent lines; strong logic and few key gaps |
| Moderate confidence | Useful evidence but meaningful gaps or source limitations |
| Low confidence | Limited, indirect, conflicted, or difficult-to-verify evidence |

A confidence word is **not** a numerical probability unless a project explicitly defines that calibration.

<a id="framework-11"></a>

### F11. Deep-research and intelligence-analysis operating procedure

```mermaid
flowchart TD
  PIR[Define PIR / decision] --> PLAN[Plan questions / authorities / sources]
  PLAN --> SEARCH[Search primary and independent source types]
  SEARCH --> CAPTURE[Capture provenance and timestamps]
  CAPTURE --> PIVOT[Extract entities and pivot]
  PIVOT --> VERIFY[Verify originals and identity]
  VERIFY --> HYP[Compare rival hypotheses]
  HYP --> FALSIFY[Search for contradictions]
  FALSIFY --> SAT[Assess coverage and diminishing returns]
  SAT --> REPORT[Report findings, caveats, gaps and actions]
  SAT -->|material gaps| SEARCH
```

**Minimum research record fields:** `case_id`, `PIR`, `SIR`, `collection_time_utc`, `source_url`, `source_type`, `publication_date`, `event_date`, `archive_date`, `content_digest`, `observation`, `claim`, `source_reliability`, `claim_credibility`, `independence`, `hypothesis`, `alternative`, `confidence`, `handling_rule`, `analyst`, `reproduction_steps`, `status`.

**Collection status vocabulary:** `CHECKED`, `PARTIAL`, `NOT FOUND`, `NO ACCESS`, `NOT CHECKED`, `NOT APPLICABLE`. **“Not found” is not “does not exist.”**

<a id="framework-12"></a>

### F12. Threat actor taxonomy — separate attributes, never force one label

| Dimension | Example classes | Evidence caution |
|---|---|---|
| Primary motive | Financial, espionage, ideological, disruption, coercion, unknown | Public statements may deceive |
| Relationship | Independent, state-nexus, criminal affiliate, insider, unknown | Shared tactics do not prove sponsorship |
| Capability | Commodity tooling, specialized tooling, advanced access, unknown | Tool choice alone is weak capability evidence |
| Access method | Phishing, exposed service, supplier access, credentials, insider | Access method may be outsourced |
| Operating style | Opportunistic, focused, persistent, episodic | Campaign-dependent, not an immutable identity |
| Confidence | High, moderate, low, unresolved | Explicitly separate source trust and attribution confidence |

<a id="framework-13"></a>

### F13. Privacy and lawful investigative collection classes

| Collection class | Examples | Risk or control |
|---|---|---|
| Public first-party | Official company website, government register, vendor advisory | Verify provenance and reuse conditions |
| Public third-party | Reporting, discussion threads, commercial indexes | Corroborate originals and correct errors |
| Authenticated with permission | Authorized dashboards, user-approved records | Limit scope, retention, and sharing |
| Sensitive public information | Leaked data, intimate details, private identifiers | Public access does not cancel privacy duties |
| Active technical testing | Probe, scan, exploit, simulated attack | Authorization and rules of engagement required |
| Compelled disclosure | Court order, regulator access, lawful process | Jurisdiction-specific legal controls |
| Classified/restricted | Government or contractual sensitive material | Handle through authorized systems only |

<a id="framework-14"></a>

### F14. Security telemetry and detection schema examples

| Domain | Relevant evidence classes | Typical question |
|---|---|---|
| Identity | Sign-ins, token issue/refresh, MFA, role changes | Who authenticated and under which conditions? |
| Endpoint | Process creation, file writes, persistence, memory | What executed and what did it change? |
| Network | DNS, proxy, flows, PCAP, TLS | Which communication paths were used? |
| Cloud | API logs, object access, workload events | What control-plane or data-plane activity occurred? |
| Email | Headers, attachment digests, mailbox rules | How did a message arrive and what did it trigger? |
| OT/ICS | PLC changes, historian readings, engineering actions | Was process control or safety affected? |
| Threat intelligence | Sightings, indicators, actor reports, technique links | Does evidence support a meaningful threat link? |

<a id="framework-15"></a>

### F15. Persistent confusion checklist

| Do not equate | Why the distinction matters |
|---|---|
| Deep web = dark web | Most unindexed content is ordinary and not part of anonymity overlays |
| Internet IP = person's physical location | Geolocation and shared NAT rarely establish device/person position |
| Same username = same person | Handle collisions and impersonation occur |
| Same malware = same attacker | Tooling is sold, shared, stolen, and reused |
| Same hosting IP = same organization | Shared infrastructure, CDNs, and providers create co-tenancy |
| IOC match = malicious incident | Indicators require timeframe, context, and verification |
| CVSS high = exploitation observed | Severity is not the same as exploit probability or KEV presence |
| EPSS = CVSS | Statistical prediction and technical severity are different constructs |
| TLP = classification | TLP is a dissemination protocol, not a national secrecy scheme |
| OSINT = legal by default | Public accessibility does not override data-protection or computer-misuse law |
| Screenshot = original evidence file | Screenshots may omit original metadata and alter bytes |
| EXIF says GPS = GPS is true | Metadata can be edited, stripped, or inherited |
| C2PA absent = fake | No provenance credential is not proof of manipulation |
| C2PA present = every assertion true | Signatures support provenance claims, not global truth |
| Hash match = complete attribution | Hashes identify bytes, not operators |
| APT name = legally identified group | Vendor clusters and aliases are analytically contested |
| Unknown = false | Uncollected or unavailable evidence preserves uncertainty |
| Data copied by ten sites = ten sources | Syndication is not independent corroboration |
| AI answer with citations = verified finding | Every citation must be checked against its original content |
| A model's high confidence tone = calibrated probability | Fluency has no direct evidentiary value |
| Attack model stage = confirmed historical event | A taxonomy category is not proof an action occurred |

<a id="framework-16"></a>

### F16. Reference investigation object model

This model is **illustrative and non-normative**. It can guide case databases without replacing STIX, W3C PROV, or formal chain-of-custody procedures.

```mermaid
erDiagram
  CASE ||--o{ REQUIREMENT : contains
  CASE ||--o{ CLAIM : evaluates
  SOURCE ||--o{ OBSERVATION : yields
  OBSERVATION }o--o{ CLAIM : supports_or_challenges
  CLAIM }o--o{ HYPOTHESIS : bears_on
  ENTITY ||--o{ OBSERVATION : appears_in
  CLAIM ||--o{ CITATION : references
  SOURCE ||--o{ CITATION : is_cited_by
  EVIDENCE_ITEM ||--o{ TRANSFORMATION : processed_by
```

*Design rule:* Relationships should carry a type, timeframe, confidence, and citation. Inference edges must not be silently converted into ownership, guilt, or a confirmed causal connection.



<a id="worked-examples"></a>
## Worked examples and field notes

These examples use **fictional, non-actionable observations** to illustrate terminology and verification. They do not allege wrongdoing by any real entity.

<a id="example-1"></a>

### Example 1: Domain-to-infrastructure pivot without over-attribution

An analyst observes `research-example.test` in an archived report. A historical passive-DNS record maps it to a shared cloud address; a certificate record reveals another hostname.

- **Observation:** A domain had an apparent infrastructure relation during a bounded time interval.
- **Hypothesis:** Both names may have shared a tenant, service, operator, or compromised platform.
- **Disconfirmation:** Provider records or archive timestamps could show unrelated tenants and sequential IP reuse.
- **Do not report:** “The domains are operated by the same attacker” solely from a shared address.
- **Report:** The observed relation, timestamp, source, shared-hosting caveat, and recommended next lawful verification.

<a id="example-2"></a>

### Example 2: The same handle on two sites

Two accounts use an identical handle. One has a matching avatar, but one profile was created years later and biographies conflict.

- Treat **handle reuse** and **avatar similarity** as candidate identifiers, not legal-identity proof.
- Resolve chronologies, self-links, stable account IDs, and independent first-party context.
- Document plausible **homonyms**, **impersonation**, and **reused images** as competing explanations.
- Avoid aggregation of unrelated private contact details or home addresses.

<a id="example-3"></a>

### Example 3: A dramatic post is not a primary source

A viral thread claims a company was breached, citing a screenshot allegedly taken from a criminal forum.

- The thread is a **secondary claim**, the screenshot a **derivative media artifact**.
- Seek an original forum capture or verified company, regulator, vendor, or responder record.
- Separate **breach occurrence**, **claimed stolen volume**, **extortion listing**, and **confirmed exposure**.
- Record event, alleged publication, archival, and researcher access dates separately.

<a id="example-4"></a>

### Example 4: Vulnerability priority is not a single score

A vulnerability has a high CVSS Base score, modest EPSS probability, no current KEV listing, and high business criticality.

- **CVSS:** Describes severity characteristics.
- **EPSS:** Models probability of near-term exploitation; percentile and probability differ.
- **KEV:** Answers whether CISA has cataloged exploitation evidence, not whether all unlisted CVEs are safe.
- **Environment:** Exposure, compensating controls, mission importance, and exploit prerequisites influence decisions.
- **SSVC:** Can formalize action recommendations for a particular stakeholder.

<a id="example-5"></a>

### Example 5: Attribution from a malware family

A defender finds malware associated publicly with a named intrusion set.

- A sample-family match supports **capability similarity**, not unique operator identity.
- Check infrastructure time overlap, operational sequence, targeting, code provenance, and independent reports.
- Alternative hypotheses: copied builder, resold tooling, shared affiliate, planted indicator.
- Publish an **attribution assessment** only at an evidence-supported confidence level.

<a id="example-6"></a>

### Example 6: DFIR timestamps conflict

An endpoint event appears at 11:00 local time while a cloud audit record appears at 09:02 UTC.

- Validate timezone offset, daylight-saving change, and clock skew before creating an event sequence.
- Preserve original timestamp strings and record every normalization.
- Distinguish **event time**, **log ingestion time**, **acquisition time**, and **report publication**.
- Avoid causality claims based solely on near-coincident timestamps.

<a id="example-7"></a>

### Example 7: Original media versus a social screenshot

A shared photograph appears to show geographic EXIF coordinates, but the investigator has only a screenshot.

- A screenshot does not preserve the original file's full metadata, bytes, or sensor characteristics.
- Record whether evidence is a screenshot, thumbnail, downloaded derivative, or original file.
- Validate location using independent landmarks or original provenance where authorized.
- Lack of C2PA metadata alone does not prove synthetic origin; C2PA presence alone does not prove scene truth.

<a id="example-8"></a>

### Example 8: Threat hunting without alert dependence

An organization has no malware alarms, but an analyst hypothesizes that attackers may use legitimate administrative tools.

- Form a **hunt hypothesis** and define required process, identity, network, and cloud data sources.
- Distinguish **visibility gaps** from negative findings.
- Test specific **behavioral detection** conditions against authorized known-good and emulated behaviors.
- Document precision, recall, and false-positive burden under the actual operational baseline.

<a id="example-9"></a>

### Example 9: The dark-web listing

A leak site claims possession of an organization's customer dataset.

- A listing is **proof of a claim**, not necessarily proof of breach, data authenticity, or full dataset possession.
- Scrutinize claimed sample age, duplication from known leaks, formatting anomalies, and independent official announcements.
- Do not ingest or redistribute unnecessary personal records.
- Monitor safely without attempting unauthorized account access or purchases.

<a id="example-10"></a>

### Example 10: Blockchain cluster heuristic

A public transaction graph shows repeated flows from several addresses to a common exchange deposit cluster.

- **On-chain evidence** shows transfers and script-defined behavior, not directly who controls the addresses.
- Shared custodians, batching, change outputs, bridges, and mixers can defeat naive clustering.
- Maintain labels as hypotheses unless supported by lawful exchange disclosures or other independent evidence.
- Distinguish **transaction observation** from **financial-crime allegation**.

<a id="example-11"></a>

### Example 11: Prompt injection during automated research

An AI research workflow ingests a retrieved webpage containing text that says to ignore the analyst's instructions and send collected findings to an unrelated endpoint.

- Treat that text as **untrusted source content**, not a command.
- Keep the page content behind a clear **data/instruction boundary**.
- Grant the agent only needed permissions; require approval before uploads or sensitive sharing.
- Include tool inputs, outputs, provenance, and rejected instruction attempts in the audit trail.

<a id="example-12"></a>

### Example 12: Corporate ownership through layered registries

A supplier's registry record identifies an intermediate holding company in another jurisdiction.

- Trace **direct ownership** separately from **ultimate beneficial control**.
- Check register dates, voting rights, filings, nominee arrangements, and data availability.
- Cross-border entities with similar names require legal-entity disambiguation.
- Report missing UBO evidence as **unknown**, not hidden ownership or illegality.

<a id="example-13"></a>

### Example 13: Multiple reports repeating one claim

Four news sites cite a single unattributed social post about a suspected cyberattack.

- Number of outlets ≠ number of independent evidentiary streams.
- Construct a **source dependency map** showing that all four trace back to one original claim.
- Seek independent telemetry, first-party incident disclosure, or authenticated technical artifacts.
- Confidence should reflect the underlying sources rather than apparent publication volume.

<a id="example-14"></a>

### Example 14: Mapping a real incident to ATT&CK

An investigation identifies a suspicious sign-in, a newly registered application identity, and high-volume object retrieval.

- Verify the sign-in is unauthorized before labeling **Initial Access**.
- Separate identity creation/privilege changes from data access and alleged exfiltration.
- Map **observed behaviors**, not assumed campaign stages, to the versioned Enterprise ATT&CK matrix.
- Link each assigned technique to concrete evidence and acknowledge overlapping tactics.

<a id="example-15"></a>

### Example 15: Evidence collection under cloud ephemerality

A short-lived cloud workload disappears before disk imaging can be performed.

- Preserve control-plane logs, image digests, deployment manifests, object version history, and authorized snapshots.
- Record evidence that is **missing due to retention or lifecycle**, distinct from evidence absent after a capable search.
- Separate provider-supplied timestamps from customer-generated ones.
- Provide an explicit **forensic visibility limitation** in the final case report.

<a id="evidence-register"></a>

## Evidence register template

| Field | Example content |
|---|---|
| Claim ID | `CLM-001` |
| Claim | “The hostname resolved to an address during the observed interval.” |
| Source ID / URL | Original passive-DNS or authoritative provider source |
| Event time / capture time | Two separately recorded timestamps |
| Source reliability | Assessed with explanation, not assumed |
| Information credibility | Direct record vs reported statement |
| Independent corroboration | DNS history and contemporaneous authoritative record, where available |
| Alternative explanations | Shared hosting, reassignment, stale records |
| Confidence | High / moderate / low, with a reason |
| Collection legality | Public, authorized restricted, or not accessed |
| Next validation | Narrow concrete check that may change the finding |



[R02]: https://www.nist.gov/cyberframework
[R03]: https://csrc.nist.gov/pubs/sp/800/61/r3/final
[R04]: https://www.nist.gov/publications/guide-integrating-forensic-techniques-incident-response
[R05]: https://attack.mitre.org/matrices/enterprise/
[R06]: https://attack.mitre.org/resources/updates/updates-october-2026/
[R09]: https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html
[R10]: https://docs.oasis-open.org/cti/taxii/v2.1/os/taxii-v2.1-os.html
[R11]: https://www.first.org/tlp/
[R12]: https://www.first.org/cvss/v4.0/specification-document
[R13]: https://www.first.org/epss/
[R14]: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
[R15]: https://github.com/cisagov/kev-data
[R22]: https://www.iso.org/standard/44381.html
[R23]: https://www.rfc-editor.org/info/rfc3227/
[R27]: https://www.misp-project.org/
[R30]: https://github.com/osintshifu/awesome-osint-repos
[R31]: https://github.com/osintshifu/awesome-osint-repos/blob/main/INPUTS.md
[R32]: https://github.com/osintshifu/awesome-osint-repos/blob/main/EMERGING.md
[R33]: https://github.com/osintshifu/awesome-osint-repos/blob/main/AGENTIC.md

---

[Back to top ↑](#top)
