# SUP-03: Cosign/Sigstore compared with Notary Project/Notation

This is an informative companion to [the Cosign proposal](cosign.md). It compares the six points in its [summary table](cosign.md#comparison-with-the-notary-project--notation-proposal) with [PR #100, revision 91ed410](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md) and its [original implementation guide](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature-guide.md). It compares proposed behavior, not measured results or adopted Margo requirements.

**The main choice is who defines the verification rules.** PR #100 adopts the Notary Project v1.1.0 specifications, including a policy model and verification workflow. Notation is an implementation. The alternative uses Sigstore bundles and Cosign v3.0.4 as an implementation reference. It gives Margo more control over deployment policy, but also makes Margo responsible for specifying and testing more of that policy. Neither choice requires a device to run the signing CLI.

Consider a publisher shipping a pump-monitoring application to a plant. Its Application Package references a Helm chart or Compose component, which in turn selects an image. The operator mirrors these artifacts into a disconnected registry and uses a Workload Fleet Manager (WFM) to deploy them. What can each proposal tell the operator about the software that will run?

## 1. OCI signing, dependency coverage and mirroring

**Both proposals** attach evidence without modifying the target manifest. PR #100 discovers Notary signature referrers and verifies a COSE or JWS envelope. The [Notary workflow](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/signing-and-verification-workflow.md) checks the signed target descriptor, including digest, media type and size. The Cosign draft discovers a [Sigstore bundle referrer](https://github.com/sigstore/cosign/blob/v3.0.4/specs/BUNDLE_SPEC.md) and checks the algorithm and digest in the [signed in-toto statement](https://github.com/sigstore/cosign/blob/v3.0.4/cmd/cosign/cli/sign/sign.go#L157-L208). The OCI `subject` helps find the evidence; it does not authenticate the target. The two formats are not interchangeable.

**Which artifacts need separate signatures?** PR #100 calls for signatures on the publisher's Application Package and deployment components at GA. The [Cosign draft, §2](cosign.md#2-signing-obligations), also allows a verified upper-layer signature to cover a lower layer. This is a Margo design choice, not a unique property of Cosign.

| What the plant receives | Consequence under the Cosign draft |
|---|---|
| Signed package → pinned component → pinned image | One signature can cover all three layers if every digest is checked through to use and the operator authorizes the signer for each covered artifact. It does not prove that the image's original author signed it. |
| Signed package → component selected only by tag | The package authenticates the tag text, not the component it resolves to. The required component needs its own valid signature or another verified path. |
| Pinned component → image changed by a deployment override | Coverage of the component can still hold. It does not extend to the replacement image. Image enforcement depends on operator policy and runtime support. |

**What survives a mirror?** Copying target bytes unchanged can preserve the signed digest. A usable mirror also needs the evidence and an authorized repository scope. [OCI referrer discovery](https://github.com/opencontainers/distribution-spec/blob/v1.1.0/spec.md#listing-referrers) is repository-local. A copy that omits referrers can therefore fail verification even though the target is unchanged. Rewriting an embedded registry name and repackaging a chart changes the chart digest; the original evidence no longer covers it. With inherited coverage, the parent pin must also be updated and coverage re-established up to the signed root.

## 2. Who verifies, and what reaches the device?

[PR #100, §6](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md#L159-L170) and the [Cosign draft, §6](cosign.md#6-conformance-actors-and-obligations), both give the WFM the stronger GA obligation. Independent WFM Client verification is recommended, not mandatory. This lets constrained devices rely on central verification, but that deployment model trusts the WFM. Keeping roots outside the workload channel does not protect a device from an untrusted WFM if the device never uses those roots.

Suppose the WFM verifies digest **A** and the publisher moves the tag to **B** before the device pulls. The Cosign draft explicitly requires handoff and retrieval by the evaluated digest. Even an independently valid signature on **B** does not make it the object the WFM approved. [Component digest pinning in specification PR #239](https://github.com/margo/specification/pull/239) is related, but optional pins alone do not guarantee this handoff. Neither proposal makes the WFM Client an admission controller for every runtime image pull.

**Decision:** Should Margo distinguish centrally verified deployments from independently verified devices in status reporting? In either case, a verified package, an authorized component and an image actually checked at runtime are distinct outcomes.

## 3. Operator policy and publisher onboarding

The publisher supplies candidate trust material; the operator determines who may publish to each scope. Both proposals keep that decision outside Desired State. The difference is how much of the decision procedure Margo inherits.

| Operator question | PR #100 / Notary | Cosign alternative |
|---|---|---|
| Which policy applies? | Notary specifies an exact repository match before a global fallback. Its verification procedure fails without an applicable policy. PR #100 separately allows unsigned deployments during transition. | Margo scopes modes by repository, device, device group or environment. Missing or ambiguous mode selection defaults to `enforce`; missing publisher trust does not authorize a signer. |
| Which publisher is authorized? | Named trust stores and `trustedIdentities` can constrain the signing certificate's subject distinguished name (DN). A wildcard also exists. | An approved CA path and an exact authorized URI in the subject alternative name (SAN) are required. A DN-only enterprise certificate does not automatically qualify. |
| What does a publisher deliver? | Root certificates, a Notary policy template for operator customization and installation instructions. | Signing CA material, required intermediates, intended URI SAN and suggested scope. The operator approves these and separate timestamp authority (TSA) trust. No shared policy-file syntax is proposed. |

For example, trusting a corporate CA alone might authorize several product teams. To restrict the pump repository to one team, the operator needs a DN constraint or URI SAN that the CA issues only to that team. Changing the certificate field does not establish that issuance policy. The pinned [Cosign identity path](https://github.com/sigstore/cosign/blob/v3.0.4/pkg/cosign/verify.go#L199-L227) also combines SAN and issuer criteria. Do not assume a conventional private-CA certificate carries the expected Sigstore issuer extension; the integration may need a separate identity check.

### What happens in development?

Notary defines `strict`, `permissive`, `audit` and `skip`. Margo's [three modes](cosign.md#signature-enforcement-modes) are not aliases for those levels. For example, the [original guide's summary](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature-guide.md#L132-L141) describes `audit` as logging and accepting a cryptographic failure, but [Notary v1.1.0](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md#L209-L223) still enforces signature integrity when a signature is present. Margo's `audit` reports a signature failure without blocking deployment on that failure alone. If the pump package itself fails an expected OCI digest check, all three Margo modes block deployment. `skip` omits signature checks, not content-integrity checks.

Margo could reuse [Notary's policy selection rules](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md#L302-L324) for repository matching without importing its JSON schema. It would still need to resolve overlapping device and environment scopes, authorize mirrors and define the effect of each check. This is the principal additional maintenance cost of the Cosign approach.

## 4. Enterprise PKI and disconnected plants

PR #100's [argument against Cosign](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md#L193-L196) concerns the public keyless workflow. It does not apply to every Cosign deployment. Compare both options using a private publisher CA and the same plant connectivity constraints.

- **At signing:** The Cosign draft uses a managed key and a reachable TSA, which may be internal. It does not require public Fulcio, Rekor or certificate-transparency evidence. It therefore does not provide public log inclusion evidence either. Notary can also use private PKI; its proposed timestamp requirement differs as described below.
- **At import:** Transfer the artifacts, signatures and verification evidence. Provision approved trust and policy separately. A verifier that fetches public trust configuration by default needs explicit local configuration before it can operate disconnected.
- **At verification:** Local evidence can establish what was signed and by whom. It cannot reveal a compromise discovered after the last trusted update. Notary specifies [revocation evaluation](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md#certificate-revocation-evaluation), including OCSP and CRL behavior. Those endpoints may not be reachable. The Cosign draft rejects stale required trust information in `enforce` but leaves more lifecycle decisions to Margo and the operator.

For example, if a required publisher revocation check cannot determine status, Notary's `strict` level rejects the signature while `permissive` logs the failure. That is different from a certificate that specifies no OCSP or CRL location, for which Notary performs no such lookup. The Cosign draft has no equivalent rule for every case.

**Decision:** What evidence must a disconnected verifier have for publisher and TSA revocation, how old may it be, and how should unknown status affect deployment? An offline verification demonstration with freshly provisioned roots does not answer these questions.

## 5. Certificate expiry and trusted signing time

Assume an authorized publisher, an intact package, no revocation, and otherwise valid evidence. Compare [PR #100's strict expiry rule](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md#L126-L142) with the [Cosign profile](cosign.md#3-cryptographic-profile) in `enforce`.

| Evidence when the plant installs the package | PR #100's stated expiry rule | Cosign draft |
|---|---|---|
| Current certificate, no timestamp | Certificate validity alone passes this check. | Reject: every baseline signature needs a timestamp. |
| Expired certificate, trusted timestamp within the signing chain's validity period | Accept on expiry grounds when timestamp verification succeeds. | Same outcome. |
| Expired certificate, no usable timestamp | Reject. | Reject. |

Notary's [timestamp verification conditions](https://github.com/notaryproject/specifications/blob/v1.1.0/specs/trust-store-trust-policy.md#L257-L263) matter: for `notary.x509`, configuring TSA trust with `verifyTimestamp` set to `always` or left unset can require a timestamp even for a current certificate. `afterCertExpiry` is closer to the behavior described in PR #100. Compare actual policies, not just the word `strict`.

Requiring a timestamp on every signature makes signing-time evidence available for later offline installations, at the cost of a TSA dependency for every release. It does not grant indefinite trust. Notary's separate **artifact expiry** is a signed deadline for using the artifact itself. The Cosign draft has no equivalent claim. If the operator needs a release to expire even when the publisher certificate remains valid, that is an additional requirement.

## 6. Cryptographic baseline and interoperability

[PR #100, §3](https://github.com/javatask/specification-enhancements/blob/91ed4104dd6ad3e5c15a439010986eb47befebaf/proposals/oci-signature/sup-03-oci-signature.md#L103-L126) aligns its algorithm choices with the Margo Identity and Authorization Framework (MIAF). It requires verifiers to support both P-256/SHA-256 and RSA-PSS/SHA-256 with RSA keys of at least 3072 bits, plus COSE and JWS envelopes. The Cosign draft chooses P-256/SHA-256 and a DSSE envelope. A publisher restricted to RSA-PSS cannot rely on support from every conforming Cosign-profile verifier. Fewer required combinations simplify the test matrix, but do not prove a smaller device footprint.

The **target digest** is a separate choice. The Cosign draft requires `sha256` support but permits other [OCI digest algorithms](https://github.com/opencontainers/image-spec/blob/v1.1.0/descriptor.md#digests) when authorized and supported end to end. A `sha512` target does not change the signature algorithm or strengthen weaker links in a digest chain. MIAF transport credentials also do not authorize an artifact publisher.

**Decision:** Is support for existing RSA-PSS publisher infrastructure mandatory, or is one common signature algorithm sufficient? That decision should precede any claim of equivalent coverage. A different envelope format alone is not a missing security capability.

## What would change the choice?

Notary is attractive if adopting an existing policy and verification procedure is the priority. Cosign is attractive if Margo values the Sigstore ecosystem and wants explicit control over inherited coverage, disconnected operation and deployment modes. Those policy choices could also be specified on top of another signature format. The [dated upstream activity comparison](cosign.md#upstream-project-activity) is a maintenance signal, not evidence that either profile is more secure.

Before adoption, compare the same publisher, artifacts, operator intent and disconnected registry against both designs. Record where an implementation needs additional policy code, where outcomes differ deliberately, and what each verifier costs on the same device. The [acceptance tests](cosign.md#9-acceptance-tests) describe evidence still needed for the Cosign alternative; this comparison does not claim those tests have passed.
