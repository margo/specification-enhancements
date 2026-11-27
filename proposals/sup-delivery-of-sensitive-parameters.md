# Specification Update Proposal: Delivery of sensitive application parameters through the WFM

## Owner

@vireshnavalli

## Summary

An application vendor marks a parameter in the application description as sensitive, for example a
password, a connection string or a key. The vendor ships no value for it.

The deployment the WFM assigns to a device names the sensitive parameter but carries no value. When
the WFM Client installs or updates the deployment, it requests the values from its own WFM, over
the Management Interface connection it already has. The WFM authenticates the caller with MIAF as
on every call, and answers only for deployments assigned to the caller.

The WFM obtains the values from wherever the operator keeps them, typically a secrets vault, by
that system's own means. The WFM Client passes the values to the container runtime's secret
mechanism. Values never appear in the desired state, in the deployment status or in the WFM's user
interface.

The pattern follows the proposal *Registry access through MIAF*, which delivers registry
credentials the same way and leaves workload secrets to #145.[^ra]

MIAF and the WFM Identity Profile are not changed. The application description and the
desired-state documents receive additive changes only.

## Reason for proposal

The specification lets a vendor declare parameters and lets an operator set their values. It
defines no way to declare a parameter as sensitive, nor how such a value is protected between
configuration and use.

- **Plaintext in the desired state.** A sensitive value set today travels in the desired state as
  plaintext. Desired state is persisted and passed on, which is why *Registry access through MIAF*
  rejected placing credentials in the ApplicationDeployment.[^ra]
- **No interoperability.** Without a common mechanism, each WFM and device vendor invents its own
  handling, or values are configured by hand on each device. The same deployment then succeeds on
  one conformant device and fails on another.
- **No central control.** A value typed in on a device has no expiry, cannot be revoked from the
  WFM and is invisible to the operator.
- **No direct vault access for devices.** Giving every device direct access to a vault would need a
  device credential at the vault, network reach from every device, and vault-side trust in Margo
  identities. *Registry access through MIAF* rejected the equivalent for registries, because it
  needs a new identity profile and reaches systems inside the Trust Domain only.[^ra]
- **Alignment with the identity framework.** `identity-framework.md` already gives the direction:
  for systems with their own authentication convention, the X.509-SVID serves as the root
  credential rather than as the wire-level mechanism. This proposal keeps the SVID on the Margo
  interface and leaves vault authentication to the WFM.

## Requirements alignment acknowledgement

**Related Feature(s):**
[Issue #145 - margo/specification](https://github.com/margo/specification/issues/145), a sub-issue
of [Issue #129](https://github.com/margo/specification/issues/129).

| Acceptance criterion | Covered by |
| --- | --- |
| Define how application developers can indicate which parameters are supposed to be protected | A `sensitive` marker on parameters in the application description (section 3) |
| Define how this information is protected during app configuration | WFM rules: values are never displayed, returned on other routes or logged (section 6) |
| Define how this information is protected in transit via the deployment specification | The desired state carries no value, only a marker and a version (section 4). Values travel on a dedicated route under mTLS with X.509-SVIDs (section 5) |
| Define how this information is protected in storage within the device | WFM Client rules: runtime secret mechanisms, no values in the deployment status, removal when the deployment is removed (sections 6 and 8) |
| Only the intended device can access the values | The WFM answers only a caller recognized by MIAF, and only for deployments assigned to it (section 6) |

Proposed to be out of scope, to be agreed with the TWG:

- **How the WFM integrates with a secrets vault.** It is not an interface between Margo components,
  and vault products have no common interface. *Registry access through MIAF* treats tenant
  credential management the same way.[^ra] Section 7 describes the responsibilities (informative).
- **Registry and pull credentials.** These are covered by *Registry access through MIAF* and are
  not carried on this route.[^ra]
- **Licensing and entitlement**, including how a vendor-supplied value such as a license key
  reaches the operator. This stays between the parties.
- **Value-level (end-to-end) encryption** of the response body beyond mTLS. It could follow as an
  extension (section 10.4).
- **Secrets generated on the device**, such as internal passwords between components of one
  application.
- **How a gateway WFM Client passes values to devices behind it.**
- **Federation between Trust Domains and JWT-SVID.**

## Technical proposal

### 1. Scope

This proposal applies to:

- an application description that declares sensitive parameters,
- a WFM that deploys such applications, and
- a WFM Client that installs them.

It asks nothing of a secrets vault. No new principal, no new identity profile and no federation are
introduced, and the X.509-SVID is never presented to a vault.

A sensitive value is consumed by the workload. It is not used to pull artifacts. Registry
credentials are delivered by the Registry Credentials endpoint of *Registry access through MIAF*
and MUST NOT be delivered by this one.

### 2. Terms

- **sensitive parameter**: a parameter that the application description marks as containing
  sensitive information.
- **secret value**: the value of a sensitive parameter for one deployment.
- **secret source**: the system the WFM obtains a secret value from, for example a secrets vault or
  a store in the WFM itself.
- **secrets version**: an opaque, non-sensitive string that changes whenever a secret value of a
  deployment changes.
- **operator**: the party that runs the WFM and decides its policy.

The principal is the WFM Client. Where this text says device, it means the Edge Compute Device that
hosts the WFM Client.

### 3. Application description: marking a sensitive parameter

A parameter definition gains an optional boolean attribute `sensitive`, which defaults to `false`.

```yaml
parameters:
  dbHost:
    value: db.local
    targets:
      - pointer: db.host
        components: ["app-backend"]
  dbPassword:
    sensitive: true
    targets:
      - pointer: db.existingSecret.password
        components: ["app-backend"]
configuration:
  sections:
    - name: Database
      settings:
        - parameter: dbPassword
          name: Database password
          description: Password of the plant database
```

> Illustrative. Field names other than `sensitive` must follow the current application description
> schema.

Rules:

- A sensitive parameter MUST NOT carry a default value.
- A WFM MUST treat a sensitive parameter as sensitive for every deployment of the application. The
  operator cannot remove the marking.
- The vendor SHOULD build the component so that it reads the value through the runtime's secret
  mechanism (section 8), for example a Kubernetes Secret referenced by the chart or a Compose secret
  mounted as a file, rather than through plain configuration values or environment variables.

### 4. Desired state: what a deployment carries

In the ApplicationDeployment:

- A sensitive parameter is listed with `sensitive: true` and MUST NOT carry a value.
- The deployment carries a `secretsVersion` if it has at least one sensitive parameter.

```yaml
spec:
  secretsVersion: "7"
  parameters:
    dbHost:
      value: db.plant1.local
      targets:
        - pointer: db.host
          components: ["app-backend"]
    dbPassword:
      sensitive: true
      targets:
        - pointer: db.existingSecret.password
          components: ["app-backend"]
```

> Illustrative. The placement of `secretsVersion` is an open point (section 12).

Additional rules:

- The desired state MUST NOT contain a secret value, a vault path or any other secret-source
  detail. The mapping from a parameter to a secret source is held by the WFM.
- When a secret value of a deployment changes, the WFM MUST change its `secretsVersion`. The state
  manifest then changes, and the WFM Client requests the values again.

### 5. Endpoint: Deployment Secrets

The subsections are modelled on the Registry Credentials endpoint of *Registry access through
MIAF*.[^ra]

#### Route and HTTP Methods

```https
GET /api/v1/deployments/{deploymentId}/secrets
```

`deploymentId` identifies a deployment in the caller's state manifest. The WFM answers with the
secret values of that deployment only. The WFM Client names no secret source.

Every `200` response is the complete current set of secret values for that deployment.

#### Request Headers

| Header | Description |
| --- | --- |
| `Accept` | *(optional)* The client SHOULD request `application/vnd.margo.deployment-secrets.v1+json`. If it is omitted, the WFM defaults to that format |

Authentication is mTLS with X.509-SVIDs, as on every Management Interface route. The response is
encrypted on that connection. Where the operator runs a TLS-offloading proxy in front of the WFM,
the body crosses the hop between proxy and WFM; protecting that hop is the operator's task. No
additional encryption of the body is defined in this version (section 10.4).

#### Response Codes

| Code | Description |
| --- | --- |
| `200 OK` | The body is the set of secret values. The response MUST carry `Content-Type: application/vnd.margo.deployment-secrets.v1+json` and `Cache-Control: no-store` |
| `403 Forbidden` | The request is rejected by the WFM's local policy, for example because the client relationship is retired or the deployment is not assigned to the caller. Problem type `not-authorized` |
| `404 Not Found` | The deployment is unknown. Problem type `about:blank` |
| `406 Not Acceptable` | No representation matches the `Accept` header. Problem type `server-cannot-generate-response` |
| `429 Too Many Requests` | The WFM limits the request rate. The response SHOULD carry `Retry-After`. Problem type `about:blank` |
| `501 Not Implemented` | The WFM does not offer the route. A WFM that does not offer the route MUST answer `501` rather than `404`, so that the two cases stay distinguishable |
| `503 Service Unavailable` | The WFM cannot obtain a value from its secret source at the moment. The response SHOULD carry `Retry-After`. Problem type `secret-source-unavailable` (new) |

#### Example Request

```http
GET /api/v1/deployments/a3e2f5dc-912e-494f-8395-52cf3769bc06/secrets HTTP/1.1
Host: wfm.example.com
Accept: application/vnd.margo.deployment-secrets.v1+json
```

#### Example Response

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.margo.deployment-secrets.v1+json
Cache-Control: no-store
Date: Fri, 13 Nov 2026 11:00:00 GMT

{
  "deploymentId": "a3e2f5dc-912e-494f-8395-52cf3769bc06",
  "secretsVersion": "7",
  "secrets": [
    {
      "parameter": "dbPassword",
      "value": "example-secret"
    },
    {
      "parameter": "clientCertificate",
      "value": "LS0tLS1CRUdJTi...",
      "encoding": "base64"
    },
    {
      "parameter": "cloudToken",
      "value": "example-token",
      "expiresAt": "2026-11-13T12:00:00Z"
    }
  ]
}
```

#### Example Error Response

The WFM cannot reach its secret source:

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/problem+json
Retry-After: 120

{
  "type": "https://docs.margo.org/specification/problem-types#secret-source-unavailable",
  "title": "Secret Source Unavailable",
  "status": 503,
  "detail": "The WFM could not obtain the secret values for this deployment from its secret source.",
  "instance": "/api/v1/deployments/a3e2f5dc-912e-494f-8395-52cf3769bc06/secrets",
  "retryable": true,
  "backoffStrategy": "exponential"
}
```

The problem type `secret-source-unavailable` is new and needs to be added to the list of problem
types.

#### Response Body Attributes

| Field | Type | Required? | Description |
| --- | --- | --- | --- |
| `deploymentId` | string | Y | The deployment the values belong to |
| `secretsVersion` | string | Y | The secrets version the values correspond to |
| `secrets` | array | Y | One entry per sensitive parameter that has a value. An empty array if none applies; it MUST NOT be omitted |
| `secrets[].parameter` | string | Y | The parameter name as declared in the application description |
| `secrets[].value` | string | Y | The secret value |
| `secrets[].encoding` | string | N | `utf-8` (default) or `base64`, for binary values such as keys or certificates |
| `secrets[].expiresAt` | string | N | RFC 3339 timestamp in UTC, for values the secret source issues with a lifetime. The WFM Client MUST NOT use the value after this instant |

#### Client Validation Rules

- The WFM Client MUST replace the values it holds for the deployment with every `200` response. A
  value that is no longer in the response MUST NOT be used any more.
- If `secretsVersion` in the response differs from the version in the desired state it has
  accepted, the WFM Client MUST request the state manifest again before applying the values.
- The WFM Client MUST NOT fail on fields it does not know.

#### Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant C as WFM Client
    participant W as WFM
    participant S as Secret source (e.g. vault)
    participant E as Container runtime
    Note over C,W: existing mTLS connection, X.509-SVIDs on both sides (MIAF)
    C->>W: GET /api/v1/deployments
    W-->>C: 200 state manifest (sensitive parameters marked, secretsVersion)
    Note over C: pull components and images (Registry access through MIAF)
    C->>W: GET /api/v1/deployments/{deploymentId}/secrets
    W->>W: recognize the caller, check the deployment is assigned to it
    W->>S: obtain the values (by the source's own means)
    S-->>W: values
    W-->>C: 200 secret values (no-store)
    C->>E: create runtime secrets, install or update the workload
    C->>W: deployment status (no values)
    Note over S,W: later, a value changes at the source
    W->>W: change secretsVersion of the deployment
    C->>W: GET /api/v1/deployments (manifest changed)
    C->>W: GET /api/v1/deployments/{deploymentId}/secrets
```

If the caller is not accepted, or the deployment is not assigned to it, the WFM answers `403` and
the WFM Client gets no value.

### 6. Rules

These rules cover the interface: what is exchanged, what the fields mean, and what each side does
on the interface. How a WFM connects to a secret source is its implementation and the operator's
policy (section 7).

The WFM:

- MUST apply the recognition rules of the WFM Identity Profile to every request.
- MUST answer only for a deployment that is assigned to the caller in its current desired state.
- MUST return, with every `200`, the complete set of secret values of that deployment at that
  moment. It MUST NOT return a partial set; if it cannot obtain a value of a required sensitive
  parameter, it answers `503`.
- SHOULD NOT place a deployment into the desired state before a secret source is configured for
  every required sensitive parameter.
- MUST NOT display a secret value in its user interface, return it on any other route, write it to
  logs, or include it in exports or error messages.
- MUST NOT persist a value it obtained from an external secret source beyond the request. It MAY
  cache it in memory, but not beyond its `expiresAt`.

The WFM Client:

- MUST pass secret values only to the runtime's secret mechanism of the components named in the
  parameter's targets.
- MUST NOT put a secret value into the deployment status, logs or diagnostic output.
- SHOULD NOT write a secret value to persistent storage in plaintext. Where the runtime requires a
  file, it SHOULD use memory-backed or access-restricted storage.
- MUST remove the secret values and the runtime secrets it created when the deployment is removed.
- MUST report a failed request in the deployment status, and MUST NOT stop a workload that already
  runs because of it.

When the WFM Client requests the values:

- when it installs or updates a deployment that has sensitive parameters;
- after it has accepted a state manifest in which the `secretsVersion` of a deployment changed;
- before a value expires that a later start of the workload still needs.

It SHOULD NOT request the values otherwise. After a failed request it MUST retry with a growing
delay, and it MUST honor `Retry-After`.

| Answer | What the WFM Client does |
| --- | --- |
| `200` | Replaces the values it holds for the deployment and applies them |
| `403` | Holds no value from the WFM for the deployment any more. Reports the failure in the deployment status |
| `404` | Requests the state manifest again; the deployment may have been withdrawn |
| `501` | The WFM does not offer the route. The deployment cannot be installed; reports the failure |
| `429`, `503`, `5xx`, no answer | Keeps the values that have not expired and retries with a growing delay |

### 7. How a WFM obtains a value (informative)

This section adds no rule. It says who is responsible for what, so that section 5 can be read in
its context.

| Party | Responsible for |
| --- | --- |
| Application vendor | Marks sensitive parameters, ships no value, and builds components that read values through the runtime's secret mechanism |
| Secret source operator, for example a vault team | Holds the values and grants the WFM read access to the paths its deployments need |
| Operator | Maps each sensitive parameter of a deployment to a secret source, and makes sure every required value exists |
| WFM | Obtains the values and answers each WFM Client for its deployments (section 6) |
| WFM Client | Requests the values, applies them through the runtime and never exposes them (section 6) |

A WFM can come to hold a value in two ways. The WFM Client cannot tell them apart and does not need
to.

- **Resolved from a secret source.** The WFM holds an identity at a vault and reads the value when
  the WFM Client requests it. Vault products have no common interface, so a WFM typically uses one
  adapter per product. The vault stays the system of record. The WFM's vault identity should be
  read-only and limited to the paths its deployments need.
- **Stored in the WFM.** The operator enters the value into a store of the WFM. This works without
  a vault, but the WFM becomes the holder of the value.

In both cases the WFM holds at least one long-lived root credential: its vault identity, or the
protection of its own store. A compromised WFM can reach what that credential allows
(section 10.3).

### 8. Use with common runtimes (informative)

Read from public product documentation. None of it was run for this proposal.

| Runtime | How the value reaches the workload | Note |
| --- | --- | --- |
| Kubernetes / Helm | The WFM Client creates a Kubernetes Secret that the chart references, for example through an `existingSecret` value | Kubernetes Secrets are base64-encoded, not encrypted, unless encryption at rest is configured. Helm stores release values in the cluster, so a secret should not be passed as a plain chart value |
| Compose | The WFM Client provides the value as a Compose secret, mounted into the container as a file | Environment variables are visible through runtime inspection and should be avoided where the application allows |

### 9. Disconnected and air-gapped sites (informative)

The device talks only to its WFM. Air-gapped operation is therefore a question of where the WFM and
its secret source run.

| Situation | Approach |
| --- | --- |
| Site-isolated, with an on-premises WFM | Run the secret source at the site as well. The device side is unchanged |
| WFM reachable, secret source not | The WFM answers `503`. Running workloads continue, and the device retries |
| Workload restarts while the WFM is unreachable | The runtime secret created earlier remains in place until the deployment is removed or a value expires. Reuse is governed by `expiresAt` |
| Fully offline device | A value provisioned on the device by other means remains possible but is outside this proposal |

### 10. Security

#### 10.1 What protects a secret value

| Where | Protection |
| --- | --- |
| Application package and registry | No value is part of the package; a sensitive parameter has no default |
| Configuration in the WFM | Values are never displayed, returned on other routes, logged or exported (section 6) |
| Desired state | No value and no source detail, only a marker and the secrets version (section 4) |
| Between WFM Client and WFM | mTLS with X.509-SVIDs under the MIAF TLS requirements, and `Cache-Control: no-store`. A TLS-offloading proxy the operator runs sees the body, and protecting the hop behind it is the operator's task |
| Who gets a value | The recognition rules of the WFM Identity Profile on every request, the accepted-client policy, and the check that the deployment is assigned to the caller |
| In the WFM | Values from an external source are not persisted beyond the request (section 6). Protecting the WFM's root credential is the operator's task |
| On the device | Runtime secret mechanisms only, never in the deployment status, removed with the deployment |
| Between WFM and secret source | The secret source's own authentication and TLS. This connection is outside MIAF; the X.509-SVID is never presented on it |

#### 10.2 Revocation

Revocation follows MIAF:

- Where the WFM lists its clients one by one, removing a client from the accepted-client policy
  makes its next request fail.
- A WFM Client whose SVID expired has no mTLS connection and gets no value. Delivery fails closed.
- Withdrawing a deployment from a device makes further requests for it fail with `403`.

Values already delivered stay in the runtime until the deployment is removed. Changing a value at
the source, together with a new `secretsVersion`, replaces it on the devices that still hold the
deployment.

#### 10.3 Threats

| Attacker | Today (plaintext parameter or manual configuration) | With this proposal |
| --- | --- | --- |
| A listener on the network | Sees nothing under mTLS | Sees nothing |
| Whoever reads a persisted or forwarded copy of the desired state | Reads the value | Reads no value |
| A WFM user without special rights | May see the value in the UI | Sees no value |
| Root on one device | Reads the values of its deployments | Reads the values of its deployments; this cannot be prevented once a workload uses them |
| A stolen SVID of a WFM Client | Reaches the desired state, including plaintext values | Reaches the values of that device's deployments until the client is removed from the accepted-client policy |
| A compromised WFM | Holds every value | Holds the root credential to its secret source and can read what that allows |

#### 10.4 Residual risks

- A secret value is a bearer secret. Whoever obtains it can use it until it is changed at the
  source.
- The WFM sees the plaintext of every value it delivers. Value-level encryption to a device-bound
  key would remove the exposure on a TLS-offloading hop; it is left to a later extension.
- MIAF requires no hardware binding of the SVID key, so root on a device or a stolen key can
  request values as long as the client is accepted.
- A WFM that accepts every client of its namespace, without listing them, cannot withdraw one
  client.
- Other local users of the container runtime may be able to read a value passed to it.
- A device with a wrong clock may drop a value with `expiresAt` too early, or use one that the
  source no longer accepts.

### 11. Relation to "Registry access through MIAF"

| Aspect | Registry Credentials | Deployment Secrets (this proposal) |
| --- | --- | --- |
| Consumer | The WFM Client and the container runtime, for pulling | The workload |
| Route | `GET /api/v1/registry-credentials` | `GET /api/v1/deployments/{deploymentId}/secrets` |
| Scope of an answer | All registries the caller's deployments need | One deployment |
| Expiry | Required | Optional |
| Authentication | mTLS with X.509-SVIDs | Same |
| Backend integration | By the registry's own means, informative | By the secret source's own means, informative |

The two routes are independent. A WFM may implement either or both.

### 12. Open points for the TWG

1. The final attribute names in the application description and the ApplicationDeployment, and
   the placement of `secretsVersion`.
2. How a WFM learns that a WFM Client supports this route, so that it does not assign a deployment
   with sensitive parameters to a client that cannot install it.
3. A per-deployment answer, as proposed here, or a complete set for all deployments, as in
   *Registry access through MIAF*.
4. Whether value-level encryption is a later extension or part of this version.
5. A maximum size for a value.
6. How a gateway WFM Client handles values for devices behind it.

## Breaking Changes

None expected. All changes are additive.

- **Application description.** The `sensitive` attribute is optional and defaults to `false`.
- **Desired state.** A deployment without sensitive parameters is unchanged. A WFM Client that does
  not support this proposal cannot install a deployment with sensitive parameters; the WFM
  therefore needs to know client support (open point 2).
- **Management Interface.** One new route. A WFM without it answers `501`.
- **Other systems.** Nothing is asked of a secrets vault. MIAF and the WFM Identity Profile are
  unchanged.

**Transition note.** A WFM that does not yet understand the `sensitive` attribute treats the
parameter as an ordinary one and could display or transmit its value in plaintext. Vendors should
be aware of this during the transition.

## Alternatives considered (optional)

| Alternative | Why not |
| --- | --- |
| Plaintext values in the ApplicationDeployment | Desired state is persisted and passed on |
| Values encrypted to a device key inside the desired state (for example JWE) | Needs device encryption keys, their registration and re-encryption on key rotation, and the WFM still sees the plaintext at configuration. It remains a candidate extension for operators who run TLS-offloading proxies |
| The device accesses the vault directly with its SVID | Every vault would need to trust the Margo Trust Domain, every device would need reach to the vault, and vaults outside the Trust Domain would need federation |
| The device obtains a vault token from the WFM and reads the vault itself | Keeps values out of the WFM, but exposes vault topology and reachability to every device and needs vault-specific clients on devices. It may be reconsidered for very large values or dynamic secrets |
| Carrying values on the Registry Credentials route | That route serves the pullers only and excludes values a workload consumes |
| A complete set for all deployments in one call | Every call would expose every value of the device; a per-deployment answer limits exposure |
| Manual configuration on each device | Not central, not revocable, not interoperable. It remains possible outside this proposal |

## Rejection reason

Not applicable.

