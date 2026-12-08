# Specification Update Proposal: Removed Duplicated Application Description content from the Application Deployment Manifest

## Owner

@phil-abb

## Summary

This SUP changes an `ApplicationDeployment` to list the complete desired set of application instances for a workload target. It also updates the State Manifest so a client can retrieve one such deployment for each target it manages, and updates Deployment Status to identify individual instances. Each instance identifies an Application Description, version, and deployment profile and supplies its own configured values. The Application Description remains the source of application metadata, deployment profiles, components, matching requirements, and parameter definitions.

## Reason for proposal

The [Application Description](https://docs.margo.org/specification/applications/application-description) describes an application’s metadata, deployment profiles, components, resource and device requirements, and configurable parameters. The [ApplicationDeployment YAML definition](https://docs.margo.org/specification/margo-management-interface/desired-state#applicationdeployment-yaml-definition) also carries deployment information, including profile and component details. This repeats information already described by the application supplier.

Duplicating that information creates two representations that must stay synchronized. When an Application Description changes, each corresponding deployment document must be updated as well. The duplication also expands the amount of supplier-authored application information that can be changed (either intentionally or maliciously) in the application deployment manifest that can diverge from what the application supplier intended. For example, if matching criteria or parameter definitions are copied there, an application deployment manifest can diverge from the criteria and validation rules published by the application supplier.

The duplication will grow as new functionality is added to the Application Description, such as the [device-specific parameter values proposal](https://github.com/margo/specification-enhancements/blob/main/proposals/device-specific-parameter-values.md) which adds device-sourced parameter definitions to the Application Description. Keeping the description in one artifact lets a deployment identify the version it uses and provide only instance-specific values.

Referencing a signed Application Description can also allow consumers to verify that its contents have not changed, once Margo identifies an approach for signing and verification.

## Requirements alignment acknowledgement

This proposal relates to [Margo specification feature #100](https://github.com/margo/specification/issues/100), which defines the desired-state artifact for communicating workload deployments. That feature is recorded as completed and its requirements as approved. This SUP changes the contents of `ApplicationDeployment`, the State Manifest, and Deployment Status while retaining the existing retrieval endpoints.

This proposal covers the `ApplicationDeployment` envelope, its target metadata, the relationship and data contract between Application Descriptions and application instances, the State Manifest and reconciliation rules for per-target deployments, and per-instance deployment status.

Out of scope:

- Changing desired-state endpoint routes, content digest rules, or deployment identifier format.
- Defining how an Application Description is signed, how signer trust is established, or how registry credentials are provisioned.
- Changing the Application Description schema.
- Changing component artifact formats or deployment technology behavior.

## Technical proposal

### ApplicationDeployment contents

In the existing [ApplicationDeployment YAML definition](https://docs.margo.org/specification/margo-management-interface/desired-state#applicationdeployment-yaml-definition):

- Replace `metadata.deviceId` with required `metadata.workloadTargetId`, retaining the existing identifier format and routing for explicitly identified targets. An existing [PR](https://github.com/margo/specification/pull/242) addresses the rename;
- Remove `metadata.namespace`. The way the specification handles namespaces needs to be updated in general. There is an [existing issue](https://github.com/margo/specification/issues/142) for addressing this gap.

Replace the duplicated deployment-profile, component, matching, and parameter-definition content with the required `spec.applications` map. The map contains the complete desired set of applications to be installed on the workload target identified by `metadata.workloadTargetId`, not a partial update. It MAY be empty when no applications are desired on a managed target. The map key is a non-empty, case-sensitive string identifying an application instance within that `ApplicationDeployment`. Each object has these fields:

| Field | Required | Proposed semantics |
|---|---:|---|
| `package` | Yes | OCI registry and repository containing the application package with the Application Description. It does not include a tag or digest; `version` selects the package version. |
| `version` | Yes | Application version requested for this instance. It MUST equal the application package's tag. |
| `digest` | No | Digest of the root OCI manifest resolved from `package` and `version`. There is an existing [PR](https://github.com/margo/specification/pull/239) adding this to the Application Description. The same principle would apply to the application package. |
| `deploymentProfileId` | Yes | Non-empty string identifying the selected `deploymentProfiles[].id` in the referenced Application Description. |
| `name` | No | Human-readable name for this application instance. |
| `description` | No | Human readable description of the application instance. E.g. the role of the application instance. |
| `arguments` | No | Map of instance-specific values keyed by parameter name defined in the referenced Application Description. It MUST NOT contain parameter definitions, targets, schemas, components, profiles, or matching criteria. |

Each instance's `package` and `version` MUST resolve to an application package OCI artifact containing the matching Application Description. The Application Description supplies the deployment profiles, component references and revisions, matching criteria, parameter definitions, and parameter validation rules used to reconcile the instance. Multiple entries MAY reference the same package and version, with different instance keys and arguments.

The following illustrative document deploys two instances of the Hello World application from [Example 1: Simple Application Description](https://docs.margo.org/specification/applications/application-description#example-1-simple-application-description). It uses the example's application version, deployment profile ID, and parameter names:

```yaml
id: 38ea2934-539f-e271-3872-263883be7270
metadata:
  name: hello-world-deployment
  workloadTargetId: edge-01
spec:
  applications:
    hello-world-instance-a:
      package: registry.example.com/apps/hello-world
      version: "1.0.0"
      digest: sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
      deploymentProfileId: com-northstartida-hello-world-helm-a
      name: Hello World Instance A
      description: Greeting for Plant A
      arguments:
        greeting: Hello
        greetingAddressee: Plant A
    hello-world-instance-b:
      package: registry.example.com/apps/hello-world
      version: "1.0.0"
      deploymentProfileId: com-northstartida-hello-world-helm-a
      name: Hello World Instance B
      description: Greeting for Plant B
      arguments:
        greeting: Hello
        greetingAddressee: Plant B
    digitron-orchestrator:
      package: northstarida.azurecr.io/apps/digitron-orchestrator
      version: "1.2.1"
      deploymentProfileId: com-northstartida-digitron-orchestrator-compose-a
      name: Digitron Orchestrator
      description: Instance of the Digitron Orchestrator
      argument:
        idpName: active directory
        idpProvider: adfs
        idpClientId: example-123-abc
        ipdUrl: https://example.com/
        adminName: Bob Wallace
        adminPrincipalName: digitron-orchastrator
        pollFrequency: 30
        siteId: 12-7382-12248-283

```

 The first two entries represent separate instances of the same application and select the same profile. The deployment does not copy the profile or component data from that artifact.

### Instance identity and lifecycle

- The pair of the `ApplicationDeployment` identifier and the `applications` map key identifies an instance. Keys MUST be unique within the map across all deployments for a single workload target.
- A producer MUST retain an instance's key when updating its `package`, `version`, `deploymentProfileId`, `digest`, `name`, `description`, or `arguments`.
  - Adding a new instance key indicates a new instance of the application must be deployed.
  - Modifying the properties under an existing instance keys indicates the application's existing instance must be updated based on what has changed, either just the parameter values or a new version of the application description to apply.
  - Removing an instance key indicates the application's existing instance must be removed. For example, removing `hello-world-instance-b` from the example requests removal of B while A remains installed.
  - Changing a key represents removal of the old instance and creation of a new instance, not a rename.
  - Making no changes to the instance properties indicate no change to the application's instance.
- `spec.applications` is the complete desired state instance set for the workload target, not a subset to combine with other `ApplicationDeployment` documents for that workload target. The State Manifest may reference deployments for other workload targets managed by the WFM client for cases where an WFM client is managing multiple workload targets.
- The WFM MUST publish exactly one `ApplicationDeployment` for each workload target assigned to a client, including targets with an empty desired application set. State Manifest validation and conflict handling are defined below.
- Reconciliation of this application set applies to instances managed by the workload fleet manger; it MUST NOT delete unrelated software merely because that software is absent from the map.
- To remove the final instance while continuing to manage the target, the producer publishes a valid revision with `spec.applications: {}`. The deployment remains in the State Manifest.
- A failed fetch, digest check, parsing, or validation of a new revision MUST NOT be interpreted as removal of any previously adopted instance. The consumer MUST report the failure and retain the prior adopted instance set until it can adopt a valid revision.

### Argument validation and reconciliation

1. A consumer MUST resolve each instance's `package` reference to the Application Description before adopting a revision of the `ApplicationDeployment`.
2. The WFM selects the `deploymentProfileId` for each instance, applying the existing matching requirements to the selected profile and target. Before adopting a revision, the consumer MUST match each `deploymentProfileId` exactly and case-sensitively against `deploymentProfiles[].id` in that instance's referenced Application Description. The ID MUST match exactly one profile. A missing, empty, unknown, or ambiguous ID MUST cause the revision to be rejected and reported as a validation error; the consumer MUST NOT choose another profile as a fallback.
3. Each instance's `arguments` is a map whose keys MUST name parameters defined by that instance's Application Description and whose values MUST satisfy the corresponding parameter schemas and constraints. Unknown keys MUST cause the revision to be rejected with a clear validation error; consumers MUST NOT silently accept them. A validation failure MUST prevent adoption of the invalid revision and MUST be reported. The status contract for a rejected revision is an open decision below.
4. Parameter definitions, defaults, device-sourced values, and targets are taken from each referenced Application Description, not from `ApplicationDeployment`. Existing parameter resolution and deployment-provider behavior continue to apply.
5. Consumers MUST use the selected profile's components and matching criteria from the referenced Application Description when applying that instance. Those values MUST NOT be overridden by fields embedded in `ApplicationDeployment`; the profile ID does not bypass applicable matching requirements.
6. If any requested Application Description cannot be retrieved or validated, the consumer MUST NOT fall back to duplicated or cached fields in the `ApplicationDeployment`. It MUST report the resolution or validation failure and MUST NOT adopt that revision.

### State Manifest changes

The [current State Manifest](https://docs.margo.org/specification/margo-management-interface/desired-state#endpoints-state-manifest) is scoped to a WFM client and lists `ApplicationDeployment` documents individually. Replace its per-workload interpretation with a per-target interpretation: the WFM publishes one entry and one `ApplicationDeployment` for each workload target assigned to that client. A client managing several targets receives all their entries in the same State Manifest; a target with no desired applications still has an entry referencing an `ApplicationDeployment` with `spec.applications: {}`.

Keep the existing `deployments` array, endpoint routes, `manifestVersion`, bundle, per-deployment digest, URL, and optional `sizeBytes` fields. Add the required field below:

| Field | Type | Required | Semantics |
|---|---|---:|---|
| `deployments[].workloadTargetId` | string | Yes | Target addressed by this entry. It MUST equal `metadata.workloadTargetId` in the referenced `ApplicationDeployment`. |

The WFM MUST include exactly one entry for each target assigned to the client. `workloadTargetId` values MUST be unique in the array, and `deploymentId` values MUST be unique and equal the root-level `id` of their referenced documents. The WFM MUST retain a target's `deploymentId` while that target remains assigned, including when its application set becomes empty. Each content change produces a new deployment digest; `manifestVersion` continues to order State Manifests for the entire client, not separately for each target.

The following example shows two targets managed by one client:

```json
{
  "manifestVersion": 102,
  "bundle": {
    "mediaType": "application/vnd.margo.bundle.v1+tar+gzip",
    "digest": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "url": "/api/v1/bundles/sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "deployments": [
    {
      "workloadTargetId": "edge-01",
      "deploymentId": "38ea2934-539f-e271-3872-263883be7270",
      "digest": "sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
      "url": "/api/v1/deployments/38ea2934-539f-e271-3872-263883be7270/sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
    },
    {
      "workloadTargetId": "gateway-01/edge-02",
      "deploymentId": "a3e2f5dc-912e-494f-8395-52cf3769bc06",
      "digest": "sha256:cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
      "url": "/api/v1/deployments/a3e2f5dc-912e-494f-8395-52cf3769bc06/sha256:cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"
    }
  ]
}
```

The bundle contains exactly the two referenced deployment YAMLs. When no targets are assigned to a client, `deployments` is empty and `bundle` is `null`, as in the existing State Manifest contract.

#### Validation and reconciliation

- Before reconciling any changes, the client MUST validate the State Manifest's unique target and deployment IDs, verify each referenced deployment's digest, `id`, and `metadata.workloadTargetId` against its entry, and perform the Application Description and argument validation above for new or changed deployments. Cached unchanged documents MAY be reused if they match the referenced digest.
- An updated deploymentId indicates the workload target's desired state has changed from the previous instance.
- For a retained target whose deployment digest changes, the client reconciles the complete `spec.applications` map as described above. An empty map removes the previously managed instances for that target but retains the target's deployment entry.
- A target entry absent from a valid newly adopted State Manifest indicates its deployment is no longer assigned to the client. In accordance with the existing State Manifest deletion rule, the client MUST remove that deployment's managed application instances; it MUST NOT remove unrelated software.
- A failed or `404` deployment fetch is not a deletion signal. Existing State Manifest version, ETag, digest, bundle, and authorization rules continue to apply.

### Deployment Status changes

The [Deployment Status API](https://docs.margo.org/specification/margo-management-interface/deployment-status) currently identifies a deployment by `deploymentId` and reports its status and components. Because a deployment now contains multiple application instances, update the Deployment Status manifest to report one instance per request. Retain the existing `POST /api/v1/deployments/{deploymentId}/status` route.

| Field | Type | Required | Semantics |
|---|---|---:|---|
| `applicationInstanceId` | string | Yes | The non-empty, case-sensitive `spec.applications` map key for the reported instance, not its optional human-readable `name`. Together with `deploymentId`, it identifies the instance. |

For an instance-specific report, the `status` and `components` fields describe that instance only. Component names are resolved within its selected deployment profile in the Application Description, so instances can report components with the same name without ambiguity. The client MUST include the instance ID when reporting its progress, completion, failure, or removal. The WFM MUST associate the report with the pair of deployment ID and instance ID; a report for one instance MUST NOT replace the status of another instance.

An instance being removed retains its previous `applicationInstanceId` in `removing` and `removed` reports even though its key is absent from the new desired state. The existing `adoptedManifestVersion` continues to identify the State Manifest revision adopted for the deployment; it does not by itself establish the ordering of multiple reports for that revision.

For example, the following report refers to the first instance in the `ApplicationDeployment` example:

```json
{
  "deploymentId": "38ea2934-539f-e271-3872-263883be7270",
  "applicationInstanceId": "hello-world-instance-a",
  "adoptedManifestVersion": 102,
  "status": { "state": "installed" },
  "components": [
    { "name": "hello-world", "state": "installed" }
  ]
}
```

### Required specification and schema updates

The specification update should:

- Revise the ApplicationDeployment definition in the [Desired State specification](https://docs.margo.org/specification/margo-management-interface/desired-state) so `spec.applications` contains the instance objects above instead of duplicated deployment profiles, components, matching rules, and parameter definitions.
- Replace `metadata.deviceId` with `metadata.workloadTargetId` This is already being addressed in an existing [PR](https://github.com/margo/specification/pull/242).
- Remove `metadata.namespace`. The way namespaces are handled in the specification needs to be improved in general.
- Update the State Manifest and ApplicationDeployment schemas, OpenAPI contract, examples, validation rules, and conformance tests for the required per-entry `workloadTargetId` and one deployment per target.
- Update the Deployment Status contract, schema, examples, and conformance tests to include `applicationInstanceId` in instance-specific reports. Test independent reports for instances sharing a component name, and removal reports for an instance no longer in the desired map.
- Cover a direct target, a child target, a gateway wildcard, and rejection of malformed target identifiers, including the existing error for unsupported autonomous placement. **Note:** the use of wildcards for the workload target will probably be removed based on ongoing discussions for changes to the supported gateway modes.
- Cover an omitted digest, a matching digest, a mismatch, an unsupported algorithm, and a description layer that does not match its descriptor. An invalid digest or layer MUST prevent adoption without removing previously adopted instances.
- Cover valid profile selection per instance and missing, empty, unknown, and ambiguous profile IDs. Invalid selections MUST prevent adoption without removing previously adopted instances.
- Define the complete per-target application set, instance identity, add/update/removal behavior, and failure handling alongside State Manifest reconciliation. Test multiple targets, an empty application set, a removed target, duplicate targets or deployment IDs, changed deployment IDs, ID or target mismatches, and invalid or unavailable revisions.
- Clarify how the `package` OCI reference resolves to an Application Description through the [Application Registry](https://docs.margo.org/specification/applications/application-registry), including digest handling and retrieval errors.
- Document that instance arguments are validated against the referenced Application Description, that invalid or unknown arguments are rejected, and that a supplied package digest is verified before use.
- Retain the existing endpoint routes, per-deployment identity, and content addressing. Resolve the remaining status reporting decisions below before finalizing the specification update.

## Breaking Changes

- This proposal is breaking for producers and consumers of the current State Manifest, `ApplicationDeployment`, and Deployment Status contracts.
- Consumers must process a complete per-target map of instances and retrieve and use each referenced Application Description instead.
- Producers must consolidate deployments for the same target into one document and permit an empty application set.

## Alternatives considered (optional)

- **Keep the current duplicated deployment data:** This avoids changing existing producers and consumers and reduces the number of API calls since the desired state contains all the required information to deploy and application, but retains drift, maintenance, and override risks and increases duplication and rework as the Application Description evolves.

## Rejection reason
