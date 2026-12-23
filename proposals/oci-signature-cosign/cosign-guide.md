# Implementation Guide: OCI Artifact Signing with Cosign/Sigstore

| | |
|---|---|
| Status | Informative companion to the `cosign` proposal |
| Source | Adapted from the Notary Project guide by Andrii Melashchenko, Belden Inc., in PR #100 |

## 1. Purpose

This guide accompanies the [Cosign/Sigstore proposal](cosign.md), a separate proposal under consideration alongside [SUP-03 (Notary Project/Notation, PR #100)](https://github.com/margo/specification-enhancements/pull/100).
It explains the Cosign/Sigstore workflow, PKI deployment choices, operator policy inputs and disconnected deployment tests.
Only the Cosign/Sigstore proposal defines the requirements illustrated here.

## 2. How Cosign/Sigstore signing works

### 2.1 Detached referrer architecture

Cosign stores new-format signatures as separate OCI artifacts linked to the signed artifact by the referrer's `subject` descriptor.
The signature never modifies the target artifact's manifest or digest.
Multiple parties can independently sign the same artifact.
Copying identical target bytes preserves the digest, but verification at a mirror also depends on copying the evidence, making it discoverable, and authorizing the destination scope in operator policy.

```text
Target OCI manifest or index  ◄── subject ──  Signature referrer manifest
                                                     │ layers[0]
                                                     ▼
                                              Sigstore v0.3 bundle
                                                     │
                                                     ▼
                                          DSSE-signed in-toto statement
                                             containing target digest
```

### 2.2 Signature manifest structure

The referrer is an OCI image manifest with an empty config descriptor and one bundle layer.
Its `artifactType` and the bundle layer's `mediaType` are both `application/vnd.dev.sigstore.bundle.v0.3+json`.
The `subject` descriptor identifies the target.
The bundle contains the DSSE envelope, publisher certificate and timestamp evidence.
See the [pinned OCI bundle specification](https://github.com/sigstore/cosign/blob/v3.0.4/specs/BUNDLE_SPEC.md) for the descriptor layout.

The referrer and its annotations help locate candidates; they do not prove a publisher signed them for the target.
Check that the verified DSSE payload is an in-toto Statement v1 with the Cosign signing predicate and that its signed subject digest matches the selected target.

### 2.3 Discovery protocol

Look up referrers in the target repository by the target manifest or index digest.
With the OCI 1.1 Referrers API, follow pagination.
Where the API is not available, use the [OCI 1.1 referrers tag fallback](https://github.com/opencontainers/distribution-spec/blob/v1.1.0/spec.md#listing-referrers).
The fallback index is not the legacy Cosign `.sig` tag.
Select bundle candidates, then check each referrer manifest and bundle layer against their descriptors.

For a disconnected environment, copy the target and its referrers into the local registry and verify discovery there.
An OCI layout can transport these objects, but this guide does not assume that every tool discovers referrers directly from a layout.
When a chart or Compose payload is repackaged to change an embedded reference, it has a different digest; the old signature does not cover the repackaged artifact.

### 2.4 What the signature protects

The signature binds publisher evidence to one OCI root digest.
A signed index commits to its child descriptors; verify the chain to the selected platform without treating the child as independently signed.
For example, a signed Application Package (layer 3) can cover a Helm chart or Compose artifact (layer 2) if the package commits to the component digest.
It can also cover a container image (layer 1) if the component commits to the exact image digest used.
Verify every link and check that operator policy authorizes the upper-layer signer to cover the lower-layer artifact.
A mutable tag without a committed digest, or an override to a different digest, breaks that path; it does not invalidate coverage on other branches.

## 3. Verification walkthrough

### 3.1 Verification steps

| Step | What happens | Example failure |
|---|---|---|
| 1. Resolve and pin | Resolve the target once, validate its manifest or index bytes, and compare any expected digest. | Registry returns content that does not match the selected digest. |
| 2. Select policy | Match the repository or approved mirror mapping to operator policy. | No trust entry covers a required artifact. |
| 3. Discover evidence | Retrieve referrers and validate the association and bundle descriptor. | The mirror copied the artifact but dropped the signature. |
| 4. Check signed claims | Verify the DSSE signature and match its signed subject against the resolved digest. | The referrer points to the right artifact but the signed subject does not. |
| 5. Establish signing time | Verify the bundled RFC 3161 timestamp over the DSSE signature using approved TSA trust and a trusted clock. | Timestamp is missing, untrusted, or in the future. |
| 6. Authorize the signer | Validate the signing certificate path at the authenticated signing time, then match the exact authorized URI SAN for that scope. | The publisher's CA is approved, but this URI SAN is not authorized. |
| 7. Hand off the result | Pass the result with its evaluated digest; never transfer that result to another digest. Check the descriptor chain for a selected index child. | A later pull falls back to the original tag. |

For a verified result, at least one direct signature or inherited path must pass all applicable checks.
Distinguish a missing signature, an untrusted signature and unavailable evidence in the report.
Record the digest, mode, signature result, severity, policy version and reason separately from any deployment decision.

#### Example: one artifact, two signing approaches

A publisher attaches Cosign and Notary signatures to the same Application Package digest.
Under the [coexistence rule](cosign.md#coexistence-of-signing-approaches), the operator chooses the eligible approaches independently of the publisher.
The table shows verifier outcomes in `fail` mode for intact content, not admission decisions.
A check counts only if the verifier supports the approach and validates the complete signature against the applicable policy.

| Successful checks for this digest | Default (Cosign) | Cosign or Notary | Cosign and Notary |
|---|---|---|---|
| Both | Verified | Verified | Verified |
| Cosign only | Verified | Verified | Hard failure |
| Notary only | Hard failure | Verified | Hard failure |
| Neither | Hard failure | Hard failure | Hard failure |

Record which approach passed.
A Notary-only result can satisfy the signature checks under an explicit alternative policy, but it does not prove publisher conformance to the Cosign baseline.
Two formats do not necessarily imply two independent signers.
See [signing identities and trust models](cosign-comparison.md#signing-identities-and-trust-models) for how to distinguish a developer, a release workflow and an independent approver.

#### Example: threshold-based admission control

An operator requires the publisher's signature **and** approvals from at least two of five authorized reviewers for the same container image digest.
The publisher does not count toward the reviewer threshold.
Two signatures from one reviewer, even in different formats, count as one approval.
The verifier needs a trusted mapping from each reviewer's credentials to a distinct identity, including during key rotation.
If it cannot establish two distinct reviewers, it returns a hard failure in `fail` mode.
The following Kubernetes admission controller is an example of an external integration, not part of the signing specification.

Connaisseur v3.14.1 illustrates how Kubernetes admission tooling can implement this pattern.
Its [Cosign validator](https://github.com/sse-secure-systems/connaisseur/blob/v3.14.1/docs/validators/sigstore_cosign.md#multi-signature-verification) supports a `threshold` across configured trust roots and a `required` set.
With one separately configured root per signer, a threshold of three including the required publisher implements the example.
Three roots are not necessarily three independent identities; the operator must ensure that the mapping reflects the intended separation of duties.

For this use case, Connaisseur offers more direct support with Cosign than with Notation.
Its [Notation validator](https://github.com/sse-secure-systems/connaisseur/blob/v3.14.1/docs/validators/notation.md#L209-L216) documents CA-level trust and cannot distinguish individual signers under a shared CA by certificate subject.
This is a limitation of that integration, not of Notary signatures.
The example concerns Kubernetes image admission, not verification of Margo packages, Compose components or the complete §3 profile.

#### Example: a Notary-only policy

An application consumer and its suppliers agree to use Notation.
The suppliers keep publishing the required Cosign coverage and add Notary signatures.
Other consumers can use Cosign without joining the agreement.
The operator configures a verifier that supports both formats to accept only Notary signatures for this scope.
The verifier remains conformant because it still implements Cosign verification and declares both approaches.
A verifier that implements only Notary does not conform to the Margo signing profile.

Before onboarding a new supplier, check the formats supported by the WFM and any independently verifying devices.
If the supplier publishes only the baseline, the verifier can verify that signature, but it does not satisfy the configured Notary-only policy.
In `fail` mode the verifier returns a hard failure until the supplier adds the agreed coverage or the operator explicitly changes the policy to accept Cosign.
This is not a reason to switch automatically to `skip`.

### 3.2 Choosing how to report signature failures during transition and at GA

Consider the same intact but unsigned Application Package in three environments.
In production, the default `fail` mode returns a hard failure to the caller.
An operator can configure `audit` for an integration device group to run the same checks but report the failure as a warning.
Both modes record the signature result as `failed`; neither decides whether the workload is admitted.
For an isolated development device, the operator can explicitly configure `skip` to omit signature checks and report `skipped`.
Neither exception makes the package signed or changes the publisher's obligations.

Configure these exceptions through operator management, not in the application or Desired State.
A development label supplied by the publisher cannot relax production policy.
In every mode, keep the digest handoff and mandatory OCI integrity checks: a manifest, index or required layer that fails its expected digest check produces a hard failure.
See [Cosign draft §4](cosign.md#signature-checks-and-failure-reporting).

## 4. PKI deployment models

### 4.1 Private CA (development and laboratory)

Use a lab CA, a P-256 publisher key and a leaf with `digitalSignature`, `id-kp-codeSigning`, and the exact URI SAN in the test policy.
Configure a lab TSA; a signature without a valid timestamp is not a test of this baseline.
Keep lab trust separate from production trust.
Test acceptance with the approved SAN, then rotate just the SAN to confirm that a different certificate from the same CA is not enough.

### 4.2 Enterprise PKI (production)

Use the organization's signing CA and operator-approved TSA; the signing key can be managed through compatible enterprise key storage.
At publish time, sign the selected OCI digest with the publisher certificate, attach timestamp evidence, and check that the registry can return the new-format bundle.
At verification time, provision local publisher and TSA trust, require the signed timestamp, enforce the publisher URI SAN and exact digest, and use the policy's trust-freshness rule.

Do not rely on Cosign defaults or legacy certificate flags as a profile check.
A reference implementation needs to select the v0.3 bundle workflow, use explicit private trust inputs, and configure it not to require public TUF, Rekor or SCT evidence.
Disabling public evidence checks does not disable the baseline's signature, timestamp, certificate path or publisher authorization checks.
Exact commands and example output should accompany the pinned conformance vectors once the complete private-PKI profile has been tested.

### 4.3 Regulated production

An organization may have qualified-seal, custody or audit requirements in addition to this profile.
Check those separately against the actual key service, certificates, timestamps and validation process.
A passing baseline signature is not evidence of eIDAS qualification or CRA compliance.

### 4.4 Comparison matrix

| Criterion | Laboratory | Enterprise PKI | Disconnected verification |
|---|---|---|---|
| Publisher trust | Isolated lab CA and URI SAN | Approved enterprise CA path and URI SAN | Same trust policy, provisioned locally |
| Timestamp | Lab TSA, explicitly trusted | Approved enterprise or external TSA | Bundled evidence; no TSA connection at verification time |
| Artifact distribution | Test OCI registry | Publisher registry or authorized mirror | Target and referrers imported into an authorized local mirror |
| Trust updates | Lab provisioning | Operator-managed lifecycle | Transfer approved updates and enforce freshness limits |

### 4.5 Provisioning trust at fleet scale

Treat publisher material as input to operator onboarding.
Apply policy and trust updates through device management, not through Desired State.
Do not silently accept expired trust information for a required artifact in `fail` mode.
A disconnected verifier cannot learn of new revocation or compromise before trusted updates reach it; a timestamp does not solve that problem.

### 4.6 Verifying Rekor evidence in an air-gapped environment

A verifier in an air-gapped environment can check that a supplier logged a signing event without contacting Rekor.
The publisher needs access to the log when recording the event; the verifier can validate the resulting evidence later.
This is an optional check in addition to the [baseline signing requirements](cosign.md#3-cryptographic-profile).

1. **Before transfer:** The connected publisher records the signing event in Rekor and exports the artifact and its signature bundle.
   For offline proof of inclusion, retain the log entry, its Merkle inclusion proof and the signed log checkpoint.
   A log URL, entry identifier or promise of future inclusion is not proof of inclusion.
2. **At import:** Preserve the bundle and its association with the target digest.
   Provision the approved log key and applicable CA and timestamp trust through the operator's separate trust channel.
   Do not accept a log key merely because it arrived with the artifact.
3. **Within the target environment:** Verify the artifact signature, publisher authorization and signing time.
   Check that the log entry describes that signature and signing credential, validate the checkpoint with the trusted log key, and verify the inclusion proof against the checkpoint's root.
   Record the checkpoint and result for later audit.
   This establishes inclusion at that checkpoint, not the log's current state or the signer's current revocation status.

If both signing and verification take place inside an isolated network, an operator can run a private Rekor instance.
This also avoids publishing sensitive signing metadata to a public log, but makes the operator responsible for operating the log and distributing trusted log keys and updates.
Operators who only verify imported releases do not need to host a log.

**Offline acceptance check:** Block external access and verify a release with complete evidence.
Repeat with a missing proof and with an untrusted checkpoint.
Neither case should report verified inclusion.
If operator policy requires inclusion, apply the configured verification mode; if not, report the optional check separately from baseline verification.
See [Sigstore's log verification implementation](https://github.com/sigstore/sigstore-go/blob/v1.1.4/pkg/verify/tlog.go) and the [comparison of signing and verification dependencies](cosign-comparison.md#optional-keyless-signing-and-transparency-evidence).

## 5. Publisher signing material examples

### 5.1 Directory structure

One publisher might deliver the following onboarding material.
The layout is illustrative, not a standard:

```text
publisher-onboarding/
  publisher-root.pem
  publisher-intermediates.pem
  README.md  # suggested repository scope and intended publisher URI SAN
```

The operator separately validates the TSA trust material, which may come from a different source.
A delivered certificate is a proposal for trust, not proof that an operator has approved it.

### 5.2 Trust policy inputs

| Input | Example operator decision |
|---|---|
| Repository scope | Authorize `registry.example.com/acme/pump-monitor` and map it explicitly to `local-registry.example/acme/pump-monitor`. |
| Publisher identity | Require the exact URI SAN `https://acme.example/publishers/pump-monitor`. |
| Signing and timestamp trust | Approve the Acme signing CA path and separately approve the organization's TSA trust. |
| Lifecycle | Record policy version, freshness requirements and what to do when trusted information is stale. |

These inputs are semantic examples, not a Cosign policy-file format or a Margo schema.

### 5.3 Operator installation

1. Confirm publisher identity and trust material through an independently trusted onboarding channel.
2. Provision approved policy and trust to WFM and participating device verifiers through operator management.
   Do not load policy from the artifact or the Margo workload payload.
3. Import the target and referrers.
   With public network access disabled, verify an approved artifact at the mirror and record the result.
4. Repeat with a missing referrer, a different signer, a stale trust update and a moved tag.
   Confirm that failure is reported and that a successful verification never authorizes a later pull by the original tag.

## 6. Third-party / unsigned artifacts

A publisher signing a chart or Compose component does not vouch for what a mutable upstream image tag resolves to.
If an operator wants runtime image enforcement, configure policy and require the runtime to use the evaluated digest.
An operator may use separate upstream evidence or scope an exception to a particular upstream artifact.
Do not confuse that exception with a successful signature verification or apply it to enrollment of required publisher artifacts.

## 7. References

- [Cosign/Sigstore proposal](cosign.md) — normative profile and acceptance tests for this draft.
- [Cosign v3.0.4 OCI bundle specification](https://github.com/sigstore/cosign/blob/v3.0.4/specs/BUNDLE_SPEC.md) and [verification options](https://github.com/sigstore/cosign/blob/v3.0.4/pkg/cosign/verify.go#L227-L277).
- [Sigstore bundle schema](https://github.com/sigstore/protobuf-specs/tree/v0.5.0) and [in-toto Statement v1](https://github.com/in-toto/attestation/blob/v1.1.2/spec/v1/statement.md).
- [OCI Distribution Specification v1.1.0](https://github.com/opencontainers/distribution-spec/blob/v1.1.0/spec.md#listing-referrers), [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280), and [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161).
