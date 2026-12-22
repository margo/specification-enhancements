# OCI Artifact Signing for Margo with Cosign/Sigstore

| Field          | Value                                                                         |
| -------------- | ----------------------------------------------------------------------------- |
| Short name     | `cosign`                                                                      |
| Title          | OCI Artifact Signing for Margo with Cosign/Sigstore                           |
| Status         | Draft — concurrent proposal to SUP-03 (PR #100)                               |
| Category       | Cat 2 — Enhancement                                                           |
| Depends on     | SUP-00 "The Helm Way" (PR #67, MERGED), SUP-01 "Compose OCI" (PR #68, MERGED) |
| Anchor feature | margo/specification issue #138                                                |

## Owner

Silvano Cirujano Cuesta ([@Silvanoc](https://github.com/Silvanoc)), Siemens AG

## Relationship to SUP-03

This is a separate proposal for the same Margo signing requirements as [SUP-03, the Notary Project/Notation proposal in PR #100](https://github.com/margo/specification-enhancements/pull/100).
It is under consideration alongside SUP-03, not a revision of it.

Special thanks to Andrii Melashchenko ([@javatask](https://github.com/javatask), Belden Inc.) for the groundwork he laid in SUP-03.
His work on signing responsibilities, phased adoption and operator-controlled trust gave this proposal a clear starting point.
The Cosign proposal and its implementation guide build directly on the structure and portions of the text of SUP-03 v1.1 and its companion guide.

Both proposals use detached signatures, phased adoption and operator-controlled trust.
This proposal defines a Cosign/Sigstore profile instead of adopting the Notary Project signature format and policy.

## Summary

This SUP defines the digital signature requirements for Margo OCI artifacts.
It specifies which Margo artifacts require signatures, how verification is performed, and how publisher signing material is distributed to enable trust.
Cosign v3 is the reference implementation; conformance is to the profile, not to a particular CLI.

## Why Margo needs an artifact signing profile

- The Margo specification recommends Application Package signing but does not define an interoperable signing profile.
- No standardized verification workflow exists for WFM or WFM Client implementations.
- No trust policy framework defines how operators configure signature acceptance criteria.
- Registry access control answers who can upload or fetch an artifact.
  A signature answers whether an approved publisher signed the exact OCI object selected for deployment.
  Neither a successful pull nor a digest check alone establishes publisher identity.

## Requirements alignment acknowledgement

This SUP is intended to meet the minimum requirements of the linked feature without introducing requirements outside Margo's scope or vision.
The proposed requirements and their alignment remain subject to TWG review.

This SUP addresses the following TWG feature and related issue:

- [margo/specification issue #138](https://github.com/margo/specification/issues/138) — OCI artifact signing and verification
- [margo/specification issue #36](https://github.com/margo/specification/issues/36) — Application package integrity

The [technology-neutral requirements](cosign-comparison.md#technology-neutral-requirements) separate the backlog outcomes from proposed industrial constraints and optional capabilities.
The priorities are for working-group review, not additional conformance rules.
A mandatory signing **strategy** for a tier does not mean every artifact in that tier needs a separate signature.

| Outcome to assess for either proposal                                                | Where this draft addresses it                                                             |
| ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| R1–R2: Authenticate the authorized publisher and the selected content across vendors | §§3–5 Signed binding, identity and trust; §9 independent verification                     |
| R3: Define coverage for packages, Helm/Compose components and container images       | §§2 and 7 Direct and inherited coverage, image and runtime limits                         |
| R4: Explain how the WFM and device verify and deploy the same artifact               | §§4 and 6 Verification, digest handoff and actor obligations                              |
| R5: Preserve verifiability after replication to a local registry                     | §§4–5 Discovery, mirror authorization and evidence transfer; §9 mirror tests              |
| R6: Identify infrastructure and operator responsibilities                            | §5 Signing material, local trust, timestamping and provisioning boundary                  |
| R7–R8: Support disconnected operation and explicit deployment decisions              | §§4–5 Enforcement, reporting and trust freshness; offline lifecycle decisions remain open |

**Scope boundary:** Publisher signing material and trust policy are provisioned over an operator / device-management channel distinct from the Margo Management Interface.
The device-management protocol and signing of Desired State itself are outside this SUP.
Agreement on these exclusions should be confirmed with the TWG.

## Why this proposal chooses Cosign

This draft proposes Cosign for teams that already publish OCI artifacts with Sigstore tooling and want to reuse that infrastructure for Margo.
One constrained bundle profile gives device vendors a common target without requiring every Cosign mode.
Private publisher PKI and carried timestamp evidence allow a design without public Sigstore services; the signer still needs a timestamp authority.
Detached signatures and disconnected verification are goals shared with Notary, not reasons on their own to prefer Cosign.

**The trade-off is policy ownership.**
Notary supplies more verification rules by reference.
Margo would have to specify and maintain more of them for Cosign.
If existing Notation policy deployments outweigh Sigstore reuse, or the additional policy work proves too costly, the choice could favor Notary.
The [coverage matrix](cosign-comparison.md#coverage-and-gap-closure) identifies the work on both sides.

The [upstream activity snapshot](#upstream-project-activity) raises a long-term support question because the Notary specifications and Notation CLI showed less recent activity than Cosign.
Treat that as a secondary maintenance consideration, not proof of abandonment, a security requirement or a substitute for interoperability evidence.

## Technical proposal

### 1. Normative references

| Specification                                  | Reference                                                                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| OCI Image Specification                        | [v1.1.0](https://github.com/opencontainers/image-spec/tree/v1.1.0)                                            |
| OCI Distribution Specification                 | [v1.1.0](https://github.com/opencontainers/distribution-spec/blob/v1.1.0/spec.md#listing-referrers)           |
| Sigstore bundle schema                         | [Sigstore protobuf specifications v0.5.0](https://github.com/sigstore/protobuf-specs/tree/v0.5.0)             |
| OCI bundle attachment                          | [Cosign v3.0.4 OCI bundle specification](https://github.com/sigstore/cosign/blob/v3.0.4/specs/BUNDLE_SPEC.md) |
| in-toto Statement                              | [Statement v1](https://github.com/in-toto/attestation/blob/v1.1.2/spec/v1/statement.md)                       |
| Internet X.509 PKI certificate and CRL profile | [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280)                                                            |
| Internet X.509 PKI time-stamp protocol         | [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161)                                                            |

### 2. Signing obligations

| Layer               | Artifact                                        | Signer                | GA requirement                       |
| ------------------- | ----------------------------------------------- | --------------------- | ------------------------------------ |
| 3 — Application     | Application Package manifest                    | Application Developer | **MUST** sign directly               |
| 2 — Deployment      | Compose Archive OCI manifest or index           | Application Developer | **MUST** be covered by a signature   |
| 2 — Deployment      | Helm Chart OCI manifest or index for Kubernetes | Application Developer | **MUST** be covered by a signature   |
| 1 — Container image | Container images published by the developer     | Application Developer | **SHOULD** be covered by a signature |

#### Coverage by a signed upper layer

An artifact can satisfy its signing obligation either with its own baseline signature or through a baseline signature on a higher-layer artifact that commits to it through an unbroken chain of cryptographic digests (a Merkle tree).
A layer 3 signature can cover layer 2 components and, through those components, layer 1 images.
A layer 2 signature can also cover layer 1 images without relying on a layer 3 signature.
Coverage is evaluated per artifact; a gap on one branch does not invalidate coverage on another.

To count a higher-layer signature, the verifier **MUST** validate the signature under §4, confirm that operator policy authorizes the signer to cover the lower-layer artifact in that scope, and verify every digest on the path to the artifact actually used.
Each expected digest **MUST** be committed by the verified parent content.
For deployment templates or configuration, coverage applies only if the effective image reference used at runtime matches an image digest so committed.
A tag alone, a digest learned only after resolving an unpinned reference, or a runtime override to a different digest breaks that path.
Where the path is broken or cannot be verified, the verifier **MUST NOT** count it toward coverage; a valid direct signature or another verified path is needed instead.
Inherited coverage authenticates the upper-layer signer's commitment to the lower-layer bytes; it is not a standalone signature or proof that the lower-layer publisher signed them.

Signing obligations apply to artifacts the Application Developer directly publishes to a registry and are subject to the adoption staging in §6.
Test publisher conformance on the published artifact and its signatures, not the publisher's private CI process.
Application Developers **SHOULD** verify the published form against an equivalent policy as a release check.
Upstream third-party container images are outside the publisher signing obligation; operators may require separate provenance or grant explicit, scoped exceptions.

#### Coexistence of signing approaches

Margo keeps the ecosystem open by requiring a common publishing baseline, not by making one signing technology exclusive.
Consumers can choose broad interoperability or limit their verifier to a signing approach agreed with participating publishers.
That choice limits the consumer's reach, not what the publisher makes available to others.

**Publishers.**
Publishers **MUST** provide Cosign/Sigstore coverage wherever the signing obligations above require it, directly or through a signed upper layer as applicable.
They **MAY** also attach signatures in other formats to the same OCI target digest.
A private agreement to use another approach does not waive the publishing baseline.

**Verifiers.**
A conformant verifier **MUST** implement at least one signing approach and declare its supported approaches and interoperability scope:

- **General-purpose verifiers MUST** support the §3 Cosign/Sigstore baseline and **MAY** support additional approaches.
  No prior agreement with the publisher is needed to share a signature format.
- **Subecosystem verifiers MAY** implement an agreed alternative instead of the baseline.
  Before adoption, the verifier provider **MUST** disclose to the operator which alternative is required and that artifacts carrying only baseline coverage cannot be verified by that implementation.
  Such a verifier **MUST NOT** claim ecosystem-wide signing interoperability.

The exception concerns format support only.
Section 3 defines the Cosign baseline, not the alternative's wire format.
The verification, authorization, integrity and reporting obligations in §4 still apply.
An alternative-only verifier needs explicit operator authorization for its agreed approach; lack of baseline support never selects an alternative or relaxes enforcement automatically.

Publisher conformance and the operator's deployment decision are distinct.
For **each required artifact** in `enforce` mode, the verifier **MUST successfully verify at least one signature** providing direct or inherited coverage under an operator-authorized approach before permitting deployment.
A signature on an unrelated artifact does not count.

By default, only the §3 baseline counts.
An operator **MAY** explicitly authorize alternatives for a scope, for example Cosign **or** Notary, or require multiple approaches, for example Cosign **and** Notary.
The policy **MUST** identify eligible approaches and their verification rules before evaluating signatures.
Neither the presence of another signature nor failure of a baseline check authorizes an automatic fallback.
Unsupported or invalid signatures do not count and **MUST NOT** by themselves invalidate otherwise sufficient coverage.
If a specifically required approach is unsupported or cannot be verified, the policy fails.

#### Optional signer thresholds

Operators **MAY** require approvals from specific signers or roles, a minimum number of distinct authorized signers (for example, three of five), or both.
This is an admission policy independent of the signature format.
It adds to, and **MUST NOT** replace, the applicable publisher and verification requirements.
Implementations need not support threshold policies to conform to this proposal.

When evaluating a threshold, the verifier **MUST** count only approvals that provide verified coverage of the same artifact digest under the applicable policy.
It **MUST** count each authorized identity at most once, even if that identity signs with multiple keys, certificates or formats.
If a required threshold cannot be evaluated or is not met, the policy fails: `enforce` blocks deployment and `audit` reports the failure.
In `skip`, no threshold is evaluated or reported as satisfied.
See the [admission control example](cosign-guide.md#example-threshold-based-admission-control).

### 3. Cryptographic profile

- **Target.**
  The signature **MUST** bind the algorithm and digest of the exact top-level OCI manifest or index selected for the artifact.
  Implementations **MUST** support `sha256` target digests.
  Other [OCI digest algorithms](https://github.com/opencontainers/image-spec/blob/v1.1.0/descriptor.md#digests), such as `sha512`, **MAY** be used when supported across the publishing and verification path and allowed by operator policy.
  A verifier **MUST NOT** accept a target digest it cannot verify.
  This choice is independent of the signature algorithm below.
  The signature on an index commits to its child descriptors; a verifier of a selected child **MUST** follow and check the descriptor chain.
  It does not count as a standalone signature on the child, nor cover images identified by mutable references inside chart or Compose payloads.
- **Envelope and signed binding.**
  Use a Sigstore v0.3 bundle carrying a DSSE envelope with payload type `application/vnd.in-toto+json`.
  The payload is an in-toto Statement v1 with `_type` set to `https://in-toto.io/Statement/v1`, `predicateType` set to `https://sigstore.dev/cosign/sign/v1`, and a single subject whose digest map contains the target's OCI digest algorithm and value.
  The verifier **MUST** check that both match the selected target, not just the unsigned OCI `subject` or predicate annotation.
  Legacy digest-derived Cosign signature tags, Notary envelopes and other attestations do not satisfy the baseline.
- **OCI representation.**
  Use an OCI 1.1 image manifest with `subject` identifying the target manifest or index, an empty config descriptor, and one bundle layer.
  Both the referrer's `artifactType` and the bundle layer's `mediaType` are `application/vnd.dev.sigstore.bundle.v0.3+json`.
  Publish in the target repository.
- **Publisher credential.**
  The mandatory-to-implement signing algorithm is ECDSA P-256 with SHA-256.
  The bundle carries an X.509 leaf certificate with `digitalSignature` key usage and `id-kp-codeSigning` extended key usage.
  The verifier validates the certificate path to an operator-approved root, with operator-provisioned intermediates where needed, and checks an exact, authorized URI SAN under the trust-policy entry for the artifact.
  A trusted CA alone does not authorize a publisher.
  A private PKI, including a lab CA, can issue baseline credentials.
  Raw-key, public or private keyless, and other signing modes may coexist as separately profiled evidence but do not substitute for a baseline signature.
- **Trusted signing time.**
  Require a bundled RFC 3161 timestamp over the DSSE signature value, validated against operator-approved TSA trust material.
  Evaluate the publisher certificate path at the authenticated signing time, rejecting timestamps outside the certificate validity window or in the future relative to the verifier's trusted clock.
  This permits verification after signing-certificate expiry, subject to operator policy.
  Missing or invalid timestamps do not satisfy this profile.
  The baseline does not require Rekor, Fulcio, public certificate-transparency evidence, or public TUF services.
  That choice does not provide transparency-log inclusion evidence.

Cosign v3.0.4 is the initial implementation reference: [signed statement construction](https://github.com/sigstore/cosign/blob/v3.0.4/cmd/cosign/cli/sign/sign.go#L157-L208), [bundle publication](https://github.com/sigstore/cosign/blob/v3.0.4/pkg/oci/remote/write.go#L395-L411), and [verification options](https://github.com/sigstore/cosign/blob/v3.0.4/pkg/cosign/verify.go#L227-L277).
The combination above is a proposed interoperability profile, not a claim that an unconfigured Cosign invocation enforces it.

The baseline does not preclude additional transparency evidence.
A connected publisher can supply [Rekor inclusion evidence for an air-gapped environment](cosign-guide.md#46-verifying-rekor-evidence-in-an-air-gapped-environment) without requiring the verifier to contact the log.
This evidence supplements, rather than replaces, trusted timestamp and publisher authorization checks.

### 4. Verification

#### Signature enforcement modes

Operators can select a signature enforcement mode independently of the specification release stage.
The same modes apply during transition and at GA.
The environments below are examples, not automatic exceptions.

| Mode                | Signature verification                   | Effect on deployment                                                                         | Typical use                     |
| ------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------- |
| `enforce` (default) | Perform all applicable signature checks. | Deny authorization or abort deployment if required coverage cannot be verified.              | Production                      |
| `audit`             | Perform the same checks as `enforce`.    | Report any failure but do not block deployment on that failure alone.                        | Integration, testing, migration |
| `skip`              | Do not perform signature checks.         | Allow deployment as far as signature policy is concerned and report verification as skipped. | Development, laboratory         |

The default **MUST** be `enforce`.
Only an authorized operator **MAY** explicitly configure `audit` or `skip`, scoped to repositories, devices, device groups, deployment environments, or a combination of these.
If no unambiguous, authorized mode applies, the verifier **MUST** use `enforce`.
Verifiers **MUST NOT** allow an application publisher or workload payload, including Desired State, to select or relax the mode.
Scope membership must come from operator-controlled policy, not a workload's assertion that it is for development.

All modes **MUST** preserve mandatory OCI content-integrity checks, including expected digest and descriptor checks.
A content-integrity failure **MUST** block deployment even in `audit` or `skip`.
An allowed deployment is not proof of signature verification.
A verifier **MUST NOT** report failed or skipped checks as successful or use a skipped or failed upper-layer signature to establish inherited coverage under §2.

#### Verification workflow

Determine the mode for the artifact and deployment context before evaluating signature evidence.
In `skip`, omit steps 2–3, not the integrity checks, digest handoff or reporting.
In `enforce` and `audit`, apply the same criteria for direct and inherited coverage.

1. Resolve the artifact reference to a digest and verify the digest of the selected OCI manifest or index.
   If an expected digest was supplied, require a match.
   Treat a tag as a lookup input, not a verified identity.
2. For a direct signature, use the artifact itself as the signature target.
   For inherited coverage, use the upper-layer artifact as the signature target.
   Select the applicable policy for that target's repository or approved mirror mapping.
   Discover candidates on that target via the OCI 1.1 Referrers API or, where unavailable, the OCI 1.1 referrers tag fallback.
   Check pagination, referrer and layer descriptors, and the target association before reading a bundle.
   Discovery hints may narrow the search but cannot substitute for verification.
3. Apply the [coexistence rule](#coexistence-of-signing-approaches) in §2.
   For Cosign, verify the §3 bundle, signed digest binding, certificate path, required timestamp and scoped publisher identity.
   For each alternative evaluated, apply its complete verification profile, including signed target binding and scoped signer authorization.
   Do not combine partial checks from different signatures.
   For inherited coverage, also verify the digest path and signer authorization defined in §2.
   In `audit`, evaluate the same minimum and any additional policy requirements as in `enforce`, but report failure without blocking on signature policy alone.
4. Use the verified digest for every subsequent handoff and pull of that artifact.
   Do not resolve the original tag again.
   If an actor cannot preserve the verified identity to the point of use, it **MUST NOT** report enforced verification for that path.
5. Apply the selected mode before authorizing deployment or using the artifact.
   Record the digest, mode, signature result (`verified`, `failed` or `skipped`), deployment decision, policy version and reason separately.
   Identify which approaches satisfied the policy and distinguish baseline verification from alternative verification.
   Missing coverage, an unauthorized signer, unavailable evidence or stale required trust material are verification failures, not reasons to switch modes.
   Allocation of a standard Margo verification-failure status code is deferred.

### 5. Publisher signing material

Publisher signing material is the set of artifacts an Application Developer provides to enable downstream signature verification.
The publisher supplies its signing CA material, required intermediates, intended publisher URI SAN and a suggested repository scope as onboarding inputs.
TSA trust material is also required for verification.

The operator independently authenticates and approves these inputs; an artifact or a bundled certificate cannot appoint its own trust anchor.
Each active policy entry identifies the authorized repository scope (including any approved mirror mapping), exact publisher identity, permitted signing trust anchors and associated TSA trust.
The operator controls policy versions, freshness limits, and trust updates.
This proposal specifies policy semantics, not a common policy file syntax or a new distribution protocol.
Publisher inputs are not per-artifact policies the verifier activates automatically.

Provision policy and trust through the operator/device-management plane.
The WFM **MUST NOT** use Desired State or other Margo Management Interface messages to introduce or change the device's artifact-signing trust.
The party that tells a device what to run cannot thereby tell it what to trust.

For an air-gapped deployment, import the target, the detached referrers, and the evidence needed to verify them.
Provision trust and policy separately.
A local registry mirror must preserve the target manifest bytes, signature evidence and discoverable association.
An OCI layout can transport these objects for import; a verifier reading that layout directly needs a compatible local discovery mechanism, which is not standardized here.
A digest-preserving copy without referrers is insufficient.
A registry rename alone need not change the digest, but rewriting a chart or Compose payload produces a different artifact requiring a new verification decision and, if required, a new signature.
The operator must explicitly authorize mirror scope rather than trusting all locations by digest.

The signer needs access to its signing key and a TSA at signing time; these may be internal services.
The disconnected verifier needs the carried evidence, provisioned trust, policy, and a trusted clock, not a connection to the TSA or public Sigstore.
It cannot learn about new revocations or compromises until the operator supplies updated trusted information.
In enforcing mode, missing or stale trust information required by policy fails closed.
A timestamp does not prove an absence of compromise or confer legal qualification.

### 6. Conformance actors and obligations

| Actor                 | Obligation                                                                                                                                               | Transition | GA specification release |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------ |
| Application Developer | Sign the Application Package directly and provide direct or inherited signature coverage for publisher-distributed Helm and Compose OCI components (§2). | **SHOULD** | **MUST**                 |
| Application Developer | Provide direct or inherited signature coverage for container images directly published by the application publisher (§2).                                | **SHOULD** | **SHOULD**               |
| Verifier provider     | Declare supported approaches and interoperability scope, including any subecosystem limitation (§2).                                                     | **MUST**   | **MUST**                 |
| WFM                   | Implement signature verification and apply the §4 modes before authorizing deployment.                                                                   | **SHOULD** | **MUST**                 |
| WFM Client            | Independently implement and apply §4 to artifacts it fetches or deploys, before using them.                                                              | **MAY**    | **SHOULD**               |

At GA, the WFM **MUST** support all three modes regardless of its declared verifier scope.
Mandatory implementation does not mean mandatory enforcement in every environment.
An operator's decision to allow deployment in `audit` or `skip` does not waive the publisher's signing obligations in §2 or make an uncovered artifact conformant.
It does not turn the recommendation to cover publisher images into a universal image-signing mandate.

### 7. Known limitations

1. **Mutable tag references between tiers.**
   An Application Package signature does not cover Helm/Compose artifacts or images resolved only by mutable tag.
   Inherited coverage applies only where the digest chain in §2 is available and verified.
   [Specification PR #239](https://github.com/margo/specification/pull/239) proposes optional component pins; it is separate from this signing profile and does not by itself guarantee such a chain.
   Compose archive layer-integrity verification still applies independently of publisher signature verification.
2. **WFM Client cannot necessarily interpose on image pulls.**
   The profile does not claim that WFM Clients can intercept arbitrary container-engine pulls.
   A runtime adapter that enforces image policy must ensure that the image actually pulled is the one evaluated.
3. **Publisher signing material distribution is a device-management concern.**
   This SUP defines the plane boundary, not the protocol for automatic provisioning.
4. **No machine-readable "declared-unsigned" mechanism.**
   Operators handle third-party or unsigned images through their policy; an application declaration is not a substitute for operator authorization.

### 8. Affected specification files

Add the common signing and trust-policy requirements to Margo Core, reference them from the Application Registry and workload-management requirements, and coordinate artifact identification and verification hooks with the Helm and Compose deployment specifications.
Do not introduce a Desired State signature or repurpose MIAF identities for publisher signing.
A separate change may address desired-state signatures or automated trust provisioning.

### 9. Acceptance tests

Before advancing this profile, publish interoperable test vectors and demonstrate the proposed combination with pinned tools and at least two independent verifiers.
Include:

- Successful offline verification of a private-PKI, timestamped signature, with no public Sigstore network access and no Rekor/SCT evidence.
  Include an intermediate CA and expiry-after-signing case.
- In `enforce`, rejection of required content with no valid signature coverage, wrong digest, mismatched referrer association, wrong SAN, untrusted CA, untrusted or missing TSA evidence, and a timestamp outside certificate validity.
- During transition and at GA, exercise the same intact but unsigned Application Package in all three modes.
  With no override, expect rejection and `failed`; in `audit`, allow and report `failed`; in `skip`, allow and report `skipped` without signature checks.
  Repeat with an OCI content digest mismatch and require rejection in every mode.
  Confirm that a scoped development exception does not apply to production and that publisher or workload requests to relax enforcement have no effect.
- Acceptance of unsigned lower-layer artifacts through a verified three-layer digest chain without separate signatures.
  Reject inherited coverage for a tag-only edge, mismatched digest, unauthorized upper-layer signer, or image override not committed by the chain; test direct signature coverage independently for a branch where inherited coverage fails.
- Test the same target with two signature formats.
  A valid baseline plus an unsupported optional signature passes the default policy.
  A valid Notary signature alone fails the default policy but can satisfy an explicit Cosign-or-Notary policy.
  Neither signature alone satisfies a Cosign-and-Notary policy.
  In `enforce`, reject if any required artifact lacks a verified, eligible signature even when another artifact passes.
- Check a Notary-only verifier's scope disclosure.
  In `enforce`, it rejects a baseline-only package, accepts a dual-signed package under an explicit Notary policy when all checks pass, and rejects that same package under the default Cosign policy.
  A general-purpose verifier can verify the baseline on both packages.
  A publisher offering only Notary coverage fails the mandatory publishing baseline even if the subecosystem accepts the package.
- Round trips against native OCI Referrers API and OCI fallback, including a paginated result, digest-preserving mirroring, and a mirror missing the signature.
  Test both a manifest and an index with a selected platform child.
- Verify `sha256` target support and rejection of an unsupported or policy-disallowed target digest algorithm.
  Before claiming support for another algorithm, demonstrate artifact publication, signing, referrer discovery, mirroring, and verification end to end with that algorithm.
- Rejection of tag movement between verification and use, rejection in `enforce` on stale required trust information, and preservation of trust when a WFM attempts to supply replacement roots through the workload interface.

Evaluate verifier footprint on representative devices before tightening device-side obligations.
This draft does not claim that external demos, tool defaults, or eIDAS/CRA compliance establish Margo conformance.

## Breaking Changes

No existing API or artifact format is changed.
The proposal introduces new signing and verification conformance requirements.
At GA, publishers must provide the specified signature coverage, and WFMs must implement verification.
Under the default `enforce` mode, previously deployable unsigned or unverifiable artifacts will be rejected.
Operators can explicitly configure `audit` or `skip` modes during migration.

## Alternatives considered

### Comparison with the Notary Project / Notation proposal

The comparison is against the [requirements and rationale in PR #100](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md).
The goal is to cover the same use cases and security requirements, not to read Notation policy files, reproduce Notary's workflow step for step, or verify its signature envelopes.
Coverage below is at the proposal level; it does not establish implementation parity.

See the [technology selection assessment](cosign-comparison.md) for the requirements, evidence and gaps, [effort and risk estimates](cosign-comparison.md#effort-and-risk), [optional scenarios](cosign-comparison.md#optional-scenarios) and [shared validation plan](cosign-comparison.md#shared-validation-plan).

| PR #100 requirement or selection argument                                         | Cosign/Sigstore proposal and remaining differences                                                                                                                                                                                                                                                                                                                                                                      |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OCI-native signing for Margo artifacts, including registry replication            | §§2–4 cover the same artifact tiers with detached Sigstore bundles bound to the target digest. §5 requires a mirror to preserve both the target and discoverable signature evidence; preserving the digest alone is not enough.                                                                                                                                                                                         |
| A common verification workflow and conformance obligations for WFM and WFM Client | §§4 and 6 define verification, failure outcomes and phased actor obligations, and require the verified digest to be carried through to deployment. As in PR #100, GA independent client verification is recommended rather than mandatory; central enforcement therefore trusts the WFM.                                                                                                                                |
| Configurable trust policy and publisher signing material                          | §5 covers repository-scoped publisher authorization, operator-approved private CA and TSA trust, and out-of-band provisioning. The draft uses an exact URI SAN instead of Notary's X.509 subject-DN matching. §4 defines Margo's own `enforce`, `audit` and `skip` modes; their behavior is not defined by Notary's similarly named levels or policy-file format.                                                       |
| Enterprise PKI and operation without public internet access                       | §§3 and 5 propose managed-key signing with a private CA, carried timestamp evidence and locally provisioned trust. Public Fulcio, Rekor and certificate-transparency evidence are not required in this profile. PR #100's objection to public-keyless Cosign does not rule out this mode. A TSA must be reachable when obtaining a timestamp; offline revocation and trust freshness still need defined decision rules. |
| Certificate expiry and trusted signing time                                       | Both approaches can validate RFC 3161 evidence. PR #100's strict baseline accepts an otherwise valid signature while the signing certificate is current and requires usable timestamp evidence after expiry. This draft requires a timestamp on every baseline signature, which adds a signing-time dependency. That is a profile choice, not a Cosign limitation.                                                      |
| A common cryptographic baseline aligned with MIAF                                 | Both proposals specify a mandatory baseline. PR #100 requires P-256/SHA-256 and RSA-PSS/SHA-256 with an RSA modulus of at least 3072 bits; this draft requires P-256/SHA-256 only. If RSA-PSS support is a Margo requirement, this is a gap. DSSE instead of COSE/JWS is a wire-format difference, not a feature gap by itself.                                                                                         |

**Con of Cosign/Sigstore: Margo must define and maintain the verification policy.**
The Sigstore bundle format defines how signature evidence is packaged, not which evidence Margo verifiers must accept or reject.
PR #100 adopts Notary Project's trust policy and verification workflow by reference; the Cosign alternative must specify those decisions on top of the bundle format, including publisher authorization, timestamp handling, and offline trust and revocation behavior.
This adds specification, implementation, and conformance-testing work for Margo and creates a risk that verifiers make different decisions if the rules are underspecified.

Margo can reduce that work by reusing selected [Notary Project v1.1.0 policy rules](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md), such as selecting policy by repository and distinguishing integrity, authenticity, timestamp and revocation outcomes.
Any reuse should explicitly map those rules to Sigstore evidence and identify the deviations.
For example, Notary's optional signed artifact expiry is separate from certificate expiry and would need an equivalent signed claim if Margo requires it.
This proposal does not adopt the Notary policy or workflow wholesale.

**Reason to consider Cosign/Sigstore.**
A single constrained profile lets Margo reuse the Sigstore bundle format and Cosign tooling without requiring every verifier to support every Cosign mode.
Compare equivalent private-PKI and disconnected deployments, not enterprise Notation against public-keyless Cosign.
The formats are not wire compatible, but [coexistence](#coexistence-of-signing-approaches) lets operators authorize either or require both without changing the common publisher baseline.

#### Upstream project activity

GitHub snapshot collected on 2026-12-08 UTC.
The 30-day window is 2026-11-08 through 2026-12-07; the 365-day window is 2025-12-08 through 2026-12-07.
Commit counts use the default branch.
Issue counts exclude pull requests; open issues are a point-in-time count, and closed issues are counted by closure date.
Releases are the latest non-prerelease GitHub releases, not necessarily the versions pinned by this proposal.

| Repository                                                                       | Latest release                                                                            | Last default-branch commit (through Dec 7)                                                                               | Commits (30d / 365d) | Open issues | Issues closed (30d / 365d) |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------: | ----------: | -------------------------: |
| [Notary Project specifications](https://github.com/notaryproject/specifications) | [v1.1.0](https://github.com/notaryproject/specifications/releases/tag/v1.1.0), 2024-08-29 | [`d4b62b9`](https://github.com/notaryproject/specifications/commit/d4b62b949228911bd5e62da4f5f8dd38682d293a), 2025-05-20 |                0 / 0 |          14 |                      0 / 0 |
| [Notation CLI](https://github.com/notaryproject/notation)                        | [v1.3.2](https://github.com/notaryproject/notation/releases/tag/v1.3.2), 2025-04-27       | [`9ba75db`](https://github.com/notaryproject/notation/commit/9ba75db55de47e084cc969d4d92fc7f38ce4d37a), 2026-10-19       |                0 / 7 |          55 |                     0 / 10 |
| [Cosign](https://github.com/sigstore/cosign)                                     | [v3.1.6](https://github.com/sigstore/cosign/releases/tag/v3.1.6), 2026-11-25              | [`7e6aad1`](https://github.com/sigstore/cosign/commit/7e6aad1e14b144a49e5613f22515160aaa8275bd), 2026-12-07              |             49 / 351 |         124 |                    4 / 263 |

Cosign shows more recent releases and more default-branch and issue-closing activity in these windows.
That is one maintenance signal, not proof of better security or interoperability.
A stable specification is not directly comparable to a CLI, and these counts do not cover related repositories or establish that a project is abandoned.
Assess release support, vulnerability response and profile fit separately.

### Other alternatives

**In-band signature fields in LinkML.**
Embedding signature data as schema fields creates a circular dependency: the signature covers the manifest content, but adding the signature to the manifest changes the content that was signed.

**OCI manifest annotations.**
Writing signature data into manifest annotations mutates the manifest digest, invalidating any signature computed over the original content.

## Companion documents

- [Cosign/Sigstore implementation guide](cosign-guide.md) — Non-normative guidance with worked examples.
- [Comparison with SUP-03 (PR #100)](cosign-comparison.md) — Informative comparison of the Cosign and Notary proposals by requirement.
