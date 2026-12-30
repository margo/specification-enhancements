# Specification Update Proposal: Exposing application endpoints without conflicts

## Owner

@vireshnavalli

## Summary

Application vendors packaging workloads for Margo have no advance knowledge of the host ports, hostnames, routes, or ingress/gateway controllers present on a Workload Target, nor what other applications are already deployed there. Hardcoding ports, domains, or cluster-scoped networking resources inside application artifacts causes collisions, security risks, and deployment failures at scale.

Consistent with Margo's PR4 modular architecture—where the core specification remains agnostic to deployment technologies and Workload Fleet Managers (WFMs) simply match `placementConstraints` and pass operator-configured `parameters`—this proposal resolves [Issue #75 - margo/specification](https://github.com/margo/specification/issues/75) **with zero changes to the Core Specification or Management Interface APIs**:

1. **Minimal Deployment-Technology Profile Properties:** Workload Targets advertise available ingress/gateway controllers or host reverse-proxy support inside their existing deployment technology characteristic (`margo.org/deployment/helm`, `margo.org/deployment/compose`, etc.) via `PUT /api/v1/profile/{workloadTargetId}`.
2. **Standard Parameterization (`ApplicationDescription`):** Application vendors expose host ports, hostnames, URL paths, and ingress/gateway class names as standard configurable `parameters` rather than hardcoding them, using `placementConstraints` to match compatible targets.
3. **Normative Packaging Rules per Deployment Technology:** Clear rules in the Compose and Helm deployment technology specifications prohibit bundling conflicting infrastructure (such as standalone reverse proxies, global Docker network names, or cluster-scoped `IngressClass`/`GatewayClass` objects).

## Reason for proposal

In PR4, Margo decoupled the core specification from individual deployment technology specifications so new deployment technologies can evolve without modifying the WFM or core schemas. Introducing a complex endpoint-orchestration engine into the WFM would violate this decoupling.

Instead, the endpoint exposure problems identified in Issue #75 stem from unparameterized artifacts and missing capability hints:
- Vendors hardcode host ports (`80`, `8080`), `NodePort` numbers, hostnames (`app.<hostname>`), or routes (`/portal`) that collide with other workloads or host services.
- Vendors have no standard way to check via `placementConstraints` whether a Kubernetes target has an Ingress controller or Gateway API support, or whether a Compose device provides a reverse proxy.
- Vendors inadvertently bundle cluster-wide or host-wide networking resources (e.g., an NGINX container on port `80` or a cluster-scoped `GatewayClass`) that break co-located workloads.

## Requirements alignment acknowledgement

**Related Feature(s):** [Issue #75 - margo/specification](https://github.com/margo/specification/issues/75)

- **Port & protocol conflicts (Compose):** Resolved by requiring host ports to be configurable `parameters` (or omitted for reverse-proxy routing) and prohibiting hardcoded host port bindings (sections 4 and 5.1).
- **Unknown Ingress/Gateway controllers (Kubernetes):** Resolved by advertising controller classes inside `margo.org/deployment/helm` profile properties and matching via `placementConstraints` (sections 3.1 and 4).
- **Hostname & route collisions (`/portal`, `app.<hostname>`):** Resolved by exposing hostnames and route paths as operator-configurable `parameters` with validation rules in `configuration.schema` (section 4).
- **Vendors bundling conflicting reverse proxies or `GatewayClass` resources:** Resolved by normative packaging prohibitions in the Compose and Helm deployment technology specifications (sections 5.1 and 5.2).
- **`NodePort` / `LoadBalancer` port collisions:** Resolved by omitting static `nodePort` assignments in Helm charts unless parameterized (section 5.2).

**Limit of coverage:** This proposal relies on operators (or WFM automation built atop standard `parameters`) to assign non-conflicting values at deployment time. It does not introduce runtime endpoint discovery APIs, automated DNS provisioning, or mandatory reverse-proxy software on Workload Targets.

Proposed to be out of scope:
- Changes to the Core `ApplicationDescription`, `ApplicationDeployment`, or `DeploymentStatus` schemas.
- Mandating a specific reverse proxy or ingress controller implementation (e.g., Traefik, NGINX, Envoy) on Workload Targets.
- Automated TLS certificate issuance or external DNS registration.

## Technical proposal

### 1. Scope

This proposal defines conventions and normative rules within the **Deployment Technology Specifications** (Helm, Compose, and WASM):
- Optional endpoint-capability properties inside existing `margo.org/deployment/<tech>` Workload Target profile characteristics.
- Packaging and parameterization requirements for `ApplicationDescription` packages.

It introduces **no changes** to the Margo Core Specification or Management Interface endpoints.

### 2. Terms

- **Application Endpoint:** A network interface (HTTP/HTTPS UI, API, or TCP/UDP socket) exposed by a workload component to external or site-local consumers.
- **Endpoint Parameter:** A standard entry in `ApplicationDescription.parameters` that allows an operator to configure how an application endpoint is exposed (e.g., port, hostname, path prefix, or ingress class) at deployment time.

### 3. Deployment-Technology Profile Properties

Workload Targets **MAY** advertise their ingress, gateway, or reverse-proxy capabilities inside their existing deployment technology characteristic (`PUT /api/v1/profile/{workloadTargetId}`). Because WFMs evaluate `placementConstraints` using RFC 6901 JSON Pointers without needing to understand characteristic schemas, the WFM remains completely agnostic.

#### 3.1 Kubernetes / Helm (`margo.org/deployment/helm`)

```json
{
  "key": "margo.org/deployment/helm",
  "properties": {
    "ingressControllers": ["nginx"],
    "gatewayClasses": ["cilium"],
    "serviceTypes": ["ClusterIP", "NodePort", "LoadBalancer"]
  }
}
```

#### 3.2 Docker Compose (`margo.org/deployment/compose`)

```json
{
  "key": "margo.org/deployment/compose",
  "properties": {
    "reverseProxy": {
      "available": true,
      "baseDomain": "site1.local"
    }
  }
}
```

Rules:
- All endpoint properties in profile characteristics are **optional**.
- For **See-thru Gateways**, each child Workload Target reports its own deployment technology profile independently. For **Opaque Gateways**, the gateway reports only capabilities available across its aggregated target scope.

### 4. Application Description: Parameterization and Placement Matching

Application vendors **MUST** use existing `ApplicationDescription` primitives—`parameters`, `configuration`, and `placementConstraints`—to avoid endpoint collisions:

1. **Parameterize all external endpoint bindings:** Any host port, `NodePort`, external hostname, URL path prefix, `ingressClassName`, or Gateway `parentRef` **MUST** be defined in `parameters` (with sensible defaults or `allowEmpty: true` in `configuration.schema`) rather than hardcoded in manifests or Compose files.
2. **Match target capabilities via `placementConstraints`:** If an application requires an Ingress controller, Gateway API class, or host reverse proxy, the vendor **MUST** express that requirement in `deploymentProfiles[].placementConstraints`.

#### Example (`ApplicationDescription` snippet)

```yaml
deploymentProfiles:
  - key: margo.org/deployment/helm
    id: web-portal-helm
    components:
      - name: portal
        properties:
          repository: oci://registry.example.com/charts/web-portal
          revision: 1.0.0
    placementConstraints:
      - matchExpressions:
          - key: margo.org/deployment/helm
            property: /ingressControllers
            operator: In
            values: ["nginx"]

parameters:
  ingressHost:
    targets:
      - pointer: ingress.hosts[0].host
        components: ["portal"]
  ingressPath:
    value: /portal
    targets:
      - pointer: ingress.hosts[0].paths[0].path
        components: ["portal"]
```

### 5. Normative Packaging Guidelines per Deployment Technology

#### 5.1 Docker Compose & Native WASM
- **No hardcoded host ports:** Packages **MUST NOT** hardcode host-side port mappings (e.g., `"8080:8080"`). Host ports **MUST** be bound via a configurable parameter (or omitted when routing through a host reverse proxy).
- **No bundled host reverse proxies:** Packages **MUST NOT** deploy a general-purpose reverse proxy listening on privileged host ports (`80`/`443`) that intercepts traffic intended for other workloads.
- **No static global network names:** Compose files **MUST NOT** declare hardcoded top-level network names that can collide across deployments; networks should rely on project-scoped naming.
- **Relative paths / base-path support:** Web applications intended to share a host behind a reverse proxy **SHOULD** support configurable base paths or relative asset URLs.

#### 5.2 Kubernetes / Helm
- **No cluster-scoped networking resources:** Helm charts **MUST NOT** create cluster-scoped `IngressClass` or `GatewayClass` objects.
- **No catch-all or wildcard Ingress rules by default:** Charts **MUST NOT** define hostless `Ingress` rules or wildcard hosts (`*.example.com`) unless explicitly configured via operator parameters.
- **No hardcoded `nodePort` values:** Services of type `NodePort` or `LoadBalancer` **MUST** leave `nodePort` unset (allowing Kubernetes dynamic allocation) unless overridden by an operator parameter.
- **Parameterize controller & Gateway references:** Charts using `Ingress` or Gateway API `HTTPRoute` **MUST** expose `ingress.className` or `gateway.parentRefs` as configurable `parameters`.
- **Namespace isolation:** Deployments should be scoped to dedicated namespaces (e.g., derived from `ApplicationDescription.id`) to prevent `Service` name collisions.

### 6. Security

- **Minimizing host surface:** Parameterizing ports and using shared Ingress, Gateway API, or host reverse proxies avoids exposing unnecessary raw host ports.
- **Sensitive TLS credentials:** If an application exposes TLS-related parameters (such as custom certificates or private keys), those parameters **MUST** be marked `sensitive: true` in accordance with the sensitive parameters specification.
- **Transport security:** Profile updates (`PUT /api/v1/profile/{workloadTargetId}`) and desired-state delivery remain protected by MIAF mutual TLS using X.509-SVIDs.

## Breaking Changes

None. This proposal introduces no changes to the Margo Core Specification, `ApplicationDescription` schema, or Workload Management API endpoints. All profile properties are optional and additive within individual deployment technology specifications.

## Alternatives considered (optional)

| Alternative | Reason not selected |
| --- | --- |
| Add a new `endpoints` schema block and `parameterBindings` layer to `ApplicationDescription` | Duplicates existing `parameters` + `targets` functionality and couples the WFM to deployment-specific networking semantics |
| Build a centralized port/route conflict resolver into the WFM | Violates PR4 architectural decoupling, where the WFM remains agnostic to deployment technology schemas |
| Report endpoint URLs in `POST /api/v1/deployments/{deploymentId}/status` | The deployment status endpoint is strictly scoped to reporting component installation/reconciliation status |
| Mandate a single reverse proxy implementation on all Workload Targets | Dictates vendor runtime implementations across heterogeneous edge devices |

## Rejection reason

Not applicable.
