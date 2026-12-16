# Specification Update Proposal: Move Deployment Isolation and Namespace Control to the Workload Target Handled per Deployment Technology Specification

## Owner

[@phil-abb](https://github.com/phil-abb)

## Summary

This SUP removes namespace configuration from Margo's application-level documents and makes the workload target responsible for choosing and creating the deployment isolation boundary for each workload.

For Kubernetes workloads, the workload target creates and uses a Kubernetes namespace and supplies its name to Helm charts through a new Margo-reserved device parameter `margo.kubernetes.namespace` defined in the Kubernetes deployment technology spec. For Compose workloads, the workload target uses a Compose project as the deployment isolation boundary and chooses the project name. All components in one Margo deployment profile are deployed into the same Kubernetes namespace or the same Compose project.

## Reason for proposal

[Margo specification issue 142](https://github.com/margo/specification/issues/142) identifies the need to define namespace behavior clearly. The current Margo specification mixes namespace concepts across application metadata and deployment documents:

- The top-level Application Description `id` is described as usable for namespacing.
- The Application Deployment metadata indicates that the WFM sets the namespace.
- The WFM does not know which namespaces or namespace-like boundaries already exist on a workload target.

The proposed behavior addresses this ambiguity by assigning namespace ownership to the workload target, which has authoritative knowledge of the runtime and its available resources. This improves interoperability because application developers no longer need to predict or hard-code a namespace selected by a WFM or an operator.

This proposal does not define a global namespace naming policy. It defines ownership and isolation boundaries. The workload target remains responsible for collision avoidance, instance separation, and namespace or project lifecycle management.

## Requirements alignment acknowledgement

This SUP addresses [feature/issue 142](https://github.com/margo/specification/issues/142), which requires Margo to define namespace configuration, namespace conflicts, namespace instance separation, and deployment-specification behavior.

The proposal is within the Margo vision of interoperable application packaging and workload deployment. It applies to:

- [Application Description](https://docs.margo.org/specification/applications/application-description)
- [Application Deployment / Desired State](https://docs.margo.org/specification/margo-management-interface/desired-state)
- [the Helm deployment technology specification](https://github.com/margo/deployment-specification-helm)
- [the Compose deployment technology specification](https://github.com/margo/deployment-specification-compose)

The following items are out of scope:

- A standardized namespace or Compose project naming format
- A Margo policy for resolving names that already exist
- A Margo security claim that namespaces or Compose projects constitute security boundaries
- Selecting a namespace or project for workloads that span different workload targets
- Standardizing scheduling or placement behavior outside the existing Margo deployment model

This SUP depends on the approved [Device-Specific Parameter Values SUP](https://github.com/margo/specification-enhancements/blob/main/proposals/device-specific-parameter-values.md) content being added to the specification to support adding the `margo.kubernetes.namespace` to kubernetes deployment technology specification so the selected namespace can be injected into the helm charts. It also depends on the [Compose Deployment Profile as a Single Compose Project SUP](https://github.com/MayTakeUpTo8Hours/specification-enhancements/blob/sup/compose-single-project/proposals/single-compose-project/sup-single-compose-project.md) for the requirement that all components in a Compose deployment profile be deployed together.

## Technical proposal

### 1. Remove application-level namespace configuration

The Margo core specification MUST remove the `namespace` property from the Application Deployment / Desired State metadata.

The Margo core specification MUST also remove every namespace-related reference from the Application Description, including any statement that the top-level `metadata.id` is usable for namespacing.

The Application Description or Application Deployment fields are not used to provide information about Kubernetes namespace or Compose project name.

The WFM MUST NOT set or require a namespace or Compose project name through an application-level Margo field. A WFM MAY include deployment-provider parameters, but namespace and project selection remain workload-target responsibilities.

The removal of these fields does not remove the need for deployment isolation. Isolation is handled by the applicable deployment technology specification.

### 2. Define deployment isolation ownership

For each deployment profile, the workload target is the authority for the isolation boundary used to deploy that profile.

- All components in an Application Deployment Profile MUST be deployed to the same Kubernetes namespace when the deployment profile uses Helm.
- All components in an Application Deployment Profile MUST be deployed to the same Compose project when the deployment profile uses Compose (as defined in [this SUP](https://github.com/MayTakeUpTo8Hours/specification-enhancements/blob/sup/compose-single-project/proposals/single-compose-project/sup-single-compose-project.md).
- Each Application Definition is isolated by it's own kubernetes namespace or compose project.
- The workload target MUST avoid collisions when an application is deployed more than once on the same workload target.

The workload target determines the lifecycle behavior for the isolation boundary. Margo does not mandate a naming format or lifecycle policy.

### 3. Kubernetes / Helm requirements

The Kubernetes deployment technology specification MUST state that a workload target supporting Helm deployment is responsible for:

1. Selecting or creating the Kubernetes namespace for the deployment.
2. Deploying all components in the deployment profile into that namespace.
3. Supplying the selected namespace name to the Helm chart via the device-specific parameter so that it is available to chart templates.
4. Handling namespace collision and reuse according to the workload target's documented behavior.
5. Reapplying the namespace consistently to an update or re-installation for the deployment instance.

A workload target MUST use whatever Kubernetes deployment approach is appropriate for the target, including one or more of:

- creating the namespace before Helm installation;
- using Helm's namespace selection mechanism;
- applying a namespace manifest;
- configuring a chart-specific namespace value;
- managing namespace lifecycle through an underlying Kubernetes operator, admission controller or other platform mechanism.

#### Helm namespace device parameter

The Kubernetes deployment technology specification MUST define the reserved device-supplied parameter:

```yaml
margo.kubernetes.namespace
```

The parameter represents the namespace selected and created or managed by the workload target for the Helm deployment.

The parameter:

- MUST use the device `valueFrom` mechanism defined in the Device-Specific Parameter Values SUP.
- MUST be resolved before the workload target invokes the Helm deployment operation.
- MUST contain the exact Kubernetes namespace name selected for that deployment instance.
- MUST be available to every Helm component in the deployment profile.

An example Application Description parameter definition is:

```yaml
parameters:
  kubernetesNamespace:
    name: kubernetesNamespace
    valueFrom:
      device:
        key: margo.kubernetes.namespace
        required: true
    targets:
      - pointer: namespace
        components:
          - application-backend
          - application-web
```

The exact Helm values key or target used for a chart is chart-specific and is expressed by the application author's parameter targets.

Helm charts SHOULD use `margo.kubernetes.namespace` when it is supplied through the chart's parameter mechanism, rather than hard-coding a namespace.

Helm charts SHOULD NOT assume that a namespace is hard-coded or universally available. A workload target MAY create a namespace before deployment or create it as part of deployment. A chart that creates and also uses its own namespace can fail on a target that owns and preselects the namespace, so chart authors SHOULD avoid namespace creation and namespace selection that conflicts with the workload target.

This recommendation is normative guidance for application interoperability, while Margo cannot enforce chart implementation. A workload target MUST NOT reject a conforming application solely because an application chart fails due to application-specific namespace behavior when the workload target reports a supported Helm deployment.

### 4. Compose requirements

The Compose deployment technology specification MUST state that a workload target supporting Compose is responsible for selecting the Compose project name for each deployed Margo workload.

The workload target MUST deploy all components in the Compose deployment profile as one Compose project, consistent with the Compose Deployment Profile as a Single Compose Project SUP.

The workload target:

- MUST control the Compose project name.
- MUST isolate separate Margo applications or deployments through separate Compose projects or equivalent workload-target-defined isolation.
- SHOULD distinguish repeated instances of the same application to prevent project-name collisions.
- MUST NOT require the application manifest to declare or calculate the selected Compose project name.

A Compose deployment does not need a device-supplied parameter for the project name because Compose manifests do not need to know the selected project name. Margo or an application author MUST NOT introduce `margo.compose.projectName` or a similar parameter as part of this SUP.

The Compose project name is selected and may be transformed by Compose tooling from the project directory or `-p`/equivalent mechanism. The workload target is responsible for providing a stable, collision-resistant result for the lifetime of the deployment.

### 5. Deployment behavior

The workload target MUST record or otherwise retain the namespace or Compose project selected for a deployed workload instance so that updates, reads, scaling, and deletion continue to address the same isolation boundary.

If the target cannot obtain or create the required isolation boundary, deployment MUST fail with an error that identifies the isolation failure.

### 6. Conformance example

For a Helm deployment profile with components `backend` and `web`:

1. The WFM sends the Application Deployment without a Margo `namespace` field.
2. The workload target selects `factory-a-backend-01`.
3. The workload target creates or verifies the `factory-a-backend-01` Kubernetes namespace.
4. The device resolves `margo.kubernetes.namespace` to `factory-a-backend-01`.
5. The workload target deploys both Helm components into `factory-a-backend-01`.
6. Helm chart manifests use the supplied namespace value or are configured to deploy into the same namespace according to the target's Helm invocation.

For a Compose deployment profile with components `backend` and `web`:

1. The WFM sends the Application Deployment without a Margo `namespace` field.
2. The workload target selects a Compose project name.
3. The workload target merges the components into that single Compose project.
4. The workload target starts, updates, and removes all components using the same project identity.

## Breaking Changes

This proposal is breaking for application deployment that use the existing Margo `namespace` property or rely on the WFM to populate it.

## Alternatives considered

### WFM-selected namespace

Rejected because the WFM does not have authoritative visibility into namespaces, namespace policies, or naming conflicts on workload targets. It would also make the WFM responsible for runtime-specific state that is outside the core Margo deployment model.

### Namespace selected in Application Description

Rejected because application metadata is not runtime state and may be reused across many workload targets. A value supplied at authoring time can conflict with target conventions and can also prevent multiple instances of the same application from being isolated.

### Application-supplied namespace with WFM uniqueness suffixing

Rejected as the primary model because it would still expose namespace naming in Margo application documents and would require core Margo logic for runtime-specific collision, reuse, and lifecycle behavior.

### Separate Kubernetes namespace per component

Rejected because this adds complexity. For example, where a kubernetes service in component A needs to interact with a kubernetes service in component B. This would require each component to know the namespace of all the other components.

### Add a Compose project parameter

Rejected because Compose manifests do not need to know the selected project name.

## Rejection reason


