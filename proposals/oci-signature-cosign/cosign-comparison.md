# Cosign/Sigstore compared with SUP-03 (Notary Project/Notation)

The `cosign` proposal and SUP-03 (Notary Project/Notation, PR #100) are concurrent proposals for the same Margo signing requirements.

[Sigstore](https://www.sigstore.dev/) is the open-source project behind [Cosign](https://github.com/sigstore/cosign), a tool for signing and verifying software artifacts.
Sigstore also provides Fulcio, a certificate authority, and Rekor, a transparency log.
Using Cosign does not require using these public services.

This is an informative companion to [the Cosign proposal](cosign.md).
It compares the six points in its [summary table](cosign.md#comparison-with-the-notary-project--notation-proposal) with [PR #100, revision 91ed410](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md) and its [original implementation guide](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature-guide.md).
It compares proposed behavior, not measured results or adopted Margo requirements.

## Technology-neutral requirements

**Decide what a deployment must guarantee before choosing how to sign it.**
R1–R6 build on [feature #138](https://github.com/margo/specification/issues/138) and [package signing issue #36](https://github.com/margo/specification/issues/36).
The checks translate those needs into proposed acceptance criteria.
R4.2 is a derived security requirement; R7–R8 are proposed industrial operating constraints, not quoted backlog mandates.
R9–R10 are recommendations.
The working group should confirm these priorities before comparing candidates.

| ID and priority | Outcome and reason | Observable acceptance condition |
|---|---|---|
| R1 · Mandatory | Verify the selected artifact's integrity and authenticate its publisher against the applicable trust policy. | Return a hard failure for mandatory content-integrity failures in every mode. In `fail` mode, return a hard failure if the valid, authorized signatures do not satisfy the policy. Invalid, unrelated or unauthorized additional signatures neither count toward nor invalidate otherwise sufficient coverage. See [R1 acceptance scenarios](#r1-acceptance-scenarios). |
| R2 · Mandatory | Conformant publishers and verifiers must support a common signing and verification baseline without bilateral agreements on formats or verification procedures. This does not establish trust in a publisher. | Before GA, independently developed Margo products must each produce the expected result for every positive and negative baseline test case using only baseline evidence. Products may share upstream verification libraries. See [R2 acceptance scenarios](#r2-acceptance-scenarios). |
| R3 · Mandatory | Support verifiable signature coverage for Application Packages, Helm charts, Compose components and container images. A parent's signature does not automatically cover its dependencies. | Demonstrate direct signing and verification at each tier. If inherited coverage is claimed, verify every digest link and the signer's authorization for each covered scope. See [R3 coverage and acceptance scenarios](#r3-coverage-and-acceptance-scenarios). |
| R4.1 · Mandatory | Enable the WFM and device to verify artifacts during deployment and return the result to the caller. | Distinguish successful, failed and skipped checks for each required artifact. Report failures with the severity specified by R8. |
| R4.2 · Proposed mandatory | Bind the verification result to the exact content evaluated, not to a mutable tag. | After a tag moves from A to B, never attribute A's verification result to B. See [R4 acceptance scenarios](#r4-acceptance-scenarios). |
| R5 · Mandatory | Preserve artifact identity and the materials needed for signature verification during registry replication so consumers can verify local copies independently of the original registry. | With the original registry unreachable, locate and verify the unchanged artifact and its associated evidence at an authorized mirror using the consumer's own trust policy. Detect missing or inconsistent evidence and return a hard failure for unauthorized mirrors in `fail` mode. |
| R6 · Mandatory | Define the trust infrastructure, trust anchors and responsibilities for managing artifact-signing trust. Consumers must control which publishers and trust authorities they accept. | Identify the required trust anchors, supporting services and responsible parties. Demonstrate independently authorized provisioning, updates and withdrawal of trust. Verify that publishers, workloads and actors with only deployment authority cannot unilaterally change trust anchors or relax verification policy. |
| R7 · Proposed mandatory | Verify in a disconnected environment without public services. Stale trust can otherwise yield an unsafe or inconsistent result. | With public access blocked, verify locally and apply agreed rules for expired credentials, unavailable revocation status and stale publisher or TSA trust. |
| R8 · Proposed mandatory | Distinguish verification from permission to deploy. Operators need controlled development exceptions without weakening production. | Report verified, failed and skipped outcomes separately. Return a hard failure for insufficient signature coverage in `fail`, a warning in `audit`, and `skipped` without signature checks in `skip`. No operator exception suppresses mandatory content-integrity checks. |
| R9 · Recommended | Verify independently on the device. Central verification can reduce device cost but requires trusting the WFM. | In `fail` mode, an independent device verifier reports a hard failure for an unauthorized component even if the WFM approves it. Otherwise disclose reliance on the WFM. |
| R10 · Recommended | Cover developer images at runtime. External images and runtime-controlled pulls may prevent universal enforcement. | Check the image actually used when supported; report an exception or lack of runtime enforcement separately from successful component verification. |

### R1 acceptance scenarios

Assume a required artifact, an authorized repository and no unrelated deployment restrictions.
Unless stated otherwise, the verifier uses `fail` mode and the policy requires one authorized publisher signature covering the selected digest.

| Evidence or condition | Expected outcome |
|---|---|
| One valid signature from an authorized publisher | Verified. |
| The only valid signature is from a publisher authorized for another repository | Hard failure. |
| No signature is present, or every signature is invalid or covers a different digest | Hard failure. |
| A valid authorized signature plus an invalid, unrelated or unauthorized signature | Verified, regardless of the order in which the signatures are evaluated. |
| The artifact bytes do not match the expected digest | Hard failure in `fail`, `audit` and `skip`, regardless of the signatures present. |
| The policy also requires two distinct reviewer approvals, but only one is valid | Hard failure even if the publisher signature is valid. |

### R2 acceptance scenarios

Before technology selection, demonstrate feasibility with one signing and verification toolchain per candidate.
Before GA, run the selected baseline's cases across independently developed Margo products. The test concerns product interoperability, not whether the products use different verification libraries.

Publish the test artifacts, signature evidence, trust inputs, baseline policy, verification time and expected results before testing.
Run each case in `fail` mode with the same inputs and equivalent trust policies across products.
Each product declares all supported signing approaches, but the tests require only the common baseline.

| Property | Test | Expected outcome for each product |
|---|---|---|
| Format interoperability | Supply an intact artifact with valid baseline evidence from an authorized publisher and no additional signatures. | Verify and accept without a format conversion, publisher-specific extension or second signature format. |
| Verification interoperability | Supply the same artifact with evidence that binds a different digest. | Hard failure because the signature does not cover the selected artifact. |
| Trust establishment | Restore the valid baseline evidence but remove the publisher's authorization for the target repository from each product's policy. | Hard failure because the signer is not authorized, even though the signature remains cryptographically valid. |

Evaluate each product against the expected results, not just against the other products.
A product that accepts an unauthorized publisher or rejects a valid baseline-only release fails R2 even if all products agree.

### R3 coverage and acceptance scenarios

R3 requires the capability to sign and verify every artifact type, not a separate signature on every artifact.
The following matrix distinguishes the proposed GA publisher obligations from the ways to satisfy them.
An approach that uses only direct signatures can meet R3 without implementing inheritance.

| Tier | Artifact | Application Developer's GA obligation | Permitted evidence |
|---|---|---|---|
| 3 | Application Package | Mandatory | Direct publisher signature on the package manifest. |
| 2 | Developer-published Helm chart or Compose component | Mandatory | Direct signature on the component manifest or index, or verified coverage from the signed Application Package. |
| 1 | Developer-published container image | Recommended | Direct signature on the image manifest or index, or verified coverage from a signed component or Application Package. |
| 1 | Upstream third-party container image | Outside the Application Developer's signing obligation | Assess any evidence required by operator policy separately. An exception is not verified coverage. |

For inherited coverage, the verifier must establish both an unbroken digest chain to the exact artifact used and the upper-layer signer's authority to cover that artifact.
This establishes the upper-layer signer's approval of the content, not an independent signature by the dependency's original publisher.

| Test | Expected coverage result |
|---|---|
| [Sign by tag](#signing-by-tag) at each tier, then move the tag from digest A to B. | The original signature still covers A, not B. |
| A signed package pins a component that pins an image. The signer is authorized for all three scopes and every digest matches. | A verifier supporting inheritance accepts coverage of the component and image without separate signatures. |
| Replace a digest pin with a tag alone, or override the image with a different digest. | Reject inherited coverage across the broken link. Coverage of unaffected branches remains valid. |
| All digests match, but the package signer lacks authority for the component's repository. | Reject inherited coverage of that component. A valid direct signature from an authorized component signer can independently satisfy its obligation. |

In `fail` mode, return a hard failure if a required artifact lacks sufficient coverage after evaluating all eligible paths.
Do not report an image as verified merely because its parent component passed verification; R10 addresses verification at runtime.

### R4 acceptance scenarios

[Issue #138](https://github.com/margo/specification/issues/138) asks how the WFM and devices can verify signatures during deployment (R4.1).
Binding the result to the evaluated digest (R4.2) is a derived security requirement.
Neither this comparison nor the Cosign proposal specifies how an admission controller acts on that result.
The examples below use the [Cosign proposal's signature checks and failure reporting](cosign.md#signature-checks-and-failure-reporting); compare other approaches by outcome, not mode name.

| Test | Expected verifier response |
|---|---|
| Verify an authorized release at digest A, then move its tag to B. | A's result remains bound to A. The tag change alone does not invalidate it. |
| Select B without supplying an expected digest, and verify B's own authorized signature. | Report B as verified based on its own evidence, not A's result. |
| Select B with intact content but no sufficient signature evidence. | Report a hard failure in `fail`, a failed check with warning severity in `audit`, or `skipped` in `skip`. |
| Supply A as the expected digest but receive B. | Report a hard content-integrity failure in every mode, even if B carries a valid signature. |

### Selection rule

An unmet mandatory outcome blocks qualification.
An unverified one remains open, not a pass or evidence of impossibility.
Compare recommended outcomes, integration costs and maintenance risk only after assessing the mandatory ones.
[Optional opportunities](#optional-scenarios) cannot offset a failed requirement.
The priorities above assess the choice of technology; the normative verbs in each draft govern that draft's implementation.

**Choices that need independent justification.**
A common cryptographic floor is necessary for R2; requiring RSA-PSS in addition to P-256 needs evidence of publishers that cannot use P-256.
R1 requires scoped authorization, not a particular DN or URI SAN.
R7 requires a decision about historical signatures, not necessarily a timestamp on every release.
R3 can use direct signatures or verified digest chains.
Neither the number of supported envelope formats nor the availability of a particular policy-file syntax earns credit by itself.

## Coverage and gap closure

The comparison distinguishes a **specified** behavior (a published rule), a **tool capability** (documented in the pinned implementation), and **integration** (work for Margo or the deployment).
None means that the end-to-end outcome has been demonstrated.
PR #100 references Notary Project v1.1.0; the implementation examples below use Notation v1.3.2.
The alternative references Cosign v3.0.4.
Neither choice requires a device to run a CLI.

| Outcome | Notary Project / Notation: available behavior → remaining work | Cosign / Sigstore: available behavior → remaining work |
|---|---|---|
| R1 · Publisher and content | Signed descriptor and DN policy specified → constrain accepted identities and test two publishers under one CA. | Signed digest supported → bind the approved CA and publisher SAN to repository scope; check private certificates without a Sigstore issuer extension. |
| R2 · Interoperability | Existing envelope and policy specifications → resolve differences between the PR guide and upstream rules; test both required envelopes and algorithms. | Bundle and statement formats available → publish exact policy decisions and vectors for the chosen subset; test each Margo product against the expected results. |
| R3 · Artifact tiers | Direct signatures specified → identify the evidence required per tier. Add chain traversal if inherited coverage is wanted. | Direct signatures supported → implement the proposed parent-to-child digest and authorization checks; these are not automatic Cosign behavior. |
| R4, R9 · Verification and reporting | Bind Notation results to the digest passed from WFM to device; add independent checking where required. | Integrate bundle verification with the same handoff and device checks; prevent a failed or skipped ancestor from authorizing descendants. |
| R5 · Replication | Discover Notary referrers → configure copy and mirror policy and test missing signatures. | Discover bundle referrers → configure the same copy and authorization controls; test native discovery and fallback. |
| R6 · Infrastructure | Named trust stores and policy template → provision and rotate approved material outside workload management. | Local trust inputs → specify the publisher onboarding contract and provision CA, intermediates and TSA trust independently of workloads. |
| R7 · Disconnected verification | Timestamp and revocation rules specified → choose disconnected evidence sources and reconcile unavailable-status behavior with site policy. | Private signing and timestamp options available → validate their combination offline and define missing revocation, freshness and historical acceptance rules. |
| R8 · Operator exceptions | Policy levels available → map verification outcomes explicitly; Notary `audit` is not Margo `audit`. | Three modes proposed → implement mode selection, conflict handling, reporting and separation from content-integrity checks. |
| R10 · Images | Integrate the runtime or admission mechanism that sees the actual image digest. | Same integration; a signed package or chart cannot substitute for checking an unpinned image. |

The following sections explain these assessments and link to the relevant specifications and implementation evidence.

Consider an application publisher delivering a pump-monitoring application to an industrial edge environment.
Its Application Package references a Helm chart or Compose component, which in turn selects an image.
The operator mirrors these artifacts into a disconnected registry and uses a Workload Fleet Manager (WFM) to deploy them.
What can each proposal tell the operator about the software that will run?

## 1. OCI signing, dependency coverage and mirroring

**Both proposals** attach evidence without modifying the target manifest.
PR #100 discovers Notary signature referrers and verifies a COSE or JWS envelope.
The [Notary workflow](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/signing-and-verification-workflow.md) checks the signed target descriptor, including digest, media type and size.
The Cosign draft discovers a [Sigstore bundle referrer](https://github.com/sigstore/cosign/blob/v3.0.4/specs/BUNDLE_SPEC.md) and checks the algorithm and digest in the [signed in-toto statement](https://github.com/sigstore/cosign/blob/v3.0.4/cmd/cosign/cli/sign/sign.go#L157-L208).
The OCI `subject` helps find the evidence; it does not authenticate the target.
The two formats are not interchangeable.

### Signing by tag

“Signing a tag” is shorthand for signing the artifact the tag identifies at that moment.
For example, if `pump-monitor:1.0` resolves to digest **A** at signing time, the signature covers the manifest or index identified by **A**.
If the registry later reassigns `1.0` to digest **B**, the original signature still covers **A**, but it cannot verify **B**.
What changes is which artifact the tag selects, not the validity of the signature on **A**.

Signing a parent artifact that merely contains the text `pump-monitor:1.0` is different: the signature protects that text but does not bind the parent to either image digest.
This is why R3 asks which content is covered and R4 asks which digest the verification result describes.

### Dependency coverage

**Which artifacts need separate signatures?** PR #100 calls for signatures on the publisher's Application Package and deployment components at GA.
The [Cosign draft, §2](cosign.md#2-signing-obligations), also allows a verified upper-layer signature to cover a lower layer.
This is a Margo design choice, not a unique property of Cosign.

| What the operator receives | Consequence under the Cosign draft |
|---|---|
| Signed package → pinned component → pinned image | One signature can cover all three layers if every digest is checked through to use and the operator authorizes the signer for each covered artifact. It does not prove that the image's original author signed it. |
| Signed package → component selected only by tag | The package authenticates the tag text, not the component it resolves to. The required component needs its own valid signature or another verified path. |
| Pinned component → image changed by a deployment override | Coverage of the component can still hold. It does not extend to the replacement image. Image enforcement depends on operator policy and runtime support. |

**What survives a mirror?** Copying target bytes unchanged can preserve the signed digest.
A usable mirror also needs the evidence and an authorized repository scope.
[OCI referrer discovery](https://github.com/opencontainers/distribution-spec/blob/v1.1.0/spec.md#listing-referrers) is repository-local.
A copy that omits referrers can therefore fail verification even though the target is unchanged.
Rewriting an embedded registry name and repackaging a chart changes the chart digest; the original evidence no longer covers it.
With inherited coverage, the parent pin must also be updated and coverage re-established up to the signed root.

## 2. Who verifies, and what reaches the device?

[PR #100, §6](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md#L159-L170) and the [Cosign draft, §6](cosign.md#6-conformance-actors-and-obligations), both give the WFM the stronger GA obligation.
Independent WFM Client verification is recommended, not mandatory.
This lets constrained devices rely on central verification, but that deployment model trusts the WFM.
Separating artifact-signing trust management from workload management prevents the WFM from unilaterally modifying the device's trust configuration.
However, this separation only provides protection against an untrusted WFM if the device independently verifies artifact signatures using its own trust configuration.
Independent verification enables the device to detect unauthorized artifacts; preventing their deployment is outside the scope of this proposal.

Suppose the WFM verifies digest **A** and the publisher moves the tag to **B** before the device pulls.
The Cosign draft requires the WFM to pass the evaluated digest with its verification result.
Even an independently valid signature on **B** does not make it the object the WFM approved.
[Component digest pinning in specification PR #239](https://github.com/margo/specification/pull/239) is related, but optional pins alone do not guarantee this handoff.
Admission controllers and the decision to block or permit deployment are outside the Cosign proposal.

**Decision:** Should Margo distinguish centrally verified deployments from independently verified devices in status reporting? In either case, a verified package, an authorized component and an image actually checked at runtime are distinct outcomes.

## 3. Operator policy and publisher onboarding

The publisher supplies candidate trust material; the operator determines who may publish to each scope.
Both proposals keep that decision outside Desired State.
The difference is how much of the decision procedure Margo inherits.

| Operator question | PR #100 / Notary | Cosign alternative |
|---|---|---|
| Which policy applies? | Notary specifies an exact repository match before a global fallback. Its verification procedure fails without an applicable policy. PR #100 separately allows unsigned deployments during transition. | Margo scopes modes by repository, device, device group or environment. Missing or ambiguous mode selection defaults to `fail`; missing publisher trust does not authorize a signer. |
| Which publisher is authorized? | Named trust stores and `trustedIdentities` can constrain the signing certificate's subject distinguished name (DN). A wildcard also exists. | An approved CA path and an exact authorized URI in the subject alternative name (SAN) are required. A DN-only enterprise certificate does not automatically qualify. |
| What does a publisher deliver? | Root certificates, a Notary policy template for operator customization and installation instructions. | Signing CA material, required intermediates, intended URI SAN and suggested scope. The operator approves these and separate timestamp authority (TSA) trust. No shared policy-file syntax is proposed. |

For example, trusting a corporate CA alone might authorize several product teams.
To restrict the pump repository to one team, the operator needs a DN constraint or URI SAN that the CA issues only to that team.
Changing the certificate field does not establish that issuance policy.
The pinned [Cosign identity path](https://github.com/sigstore/cosign/blob/v3.0.4/pkg/cosign/verify.go#L199-L227) also combines SAN and issuer criteria.
Do not assume a conventional private-CA certificate carries the expected Sigstore issuer extension; the integration may need a separate identity check.

### Signing identities and trust models

**Who signed the digest, and what is that signer authorized to approve?** A certificate identifies a signer.
Operator policy assigns that identity a role and scope.
The same pump-monitoring release can carry several signatures with different meanings:

| Signer | Example identity evidence | What the operator might authorize |
|---|---|---|
| Individual developer | A developer's email identity certified through an approved OpenID Connect (OIDC) provider | Sign a test build for a development repository. |
| Automated workload | A CI release workflow identified by its certified workflow URI and OIDC issuer | Publish releases for a specific product from an approved workflow. |
| Software publisher | An organizational code-signing certificate issued under an approved CA | Sign the vendor's release for the product repository. |
| Marketplace | A distributor's independently enrolled signing identity | Approve the release for listing without claiming authorship. |
| Customer security team | An enterprise reviewer or review service enrolled by the customer | Approve the release for use within the organization. |
| Operator | A deployment approver authorized for a specific environment | Authorize installation in that environment. |

In [keyless signing](#optional-keyless-signing-and-transparency-evidence), the certified identity can represent a person **or** a workload.
A workflow signature identifies the workflow, not the person who triggered it.
Trusting the OIDC issuer alone would not distinguish the approved release workflow from other users of that issuer.
Authorizing that workflow to act for the publisher is a separate policy decision.

These roles are illustrative, not additional baseline requirements.
A signature over a digest alone does not state a review result or name a deployment site.
If that meaning must travel with the artifact, use a signed statement that binds it to the digest and scope.
For [threshold approvals](cosign-guide.md#example-threshold-based-admission-control), issuing a new short-lived certificate to the same signer does not create a second independent approval.

### What happens in development?

Notary defines the verification levels `strict`, `permissive`, `audit` and `skip`.
Each level assigns actions such as `enforce` or `log` to individual validations.
Margo's [three modes](cosign.md#signature-checks-and-failure-reporting) are not aliases for those levels.
For example, the [original guide's summary](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature-guide.md#L132-L141) describes `audit` as logging and accepting a cryptographic failure, but [Notary v1.1.0](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md#L209-L223) still enforces signature integrity when a signature is present.
The Cosign proposal's `fail` mode returns a hard failure, comparable to Notary's `enforce` action for a required validation, not a mandate to block deployment.
Its `audit` mode reports a failed signature check as a warning.
If the pump package itself fails an expected OCI digest check, all three modes return a hard integrity failure.
`skip` omits signature checks, not content-integrity checks.

Margo could reuse [Notary's policy selection rules](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md#L302-L324) for repository matching without importing its JSON schema.
It would still need to resolve overlapping device and environment scopes, authorize mirrors and define the effect of each check.
This is the principal additional maintenance cost of the Cosign approach.

## 4. Enterprise PKI and disconnected environments

PR #100's [argument against Cosign](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md#L193-L196) concerns the public keyless workflow.
It does not apply to every Cosign deployment.
Compare both options using a private publisher CA and the same network connectivity constraints.

- **At signing:** The Cosign draft uses a managed key and a reachable TSA, which may be internal.
  It does not require public Fulcio, Rekor or certificate-transparency evidence.
  Publishers can additionally supply [Rekor evidence for offline verification](cosign-guide.md#46-verifying-rekor-evidence-in-an-air-gapped-environment).
  Notary can also use private PKI; its proposed timestamp requirement differs as described below.
- **At import:** Transfer the artifacts, signatures and verification evidence.
  Provision approved trust and policy separately.
  A verifier that fetches public trust configuration by default needs explicit local configuration before it can operate disconnected.
- **At verification:** Local evidence can establish what was signed and by whom.
  It cannot reveal a compromise discovered after the last trusted update.
  Notary specifies [revocation evaluation](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md#certificate-revocation-evaluation), including OCSP and CRL behavior.
  Those endpoints may not be reachable.
  The Cosign draft returns a hard failure for stale required trust information in `fail` mode but leaves more lifecycle decisions to Margo and the operator.

For example, if a required publisher revocation check cannot determine status, Notary's `strict` level rejects the signature while `permissive` logs the failure.
That is different from a certificate that specifies no OCSP or CRL location, for which Notary performs no such lookup.
The Cosign draft has no equivalent rule for every case.

**Decision:** What evidence must a disconnected verifier have for publisher and TSA revocation, how old may it be, and how should unknown status affect deployment? An offline verification demonstration with freshly provisioned roots does not answer these questions.

### Optional keyless signing and transparency evidence

In [Sigstore's public keyless workflow](https://docs.sigstore.dev/cosign/signing/overview/), Cosign generates an ephemeral signing key pair.
Fulcio issues a short-lived certificate binding the public key to an authenticated identity, such as a developer or a CI workflow.
Rekor records evidence of the signing event.
This reduces the need to manage and revoke long-lived signing keys.
**Rekor proves log inclusion, not certificate status.**
It does not replace certificate revocation lists (CRLs) or the Online Certificate Status Protocol (OCSP).

For the [requirements above](#technology-neutral-requirements), consider a connected publisher and a disconnected environment:

- **R1 — Publisher authorization.**
  The verifier checks the signed artifact digest and whether the operator authorizes the certificate's identity and identity provider for that repository.
  A valid log entry alone does not authorize the developer or CI workflow to release the application.
- **R6 — Infrastructure and ownership.**
  The publisher needs access to the identity provider, Fulcio and Rekor at signing time for this public workflow.
  The operator provisions the verifier's trusted CA roots, log keys and any required timestamp authority trust independently of the workload.
- **R7 — Disconnected verification.**
  The verifier can [verify offline](https://github.com/sigstore/cosign/blob/v3.0.4/README.md#verify-a-container-in-an-air-gapped-environment) without contacting Rekor when the imported bundle carries the signature, certificate, verifiable log inclusion evidence and trusted time evidence needed to validate the signature within the certificate's lifetime.
  The verifier still needs current local trust material.
  A historical log entry cannot reveal a later compromise or resolve unknown revocation status.

This optional workflow does not replace the publisher's [baseline obligations](cosign.md#coexistence-of-signing-approaches).
In particular, Rekor inclusion alone does not satisfy the [baseline RFC 3161 timestamp requirement](cosign.md#3-cryptographic-profile).

## 5. Certificate expiry and trusted signing time

Assume an authorized publisher, an intact package, no revocation, and otherwise valid evidence.
Compare [PR #100's strict expiry rule](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md#L126-L142) with the [Cosign profile](cosign.md#3-cryptographic-profile) in `fail`.

| Evidence at installation time | PR #100's stated expiry rule | Cosign draft |
|---|---|---|
| Current certificate, no timestamp | Certificate validity alone passes this check. | Reject: every baseline signature needs a timestamp. |
| Expired certificate, trusted timestamp within the signing chain's validity period | Accept on expiry grounds when timestamp verification succeeds. | Same outcome. |
| Expired certificate, no usable timestamp | Reject. | Reject. |

Notary's [timestamp verification conditions](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md#L257-L263) matter: for `notary.x509`, configuring TSA trust with `verifyTimestamp` set to `always` or left unset can require a timestamp even for a current certificate.
`afterCertExpiry` is closer to the behavior described in PR #100.
Compare actual policies, not just the word `strict`.

Requiring a timestamp on every signature makes signing-time evidence available for later offline installations, at the cost of a TSA dependency for every release.
It does not grant indefinite trust.
Notary's separate **artifact expiry** is a signed deadline for using the artifact itself.
The Cosign draft has no equivalent claim.
If the operator needs a release to expire even when the publisher certificate remains valid, that is an additional requirement.

## 6. Cryptographic baseline and interoperability

[PR #100, §3](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md#L103-L126) aligns its algorithm choices with the Margo Identity and Authorization Framework (MIAF).
It requires verifiers to support both P-256/SHA-256 and RSA-PSS/SHA-256 with RSA keys of at least 3072 bits, plus COSE and JWS envelopes.
The Cosign draft chooses P-256/SHA-256 and a DSSE envelope.
A publisher restricted to RSA-PSS cannot rely on support from every conforming Cosign-profile verifier.
Fewer required combinations simplify the test matrix, but do not prove a smaller device footprint.

The **target digest** is a separate choice.
The Cosign draft requires `sha256` support but permits other [OCI digest algorithms](https://github.com/opencontainers/image-spec/blob/v1.1.0/descriptor.md#digests) when authorized and supported end to end.
A `sha512` target does not change the signature algorithm or strengthen weaker links in a digest chain.
MIAF transport credentials also do not authorize an artifact publisher.

**Decision:** Is support for existing RSA-PSS publisher infrastructure mandatory, or is one common signature algorithm sufficient? That decision should precede any claim of equivalent coverage.
A different envelope format alone is not a missing security capability.

## Effort and risk

These are **planning estimates, not measurements or working-group commitments**.
They cover a proposal amendment and a comparative prototype, not production rollout.
Assume one engineer using AI for drafting, integration and test generation, with a working registry and mirror, private CA, TSA, a device test harness and access to both toolchains.
Ranges are active engineer-days.
The low end assumes existing libraries fit; the high end allows for policy adapters and test-fixture rework.
Count shared work once, not once per candidate.

| One-time work | Shared | Notary-specific | Cosign-specific | What drives the estimate |
|---|---:|---:|---:|---|
| Agree on testable outcomes and document policy differences | 1–2 | 1–2 | 2–4 | Map existing Notary rules versus specifying more decisions for Sigstore evidence. |
| Demonstrate one private-PKI signing and verification path per candidate | 1–2 | 2–5 | 3–7 | Prepare common certificates and artifacts; configure policy and timestamp validation, adding identity checks if needed. |
| Exercise disconnected verification, mirroring and failures | 3–5 | 2–5 | 2–5 | Build shared fixtures; check each tool's discovery, offline configuration and handling of unavailable evidence. |
| Demonstrate digest handoff and measure verifier cost | 2–4 | 1–2 | 1–2 | Use one deployment harness and instrument each verifier on the same device. |

The estimates exclude new PKI services, production runtime integration, pre-GA cross-vendor interoperability testing, and independent security review.
If inherited coverage is selected, budget a further **3–7 shared engineer-days** for a prototype with a pinned component and image, regardless of signature format.
Working-group agreement, infrastructure access and vendor participation can dominate elapsed time.
Re-estimate after the first successful offline run; the ranges are not evidence that either tool is cheaper overall.

| Risk | Likelihood / impact (provisional) | Mitigation and recurring responsibility |
|---|---|---|
| Notary policy levels or timestamp defaults differ from intended deployment behavior | Medium / high | Pin the policy subset and test discrepancies in §§3–5. Recheck policy and plugin behavior on upgrades. |
| Cosign implementations disagree about enterprise identity or offline acceptance | Medium / high | Publish explicit decision rules and negative vectors. Maintain them alongside changes in bundle and verifier libraries. |
| Either path loses evidence during replication or deploys a different digest | Medium / high | Test actual mirror and runtime combinations, retain required referrers, and rerun handoff tests after registry or runtime changes. |
| Either path uses stale trust or blocks legitimate isolated deployments | Medium / high | Assign responsibility for trust refresh and recovery. Exercise revocation, rollover, unavailable status and policy rollback against the operator's update schedule. |
| Either verifier exceeds target device limits | Unknown / high for independent device enforcement | Measure memory, CPU, storage and network use on representative devices before setting limits. Repeat after dependency upgrades. |

These ratings express design concerns, not incident frequencies.
The [upstream activity snapshot](cosign.md#upstream-project-activity) warrants asking about release support and maintenance capacity; it does not measure response to security issues or establish abandonment.

## Optional scenarios

These examples describe opportunities for particular users, not points toward mandatory coverage.
An ecosystem feature is not automatically enabled by the Margo profile, and an easier integration is not an exclusive capability.

| Who benefits and why | Starting point | Additional work or constraint |
|---|---|---|
| A publisher serves both Notation and Cosign consumers or migrates between ecosystems. | Both formats can coexist as detached referrers to the same digest. [Cosign draft §2](cosign.md#coexistence-of-signing-approaches) retains one common publishing baseline. | Mirror the evidence needed by each consumer. An operator may authorize either approach or require both; [the decision table](cosign-guide.md#example-one-artifact-two-signing-approaches) shows how the verifier reports each combination. |
| An operator and its suppliers agree to use only an alternative signature for deployment. | A conformant verifier can apply a [Notary-only policy](cosign-guide.md#example-a-notary-only-policy) while retaining baseline support. | Suppliers still provide baseline coverage. The operator needs a verifier supporting both approaches. In `fail` mode, baseline-only releases produce a hard verification failure until the operator changes the policy or the supplier adds the agreed signature. |
| An operator wants to retire a release on a fixed date even if its signer remains trusted. | [Notation supports signed expiry](https://github.com/notaryproject/notation/blob/v1.3.2/cmd/notation/sign.go#L79-L95). | Agree on trusted time and emergency rollback. The Cosign draft would need an equivalent signed claim and enforcement rule. |
| An operator already manages Notation trust policies and signing-service plugins. | [Notation's verifier](https://github.com/notaryproject/notation/blob/v1.3.2/cmd/notation/verify.go#L235-L249) can reuse that infrastructure. | Check scope, plugin availability and offline behavior. Existing policies may not implement Margo's desired exceptions. |
| A publisher wants to attach build provenance, an SBOM or a vulnerability statement to a release. | [Cosign attestations](https://github.com/sigstore/cosign/blob/v3.0.4/doc/cosign_attest.md) support these additional statements. | Define acceptable predicates, issuers and retention. Such evidence supplements rather than replaces the baseline signature. |
| A CI team wants short-lived, identity-based signing instead of a long-lived signing key. | [Cosign's keyless workflow](https://github.com/sigstore/cosign/blob/v3.0.4/doc/cosign_sign.md) can use an identity provider and signing services. | Confirm service reachability at signing, identity policy and carried evidence. A keyless-only signature does not replace the proposed baseline. |
| An operator restores a release years later or audits who approved it. | Both can retain digest-bound evidence and separate publisher and operator approvals. | Archive artifacts, signatures, trust-policy versions, decisions and time evidence. Re-evaluate current authorization separately from historical validity; neither establishes legal qualification by itself. |

### Optional capabilities and integration effort

The table compares available tooling, not just the signature formats.
“Additional integration” means the referenced proposal or tool does not supply the complete workflow; it does not mean the technology prevents it.
The Kubernetes examples refer to Connaisseur v3.14.1 and container images, not to every Margo artifact or deployment runtime.

| Optional capability | Notary Project / Notation | Cosign / Sigstore |
|---|---|---|
| Multiple independent signatures on one digest | The [Notary workflow](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/signing-and-verification-workflow.md) supports multiple signature candidates. One successful check does not establish multiple approvals. | Publishers can attach multiple [bundle referrers](https://github.com/sigstore/cosign/blob/v3.0.4/specs/BUNDLE_SPEC.md). The verifier still needs policy to distinguish signers. |
| Threshold-based Kubernetes admission | Integrate a policy that counts distinct verified signers rather than stopping at the first successful signature. | [Connaisseur's Cosign validator](https://github.com/sse-secure-systems/connaisseur/blob/v3.14.1/docs/validators/sigstore_cosign.md#multi-signature-verification) exposes `threshold` across configured trust roots. |
| Mandatory signer combinations | Notary can restrict trusted identities, but requiring several of them together needs additional policy logic. [Connaisseur's Notation validator](https://github.com/sse-secure-systems/connaisseur/blob/v3.14.1/docs/validators/notation.md#L209-L216) uses CA-level trust. | Connaisseur combines `required` roots with a threshold. The operator must map roots to distinct authorized identities. |
| Ephemeral keyless signing | The baseline does not prescribe ephemeral keys. Integrate an identity provider, short-lived certificate issuance and key lifecycle management for this workflow. | [Public keyless signing](#optional-keyless-signing-and-transparency-evidence) combines ephemeral keys, OIDC identities and Fulcio certificates. This is optional evidence under the Cosign proposal. |
| Transparency logging | Add a log service and define how entries bind to Notary signatures and how verifiers check them. | Rekor records signing events in the public keyless workflow. Private deployments can operate their own log. |
| Offline verification of log inclusion | The chosen log integration must define portable proofs, trusted checkpoints and log-key provisioning. | [Carried Rekor evidence](cosign-guide.md#46-verifying-rekor-evidence-in-an-air-gapped-environment) permits local verification with provisioned log trust. Neither approach learns of later compromises from historical inclusion evidence. |
| External approvals and CI quality gates | An admission policy can combine signed approvals for the same digest. Integrators must define which signers and statements satisfy each gate. | Connaisseur documents [build, scanning and integration-test signers](https://github.com/sse-secure-systems/connaisseur/blob/v3.14.1/docs/validators/sigstore_cosign.md#L261-L272). If a specific result matters, verify the signed result as well as the signer's identity. |

For an operator who already uses Connaisseur and needs multi-party image admission, the Cosign integration may reduce custom policy work.
For an operator who requires only one approved publisher, that advantage may have little bearing on the choice.
Validate each integration against the intended [signing identities and trust models](#signing-identities-and-trust-models) before estimating savings.

### Threshold-based multi-signature verification

An operator can require several distinct approvals of the same artifact digest with either signing technology.
The signature establishes evidence for an individual signer; the admission policy decides whether the set of authorized signers is sufficient.
Requiring two formats from one signer is not a two-person approval rule.

**Integration advantage, not an exclusive capability.**
The [Connaisseur example](cosign-guide.md#example-threshold-based-admission-control) shows a practical difference in current Kubernetes tooling: its Cosign validator exposes signer thresholds and required trust roots, whereas its Notation validator does not offer equivalent identity selection beneath a shared CA.
The [Notation Go verifier](https://github.com/notaryproject/notation-go/blob/v1.3.2/verifier/verifier.go#L193) can evaluate individual signatures, but the [standard verification loop](https://github.com/notaryproject/notation-go/blob/v1.3.2/notation.go#L424-L432) stops at the first success.
An integration can instead collect verified signer identities and enforce a threshold.
Count this difference as potential integration effort for deployments that need it, not as a reason to disqualify either format.

## Shared validation plan

Use the same application bytes, publisher organization, authorization intent, mirror, device and clock for each run.
Issue equivalent credentials where identity fields differ.
Agree on expected outcomes before running either tool.
Record the tool and library versions, configuration, observed network requests, decision, evidence and any custom code.
Distinguish a deliberate profile difference from a failed test or an untested capability.

| Scenario | Expected result or question to settle first |
|---|---|
| Authorized package, wrong publisher under the same CA, altered bytes | Report success for the first and hard failures for the other two in `fail` mode. Distinguish bad content from an unauthorized signer. |
| Mirror with and without evidence; moved tag; overridden image | Verify the authorized copy, detect missing evidence, preserve the approved digest and never report an unverified replacement image as covered. |
| Disconnected verifier, expired certificate, unavailable revocation status | Test with and without valid signing-time evidence. Agree first on timestamp policy, maximum staleness and treatment of unknown status; record any need for external calls. |
| Development exception applied to production; workload supplies a new root | Reject unauthorized policy changes. Record verification separately from deployment permission and preserve mandatory digest checks. |
| Feasibility on a constrained device before technology selection | Measure resource use for each candidate. Disclose untested paths, including independent device enforcement and runtime image checks. |
| Cross-vendor interoperability before GA | Run the [R2 acceptance scenarios](#r2-acceptance-scenarios) on independently developed Margo products, which may share verification libraries. Check each result against the published expectation. |

## What would change the choice?

Prefer Notary if its existing decision rules match the agreed outcomes and materially reduce implementation and maintenance work.
Prefer Cosign if reusing Sigstore infrastructure and tooling justifies the additional policy work.
Inherited coverage, disconnected operation and deployment modes are Margo design choices that could be specified on top of either format.
If neither candidate meets an agreed mandatory requirement, address that gap before selecting one.

Before adoption, compare the same publisher, artifacts, operator intent and disconnected registry against both designs.
Record where an implementation needs additional policy code, where outcomes differ deliberately, and what each verifier costs on the same device.
The [acceptance tests](cosign.md#9-acceptance-tests) describe evidence still needed for the Cosign alternative; this comparison does not claim those tests have passed.
