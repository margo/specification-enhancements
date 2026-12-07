# SUP-03: OCI Artifact Signing for Margo

| Field | Value |
|-------|-------|
| SUP ID | SUP-03 |
| Title | OCI Artifact Signing for Margo |
| Status | Draft — Cosign alternative |
| Category | Cat 2 — Enhancement |
| Depends on | SUP-00 "The Helm Way" (PR #67, MERGED), SUP-01 "Compose OCI" (PR #68, MERGED) |
| Anchor feature | margo/specification issue #138 |

## Owner

The original Notary Project proposal was prepared by @javatask — Andrii Melashchenko, Belden Inc. This draft is a Cosign alternative derived from [PR #100](https://github.com/margo/specification-enhancements/pull/100), not an adopted requirement.

## Changes from v1.1

This revision retains SUP-03's artifact scope, detached signatures, phased adoption and operator-controlled trust. It replaces the Notary Project wire format and policy with one constrained Sigstore profile. Reviewers can find the format and cryptographic changes in §§1–3, the verification and trust changes in §§4–5, and the adoption delta in §6.

## Summary

This SUP defines the digital signature requirements for Margo OCI artifacts. It specifies which Margo artifacts require signatures, how verification is performed, and how publisher signing material is distributed to enable trust. Cosign v3 is the reference implementation; conformance is to the profile, not to a particular CLI.

## Reason for proposal

- The Margo specification recommends Application Package signing but does not define an interoperable signing profile.
- No standardized verification workflow exists for WFM or WFM Client implementations.
- No trust policy framework defines how operators configure signature acceptance criteria.
- Registry access control answers who can upload or fetch an artifact. A signature answers whether an approved publisher signed the exact OCI object selected for deployment. Neither a successful pull nor a digest check alone establishes publisher identity.

## Requirements alignment acknowledgement

This SUP addresses the following features from the TWG Feature Backlog:

- [margo/specification issue #138](https://github.com/margo/specification/issues/138) — OCI artifact signing and verification
- [margo/specification issue #36](https://github.com/margo/specification/issues/36) — Application package integrity

| Acceptance criterion | SUP-03 coverage |
|---|---|
| Signing model defined for OCI artifacts | §§2–3 Signing obligations and cryptographic profile |
| Verification workflow for WFM | §4 Verification |
| Trust policy configuration | §5 Publisher signing material |
| Publisher signing material and provisioning | §5 Publisher signing material |
| Conformance obligations per actor | §6 Conformance actors and obligations |

**Scope boundary:** Publisher signing material and trust policy are provisioned over an operator / device-management channel distinct from the Margo Management Interface. The device-management protocol and signing of Desired State itself are outside this SUP.

## Technical proposal

### 1. Normative references

| Specification | Reference |
|---|---|
| OCI Image Specification | [v1.1.0](https://github.com/opencontainers/image-spec/tree/v1.1.0) |
| OCI Distribution Specification | [v1.1.0](https://github.com/opencontainers/distribution-spec/blob/v1.1.0/spec.md#listing-referrers) |
| Sigstore bundle schema | [Sigstore protobuf specifications v0.5.0](https://github.com/sigstore/protobuf-specs/tree/v0.5.0) |
| OCI bundle attachment | [Cosign v3.0.4 OCI bundle specification](https://github.com/sigstore/cosign/blob/v3.0.4/specs/BUNDLE_SPEC.md) |
| in-toto Statement | [Statement v1](https://github.com/in-toto/attestation/blob/v1.1.2/spec/v1/statement.md) |
| Internet X.509 PKI certificate and CRL profile | [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) |
| Internet X.509 PKI time-stamp protocol | [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161) |

### 2. Signing obligations

| Artifact | Signer | GA requirement |
|---|---|---|
| Application Package manifest | Application Developer | **MUST** sign |
| Compose Archive OCI manifest or index | Application Developer | **MUST** sign |
| Helm Chart OCI manifest or index | Application Developer | **MUST** sign |
| Container images published by the developer | Application Developer | **SHOULD** sign |

Signing obligations apply to artifacts the Application Developer directly publishes to a registry and are subject to the adoption staging in §6. Test publisher conformance on the published artifact and its signatures, not the publisher's private CI process. Application Developers **SHOULD** verify the published form against an equivalent policy as a release check. Upstream third-party container images are outside the publisher signing obligation; operators may require separate provenance or grant explicit, scoped exceptions.

### 3. Cryptographic profile

- **Target.** Sign the SHA-256 digest of the exact top-level OCI manifest or index selected for the artifact. The signature on an index commits to its child descriptors; a verifier of a selected child **MUST** follow and check the descriptor chain. It does not count as a standalone signature on the child, nor cover images identified by mutable references inside chart or Compose payloads.
- **Envelope and signed binding.** Use a Sigstore v0.3 bundle carrying a DSSE envelope with payload type `application/vnd.in-toto+json`. The payload is an in-toto Statement v1 with `_type` set to `https://in-toto.io/Statement/v1`, `predicateType` set to `https://sigstore.dev/cosign/sign/v1`, and a single subject identifying the target by its `sha256` digest. The verifier **MUST** check this signed binding, not just the unsigned OCI `subject` or predicate annotation. Legacy digest-derived Cosign signature tags, Notary envelopes and other attestations do not satisfy the baseline.
- **OCI representation.** Use an OCI 1.1 image manifest with `subject` identifying the target manifest or index, an empty config descriptor, and one bundle layer. Both the referrer's `artifactType` and the bundle layer's `mediaType` are `application/vnd.dev.sigstore.bundle.v0.3+json`. Publish in the target repository.
- **Publisher credential.** The mandatory-to-implement signing algorithm is ECDSA P-256 with SHA-256. The bundle carries an X.509 leaf certificate with `digitalSignature` key usage and `id-kp-codeSigning` extended key usage. The verifier validates the certificate path to an operator-approved root, with operator-provisioned intermediates where needed, and checks an exact, authorized URI SAN under the trust-policy entry for the artifact. A trusted CA alone does not authorize a publisher. A private PKI, including a lab CA, can issue baseline credentials. Raw-key, public or private keyless, and other signing modes may coexist as separately profiled evidence but do not substitute for a baseline signature.
- **Trusted signing time.** Require a bundled RFC 3161 timestamp over the DSSE signature value, validated against operator-approved TSA trust material. Evaluate the publisher certificate path at the authenticated signing time, rejecting timestamps outside the certificate validity window or in the future relative to the verifier's trusted clock. This permits verification after signing-certificate expiry, subject to operator policy. Missing or invalid timestamps do not satisfy this profile. The baseline does not require Rekor, Fulcio, public certificate-transparency evidence, or public TUF services. That choice does not provide transparency-log inclusion evidence.

Cosign v3.0.4 is the initial implementation reference: [signed statement construction](https://github.com/sigstore/cosign/blob/v3.0.4/cmd/cosign/cli/sign/sign.go#L157-L208), [bundle publication](https://github.com/sigstore/cosign/blob/v3.0.4/pkg/oci/remote/write.go#L395-L411), and [verification options](https://github.com/sigstore/cosign/blob/v3.0.4/pkg/cosign/verify.go#L227-L277). The combination above is a proposed interoperability profile, not a claim that an unconfigured Cosign invocation enforces it.

### 4. Verification

1. Resolve the artifact reference to a digest and verify the digest of the selected OCI manifest or index. If an expected digest was supplied, require a match. Treat a tag as a lookup input, not a verified identity.
2. Select the operator-authorized policy for the artifact's repository or approved mirror mapping. Discover candidates via the OCI 1.1 Referrers API or, where unavailable, the OCI 1.1 referrers tag fallback. Check pagination, referrer and layer descriptors, and the target association before reading a bundle. Discovery hints may narrow the search but cannot substitute for verification.
3. Verify the bundle, its signed digest binding, certificate path, required timestamp and scoped publisher identity. A required artifact passes only if at least one baseline signature satisfies the full policy; malformed, unrelated or unauthorized candidates do not count.
4. Use the verified digest for every subsequent handoff and pull of that artifact. Do not resolve the original tag again. If an actor cannot preserve the verified identity to the point of use, it **MUST NOT** report enforced verification for that path.
5. On failure for a required artifact, deny authorization or abort deployment, as applicable. Record the digest, decision, policy version and reason (e.g. missing signature, malformed evidence, unauthorized signer, mismatched digest, unavailable evidence or stale trust material). Allocation of a standard Margo verification-failure status code is deferred; failure enforcement is not.

### 5. Publisher signing material

Publisher signing material is the set of artifacts an Application Developer provides to enable downstream signature verification. The publisher supplies its signing CA material, required intermediates, intended publisher URI SAN and a suggested repository scope as onboarding inputs. TSA trust material is also required for verification.

The operator independently authenticates and approves these inputs; an artifact or a bundled certificate cannot appoint its own trust anchor. Each active policy entry identifies the authorized repository scope (including any approved mirror mapping), exact publisher identity, permitted signing trust anchors and associated TSA trust. The operator controls policy versions, freshness limits, and trust updates. This proposal specifies policy semantics, not a common policy file syntax or a new distribution protocol. Publisher inputs are not per-artifact policies the verifier activates automatically.

Provision policy and trust through the operator/device-management plane. The WFM **MUST NOT** use Desired State or other Margo Management Interface messages to introduce or change the device's artifact-signing trust. The party that tells a device what to run cannot thereby tell it what to trust.

For an air-gapped deployment, import the target, the detached referrers, and the evidence needed to verify them. Provision trust and policy separately. An in-plant mirror must preserve the target manifest bytes, signature evidence and discoverable association. An OCI layout can transport these objects for import; a verifier reading that layout directly needs a compatible local discovery mechanism, which is not standardized here. A digest-preserving copy without referrers is insufficient. A registry rename alone need not change the digest, but rewriting a chart or Compose payload produces a different artifact requiring a new verification decision and, if required, a new signature. The operator must explicitly authorize mirror scope rather than trusting all locations by digest.

The signer needs access to its signing key and a TSA at signing time; these may be internal services. The disconnected verifier needs the carried evidence, provisioned trust, policy, and a trusted clock, not a connection to the TSA or public Sigstore. It cannot learn about new revocations or compromises until the operator supplies updated trusted information. In enforcing mode, missing or stale trust information required by policy fails closed. A timestamp does not prove an absence of compromise or confer legal qualification.

### 6. Conformance actors and obligations

| Actor | Obligation | Transition | GA specification release |
|---|---|---|---|
| Application Developer | Application Package and publisher-distributed Helm and Compose OCI components carry a baseline signature. | **SHOULD** | **MUST** |
| Application Developer | Container images directly published by the application publisher carry a baseline signature. | **SHOULD** | **SHOULD** |
| WFM | Verify required signatures before authorizing deployment. | **SHOULD** | **MUST** |
| WFM Client | Independently verify required artifacts it fetches or deploys, before using them. | **MAY** | **SHOULD** |

During transition an operator **MAY** explicitly allow unsigned artifacts for selected scopes, with a recorded outcome that distinguishes them from successfully verified artifacts. At GA the WFM **MUST** reject a required artifact without an applicable trust entry or a valid authorized signature; there is no implicit skip. This does not turn the recommendation to sign publisher images into a universal image-signing mandate.

### 7. Known limitations

1. **Mutable tag references between tiers.** The Application Package signature does not authorize separately resolved Helm/Compose artifacts or images. An application-level digest chain is possible only for dependencies that are explicitly pinned and checked. [Specification PR #239](https://github.com/margo/specification/pull/239) proposes optional component pins; it is separate from this signing profile. Compose archive layer-integrity verification still applies independently of publisher signature verification.
2. **WFM Client cannot necessarily interpose on image pulls.** The profile does not claim that WFM Clients can intercept arbitrary container-engine pulls. A runtime adapter that enforces image policy must ensure that the image actually pulled is the one evaluated.
3. **Publisher signing material distribution is a device-management concern.** This SUP defines the plane boundary, not the protocol for automatic provisioning.
4. **No machine-readable "declared-unsigned" mechanism.** Operators handle third-party or unsigned images through their policy; an application declaration is not a substitute for operator authorization.

### 8. Affected specification files

Add the common signing and trust-policy requirements to Margo Core, reference them from the Application Registry and workload-management requirements, and coordinate artifact identification and verification hooks with the Helm and Compose deployment specifications. Do not introduce a Desired State signature or repurpose MIAF identities for publisher signing. A separate change may address desired-state signatures or automated trust provisioning.

### 9. Acceptance tests

Before advancing this profile, publish interoperable test vectors and demonstrate the proposed combination with pinned tools and at least two independent verifiers. Include:

- Successful offline verification of a private-PKI, timestamped signature, with no public Sigstore network access and no Rekor/SCT evidence. Include an intermediate CA and expiry-after-signing case.
- Rejection of unsigned content, wrong digest, mismatched referrer association, wrong SAN, untrusted CA, untrusted or missing TSA evidence, and a timestamp outside certificate validity.
- Round trips against native OCI Referrers API and OCI fallback, including a paginated result, digest-preserving mirroring, and a mirror missing the signature. Test both a manifest and an index with a selected platform child.
- Rejection of tag movement between verification and use, rejection on stale required trust information, and preservation of trust when a WFM attempts to supply replacement roots through the workload interface.

Evaluate verifier footprint on representative devices before tightening device-side obligations. This draft does not claim that external demos, tool defaults, or eIDAS/CRA compliance establish Margo conformance.

## Alternatives considered

### Comparison with the Notary Project / Notation proposal

The comparison is against the [requirements and rationale in PR #100](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md). The goal is to cover the same use cases and security requirements, not to read Notation policy files, reproduce Notary's workflow step for step, or verify its signature envelopes. Coverage below is at the proposal level; it does not establish implementation parity.

| PR #100 requirement or selection argument | Cosign/Sigstore proposal and remaining differences |
|---|---|
| OCI-native signing for Margo artifacts, including registry replication | §§2–4 cover the same artifact tiers with detached Sigstore bundles bound to the target digest. §5 requires a mirror to preserve both the target and discoverable signature evidence; preserving the digest alone is not enough. |
| A common verification workflow and conformance obligations for WFM and WFM Client | §§4 and 6 define verification, failure outcomes and phased actor obligations, and require the verified digest to be carried through to deployment. As in PR #100, GA independent client verification is recommended rather than mandatory; central enforcement therefore trusts the WFM. |
| Configurable trust policy and publisher signing material | §5 covers repository-scoped publisher authorization, operator-approved private CA and TSA trust, and out-of-band provisioning. The draft uses an exact URI SAN instead of Notary's X.509 subject-DN matching. Both can scope publisher authorization, but the identity rules are not interchangeable. The Cosign draft does not import the Notary policy-file format or its verification levels. |
| Enterprise PKI and operation without public internet access | §§3 and 5 propose managed-key signing with a private CA, carried timestamp evidence and locally provisioned trust. Public Fulcio, Rekor and certificate-transparency evidence are not required in this profile. PR #100's objection to public-keyless Cosign does not rule out this mode. A TSA must be reachable when obtaining a timestamp; offline revocation and trust freshness still need defined decision rules. |
| Certificate expiry and trusted signing time | Both approaches can validate RFC 3161 evidence. PR #100's strict baseline accepts an otherwise valid signature while the signing certificate is current and requires usable timestamp evidence after expiry. This draft requires a timestamp on every baseline signature, which adds a signing-time dependency. That is a profile choice, not a Cosign limitation. |
| A common cryptographic baseline aligned with MIAF | Both proposals specify a mandatory baseline. PR #100 requires P-256/SHA-256 and RSA-PSS/SHA-256 with an RSA modulus of at least 3072 bits; this draft requires P-256/SHA-256 only. If RSA-PSS support is a Margo requirement, this is a gap. DSSE instead of COSE/JWS is a wire-format difference, not a feature gap by itself. |

**Con of Cosign/Sigstore: Margo must define and maintain the verification policy.** The Sigstore bundle format defines how signature evidence is packaged, not which evidence Margo verifiers must accept or reject. PR #100 adopts Notary Project's trust policy and verification workflow by reference; the Cosign alternative must specify those decisions on top of the bundle format, including publisher authorization, timestamp handling, and offline trust and revocation behavior. This adds specification, implementation, and conformance-testing work for Margo and creates a risk that verifiers make different decisions if the rules are underspecified.

Margo can reduce that work by reusing selected [Notary Project v1.1.0 policy rules](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md), such as selecting policy by repository and distinguishing integrity, authenticity, timestamp and revocation outcomes. Any reuse should explicitly map those rules to Sigstore evidence and identify the deviations. For example, Notary's optional signed artifact expiry is separate from certificate expiry and would need an equivalent signed claim if Margo requires it. This proposal does not adopt the Notary policy or workflow wholesale.

**Reason to consider Cosign/Sigstore.** A single constrained profile lets Margo reuse the Sigstore bundle format and Cosign tooling without requiring every verifier to support every Cosign mode. Compare equivalent private-PKI and disconnected deployments, not enterprise Notation against public-keyless Cosign. The profiles are not wire compatible; publishers may attach both formats during migration, but only the Cosign/Sigstore baseline satisfies this alternative.

#### Upstream project activity

GitHub snapshot collected on 2026-12-08 UTC. The 30-day window is 2026-11-08 through 2026-12-07; the 365-day window is 2025-12-08 through 2026-12-07. Commit counts use the default branch. Issue counts exclude pull requests; open issues are a point-in-time count, and closed issues are counted by closure date. Releases are the latest non-prerelease GitHub releases, not necessarily the versions pinned by this proposal.

| Repository | Latest release | Last default-branch commit (through Dec 7) | Commits (30d / 365d) | Open issues | Issues closed (30d / 365d) |
|---|---|---|---:|---:|---:|
| [Notary Project specifications](https://github.com/notaryproject/specifications) | [v1.1.0](https://github.com/notaryproject/specifications/releases/tag/v1.1.0), 2024-08-29 | [`d4b62b9`](https://github.com/notaryproject/specifications/commit/d4b62b949228911bd5e62da4f5f8dd38682d293a), 2025-05-20 | 0 / 0 | 14 | 0 / 0 |
| [Notation CLI](https://github.com/notaryproject/notation) | [v1.3.2](https://github.com/notaryproject/notation/releases/tag/v1.3.2), 2025-04-27 | [`9ba75db`](https://github.com/notaryproject/notation/commit/9ba75db55de47e084cc969d4d92fc7f38ce4d37a), 2026-10-19 | 0 / 7 | 55 | 0 / 10 |
| [Cosign](https://github.com/sigstore/cosign) | [v3.1.6](https://github.com/sigstore/cosign/releases/tag/v3.1.6), 2026-11-25 | [`7e6aad1`](https://github.com/sigstore/cosign/commit/7e6aad1e14b144a49e5613f22515160aaa8275bd), 2026-12-07 | 49 / 351 | 124 | 4 / 263 |

Cosign shows more recent releases and more default-branch and issue-closing activity in these windows. That is one maintenance signal, not proof of better security or interoperability. A stable specification is not directly comparable to a CLI, and these counts do not cover related repositories or establish that a project is abandoned. Assess release support, vulnerability response and profile fit separately.

### Other alternatives

**In-band signature fields in LinkML.** Embedding signature data as schema fields creates a circular dependency: the signature covers the manifest content, but adding the signature to the manifest changes the content that was signed.

**OCI manifest annotations.** Writing signature data into manifest annotations mutates the manifest digest, invalidating any signature computed over the original content.

## Companion documents

- [SUP-03 Implementation Guide](cosign-guide.md) — Non-normative guidance with worked examples.
