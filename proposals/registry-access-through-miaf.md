# Specification Update Proposal: Registry credentials on the Management Interface

## Owner

@Beckhoff-PaulH

## Summary

A WFM Client obtains registry credentials for pulling, each with an expiry, from its own WFM, over
the Management Interface connection it already has. The WFM authenticates the caller with MIAF as on
every call and answers with the entries for the registries the caller's deployments need a
credential or a mirror for. An entry carries an `auth` object with a type. Three types are defined,
the three ways in which a registry is commonly accessed: `basic`, a username and a secret, which
every WFM Client supports, and the optional `identity-token` and `registry-token`. Each has an
expiry, and further types can be added later.

Such a credential can be a token that the WFM had the registry issue for this WFM Client alone:
pull-only, expiring, and limited to repositories where the WFM knows them. The WFM Client pulls a
component with such a credential and passes the credential on to its container runtime for the
images.

An entry can name a mirror that serves a registry in its place (section 4.3); such an entry carries
no credential where the mirror asks for none. A public registry needs no entry and is pulled as
today, unless a mirror serves it.

Every answer is the complete current set and replaces the one before it.

MIAF, the
[WFM Identity Profile](https://docs.margo.org/specification/identity/wfm-identity-profile/) and the
[desired-state documents](https://docs.margo.org/specification/margo-management-interface/desired-state/)
are not changed.

## Reason for proposal

The specification defines what a device pulls and how it checks the bytes of a Compose Archive
(the OCI digest), but not how the device proves that it may pull.

- Today a device pulls from a public registry on its own. For a private registry a person has to
  log in on every device, or an implementation supports anonymous registries only. The same
  deployment succeeds on one conformant device and fails on another.
- A credential typed in on a device has no expiry, cannot be revoked from the WFM and is invisible
  to the operator.
- Private registries are the normal case, also inside one organization.
- The [identity framework](https://docs.margo.org/specification/identity/identity-framework/)
  already gives the direction: for an interface into an ecosystem with its own authentication
  convention, such as an OCI registry, a component's X.509-SVID is expected to serve as the root
  credential it uses to obtain an ecosystem-native credential, rather than as the wire-level
  authentication mechanism itself. This proposal defines that step.

## Requirements alignment acknowledgement

**Related Feature(s):**
[Issue #129 - margo/specification](https://github.com/margo/specification/issues/129), with its
sub-issues [#15](https://github.com/margo/specification/issues/15) and
[#145](https://github.com/margo/specification/issues/145).

| Acceptance criterion of #129 | Covered by |
| --- | --- |
| Standard authorization mechanisms for Helm packages, container images and Compose tar files | One object for all three: `auth`, with a type for each of the three ways in which a registry is commonly accessed. `basic` is supported by every WFM Client offering the route and accepted by the common runtimes; `identity-token` and `registry-token` are optional (sections 3 and 6). Further types can be added without changing the route (Auth Types, section 3) |
| How the WFM receives and manages the tenant's credentials | Managing: minimum rules for a WFM that holds credentials (section 4.1). Receiving: no interface is defined, because the operator's side of a WFM is not a Margo interface; section 5 describes the responsibilities and the two ways (informative) |
| How the WFM prepares the credentials for the edge device to pull | The route (section 3) and the rules (section 4) |
| How the edge device stores the credentials | Rules for the WFM Client as holder (section 4.2): not available to a workload, passed on to the container runtime only, not kept in clear text in persistent storage of the WFM Client, kept out of clear-text storage of the runtime where the runtime offers a way, removed when no longer needed. In addition not used after the expiry (section 3) and never in the deployment status (section 4) |

Proposed to be out of scope, to be agreed with the TWG:

- licensing and entitlement, i.e. who may buy or use a product. Issue #15 raised this question;
  this proposal covers the technical part of #15, how a credential reaches the device, and leaves
  entitlement to the parties;
- secrets inside a deployment (#145);
- what a registry could offer so that a WFM needs no long-lived credential of a tenant. This
  proposal asks nothing of a registry; that question can be a proposal of its own;
- artifact signing;
- integration of a WFM with a secret provider, such as OpenBao, HashiCorp Vault, Azure Key Vault
  or AWS Secrets Manager;
- how a device learns the trust anchor for a registry's TLS certificate. This also applies to a
  registry that needs no credential and can be a proposal of its own;
- a mirror that serves a registry under a different repository path, as some pull-through caches
  do. It needs a path mapping per entry, which not every runtime can apply, and can be added as an
  optional field later;
- a mirror that is reached without TLS, because the credential would cross the network
  unprotected;
- federation between Trust Domains and JWT-SVID, the later stage sketched in the discussion of
  #129.

Related proposals in work. This proposal depends on none of them:

- [Handling sensitive application parameters](https://github.com/margo/specification-enhancements/pull/118)
  (#145) covers values a workload consumes. They are not carried on this route.
- [OCI artifact signing](https://github.com/margo/specification-enhancements/pull/100) covers what
  is pulled. A signature refers to the digest of an artifact and so also holds for a mirror.
- [Removing duplicated content from the ApplicationDeployment](https://github.com/margo/specification-enhancements/pull/114)
  lets a WFM Client retrieve the application package itself. The Application Registry then is one
  more registry its deployments need, and the route carries an entry for it without change.
- [Deployment type for native workloads](https://github.com/margo/specification-enhancements/pull/109)
  names OCI registries among its sources. Those fit this route; other sources are not covered.
- The refinement of gateways ([#234](https://github.com/margo/specification/issues/234),
  [#235](https://github.com/margo/specification/issues/235)) decides how a gateway serves the
  Workload Targets behind it. How it passes credentials on stays open here until then.

Statements about the specification refer to v1.0.0-rc.4. Since that release the Compose Archive
and the Component Registry are defined in the deployment technology specifications for [Compose](https://github.com/margo/deployment-specification-compose) and
[Helm](https://github.com/margo/deployment-specification-helm).

## Technical proposal

### 1. Scope

This proposal applies to a WFM and a WFM Client that support components from private OCI registries.
Neither is required to; one that does uses this route, so that the two sides need no agreement
beyond the specification. It asks nothing of a registry: every registry that accepts a username and
a secret works as it is.

No new principal, no new identity profile and no federation are introduced. The X.509-SVID is
never presented to a registry.

A registry credential is used by the two pullers to fetch artifacts. It is not handed to a workload
and is not part of the desired state. Values that a workload itself consumes, such as a password or
a connection string, are the subject of #145 and are not carried on this route.

### 2. Terms

- **registry credential**: what a puller presents to a registry to be allowed to pull, together
  with an expiry. Its forms are the types of the `auth` object (Auth Types, section 3).
- **issued credential**: a registry credential that the WFM created or obtained for this purpose
  and that the registry itself stops accepting at its expiry.
- **pass-through**: the WFM hands out, unchanged, a long-lived credential the operator stored.
- **puller**: the WFM Client pulling a component (a Compose Archive, a Helm chart) from a Component
  Registry, or the container runtime pulling the images that component names.
- **repository**: one full OCI repository name on one registry host.
- **mirror**: a registry that serves the artifacts of another registry in its place, under the
  same repository paths, for example a pull-through cache or a local registry at a site that
  cannot reach the original.
- **operator**: the party that runs the WFM and decides its policy.
- **tenant**: the term of #129 for the party whose access to a registry a credential stands for.
  Where one WFM serves several such parties, what this text says of the operator's credentials holds
  for each of them separately (section 4.1).

The principal is the WFM Client. Where this text says device, it means the Edge Compute Device
that hosts the WFM Client. A WFM Client that acts as a gateway receives the set for the
deployments of all the Workload Targets it reports for; how it passes credentials to a Workload
Target behind it is not defined here.

### 3. Endpoint: Registry Credentials

The subsections are modelled on the State Manifest endpoint of the
[Desired State page](https://docs.margo.org/specification/margo-management-interface/desired-state/).

#### Route and HTTP Methods

```https
GET /api/v1/registry-credentials
```

The route takes no parameter. The WFM answers for every registry that the caller's deployments need
a credential or a mirror for (section 4). The WFM Client names nothing: only the WFM knows which
registries the deployments of a caller need, and a caller cannot ask for a registry that is not
among them.

Every `200` response is the complete current credential set of the caller. Unlike the State Manifest
endpoint the route has no `ETag` and no `304`: the body carries secrets that expire, so a response
is not to be stored or revalidated by anything between the two sides, and a WFM Client asks on few
occasions only (section 4).

#### Request Headers

| Header | Description |
| --- | --- |
| `Accept` | *(optional)* The client SHOULD request `application/vnd.margo.registry-credentials.v1+json`. If it is omitted, the WFM defaults to that format |

Authentication is mTLS with X.509-SVIDs, as on every Management Interface route. The response is
encrypted on that connection. Where the operator runs a TLS-offloading proxy in front of the WFM,
as the Management Interface allows, the body crosses the hop between proxy and WFM, which MIAF
requires the operator to protect. No additional encryption of the body is defined.

#### Response Codes

| Code | Description |
| --- | --- |
| `200 OK` | The body is the credential set. The response MUST carry `Content-Type: application/vnd.margo.registry-credentials.v1+json` and `Cache-Control: no-store` |
| `403 Forbidden` | The request is rejected by the WFM's local policy, for example because the client relationship is retired. As on the other routes the WFM SHOULD answer with the problem type `not-authorized` |
| `406 Not Acceptable` | No representation matches the `Accept` header. Problem type `server-cannot-generate-response` |
| `429 Too Many Requests` | The WFM limits the request rate. The response carries `Retry-After`, which the Management Interface requires for this code. Problem type `about:blank` |
| `404 Not Found` | The WFM does not know the route, for example because it predates this proposal, and answers as for any unknown path. Problem type `about:blank` |
| `501 Not Implemented` | The WFM knows the route and does not offer it. A WFM Client treats both answers alike (section 4). Problem type `about:blank` |

#### Example Request

```http
GET /api/v1/registry-credentials HTTP/1.1
Host: wfm.example.com
Accept: application/vnd.margo.registry-credentials.v1+json
```

#### Example Registry Credentials Response

Two private registries, one of them with two credentials, and a local mirror of a vendor's
registry:

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.margo.registry-credentials.v1+json
Cache-Control: no-store
Date: Fri, 13 Nov 2026 11:00:00 GMT

{
  "credentials": [
    {
      "registry": "registry.example.com",
      "repositories": [
        "components/feed/app-a",
        "images/feed/app-a"
      ],
      "auth": {
        "type": "basic",
        "username": "example-user",
        "secret": "example-secret",
        "expiresAt": "2026-11-13T12:00:00Z"
      }
    },
    {
      "registry": "registry.example.com",
      "repositories": [
        "images/other-vendor"
      ],
      "auth": {
        "type": "basic",
        "username": "second-user",
        "secret": "second-secret",
        "expiresAt": "2026-11-13T12:00:00Z"
      }
    },
    {
      "registry": "images.example.org:5000",
      "auth": {
        "type": "basic",
        "username": "another-user",
        "secret": "another-secret",
        "expiresAt": "2026-11-13T12:00:00Z"
      }
    },
    {
      "registry": "mirror.plant1.example.com:5000",
      "mirrorOf": [
        "images.vendor.example.net"
      ],
      "auth": {
        "type": "basic",
        "username": "mirror-user",
        "secret": "mirror-secret",
        "expiresAt": "2026-11-13T12:00:00Z"
      }
    }
  ]
}
```

#### Example Response Without Credentials

The deployments of the caller use public registries only:

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.margo.registry-credentials.v1+json
Cache-Control: no-store
Date: Fri, 13 Nov 2026 11:00:00 GMT

{
  "credentials": []
}
```

#### Example Error Responses

The caller is not accepted by the WFM's local policy:

```http
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json

{
  "type": "https://docs.margo.org/specification/problem-types#not-authorized",
  "title": "Not Authorized",
  "status": 403,
  "detail": "The request is not authorized by the WFM's local policy (for example, the client relationship has been retired).",
  "instance": "/api/v1/registry-credentials"
}
```

The WFM limits the request rate:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/problem+json
Retry-After: 60

{
  "type": "about:blank",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "Rate limit exceeded. Retry after the indicated period.",
  "instance": "/api/v1/registry-credentials",
  "retryable": true,
  "backoffStrategy": "exponential"
}
```

#### Response Body Attributes

| Field | Type | Required? | Description |
| --- | --- | --- | --- |
| `credentials` | array | Y | The credential entries. An empty array if the caller needs none; it MUST NOT be omitted |
| `credentials[].registry` | string | Y | The registry host the puller connects to and presents the credential to, with the port if it is not 443. Several entries MAY name the same host |
| `credentials[].mirrorOf` | array of string | N | Registry hosts that `registry` serves as a mirror. A reference that names one of them is pulled from `registry`. With or without the field, the entry is also meant for references that name `registry` itself |
| `credentials[].repositories` | array of string | N | Repository path prefixes on that host the entry is meant for. A prefix matches whole path segments: `images/app` matches `images/app/backend` and not `images/app2`. If it is absent, the entry is meant for every repository on the host. Neither the operator nor the WFM has to know repository names: an entry without the field is complete |
| `credentials[].auth` | object | Y, except with `mirrorOf` | How the puller authenticates to the registry. An entry with `mirrorOf` MAY omit it where the mirror needs no credential; such an entry stays in use until a response no longer carries it |
| `credentials[].auth.type` | string | Y | The kind of credential: `basic`, `identity-token` or `registry-token` (Auth Types below). Further values may be defined later |
| `credentials[].auth.username` | string | Y for `basic` | The username to present |
| `credentials[].auth.secret` | string | Y | The secret to present: a password or a token with `basic`, the token itself with the other two types, hence the neutral name |
| `credentials[].auth.expiresAt` | string | Y | RFC 3339 timestamp in UTC. The WFM Client MUST NOT use the entry after this instant. For a credential that has no expiry of its own the WFM sets one; it then bounds how long a WFM Client uses the entry before it asks again |

A repository in a public registry has no entry, unless a mirror serves that registry. A reference
that names no registry host is resolved as the runtime resolves it; this proposal defines no
default host.

#### Auth Types

A registry that follows the distribution specifications is accessed in one of three ways, and each
is a type here. The names of the two token types follow the Docker Engine API and the Kubernetes
Container Runtime Interface, which call them identity token and registry token.

| `auth.type` | Fields besides `expiresAt` | How the puller uses it | WFM Client |
| --- | --- | --- | --- |
| `basic` | `username`, `secret` | Presents both with HTTP Basic authentication, to the registry or to the token service the registry names in its challenge | MUST support |
| `identity-token` | `secret` | Presents the secret as a refresh token to the token service the registry names, and pulls with the access token it gets in return | MAY support |
| `registry-token` | `secret` | Presents the secret to the registry as a bearer token. Such a token is already limited to a scope and short-lived; an entry of this type therefore carries `repositories` and names there what the token is valid for | MAY support |

Which type a WFM sends follows from what it holds or can obtain. A username with a password or with
a token that is used like a password is `basic`; this covers robot accounts and the access tokens of
hosted registries. A WFM that logged in at a token service and hands on what it received sends an
`identity-token`. A WFM that fetched the bearer token for exactly the repositories of the caller
sends a `registry-token`; the device then holds nothing that reaches further than that scope.

Two ways are left out on purpose. A registry without authentication needs no type: it has no entry,
or as a mirror an entry without `auth`. A client certificate is not a type, because its private key
would have to travel on the route.

Extending the set of types later:

- A new type is a new value of `auth.type` with its own fields inside `auth`, defined by a later
  proposal. `registry`, `repositories`, `mirrorOf` and `expiresAt` keep their meaning for every
  type.
- A WFM Client skips an entry whose type it does not support (Client Validation Rules), so a new
  type never breaks a WFM Client that predates it. The media type stays `v1` for such an addition.
- A WFM MAY send several entries for the same registry and repositories with different types, the
  preferred one first. A WFM Client uses the first whose type it supports. A WFM that sends an entry
  of another type SHOULD send a `basic` entry for the same registry after it, where it can obtain
  one, since `basic` is the one type every WFM Client supports.
- An addition that a WFM Client can ignore without acting wrongly, such as a further type or an
  informative field, stays within `v1`. An addition that a WFM Client has to understand in order to
  act correctly, for example one that changes from where or under which path it pulls, comes with a
  new version of the media type and not as a field that an older WFM Client would silently ignore.
- `basic` is the type every WFM Client supports in `v1`, so that a WFM and a WFM Client always share
  one. This is tied to the version: a later version of the media type can name another type in its
  place and keep `basic` as an optional one.
- A type does not have to carry a secret. One that tells the WFM Client to present an identity of
  its own, for example a JWT-SVID, fits the same object; what MIAF needs for that first is described
  in section 8.

A preferred type with `basic` behind it:

```json
{
  "credentials": [
    {
      "registry": "registry.example.com",
      "repositories": ["images/feed/app-a"],
      "auth": {
        "type": "registry-token",
        "secret": "example-bearer-token",
        "expiresAt": "2026-11-13T11:05:00Z"
      }
    },
    {
      "registry": "registry.example.com",
      "repositories": ["images/feed/app-a"],
      "auth": {
        "type": "basic",
        "username": "example-user",
        "secret": "example-secret",
        "expiresAt": "2026-11-13T12:00:00Z"
      }
    }
  ]
}
```

#### Client Validation Rules

- The WFM Client MUST replace the credential set it holds with every `200` response. An entry that
  is no longer in the response MUST NOT be used any more.
- An entry applies to a reference directly if its `registry` is the host the reference names, and as
  a mirror if its `mirrorOf` contains that host. In both cases its `repositories`, if present, has
  to contain a path prefix of the repository. The scheme `oci://` of a component reference is not
  part of the host. Hosts are compared without regard to case, and a host with the port 443 equals
  the same host without a port.
- An entry that has expired, and an entry the WFM Client skips, does not apply.
- For a pull, the WFM Client MUST first choose among the entries that apply as a mirror, and only
  if there is none among those that apply directly. Within either group it chooses the entry whose
  `repositories` contains the longest path prefix. An entry without `repositories` is the least
  specific. Among entries that are equally specific it uses the first in the response.
- Where the chosen entry applies as a mirror, the WFM Client MUST pull from the `registry` of that
  entry, with the same repository path, in place of the host the reference names. If that pull
  fails, it MAY pull from the host the reference names, with the entry that applies directly if
  there is one.
- The WFM Client MUST support the `auth.type` `basic`. It MAY support `identity-token` and
  `registry-token`. It MUST skip an entry whose `auth.type` it does not know or does not support, as
  if the entry were not in the response, and MUST NOT fail on it.
- The WFM Client MUST NOT fail on fields it does not know.

#### Example: Which Entry Applies

An illustration of the rules above with the four entries of the example response, in their order.
It adds no rule.

| Reference in a component | Entry | Pulled from |
| --- | --- | --- |
| `registry.example.com/images/feed/app-a/backend:1.2` | First, by the prefix `images/feed/app-a` | The host the reference names |
| `registry.example.com/images/other-vendor/tool:3` | Second, by the prefix `images/other-vendor` | The host the reference names |
| `registry.example.com/charts/line-control:1.0` | None; no prefix matches | The host the reference names, with a credential provisioned on the device or without one |
| `images.example.org:5000/any/repository:1` | Third; it has no `repositories` and is meant for the whole host | The host the reference names |
| `images.vendor.example.net/vision/inspect@sha256:...` | Fourth, as a mirror | `mirror.plant1.example.com:5000/vision/inspect` |
| A reference to a public registry that no entry names | None | The public registry, as today |

In this example no reference has more than one entry that applies. Where several apply, an entry
that applies as a mirror comes first, and within a group the longest path prefix decides.

#### Sequence Diagram

The flow for one deployment:

```mermaid
sequenceDiagram
    autonumber
    participant C as WFM Client
    participant W as WFM
    participant P as Public registry
    participant R as Private registry
    participant E as Container runtime
    Note over C,W: existing mTLS connection, X.509-SVIDs on both sides (MIAF)
    C->>W: GET /api/v1/deployments
    W-->>C: 200 state manifest
    C->>W: GET /api/v1/registry-credentials
    W->>W: recognize the caller, collect the registries its deployments need
    opt the WFM has the registry issue credentials
        W->>R: obtain them for this caller (by the registry's own means)
    end
    W-->>C: 200 the complete credential set
    Note over C: replace the set it holds
    alt component in a public registry
        C->>P: pull the component without a credential
    else component in a private registry
        C->>R: pull the component with the matching entry
    end
    Note over C: verify the OCI digest
    C->>E: pass the credentials on
    E->>P: pull public images
    E->>R: pull private images
    Note over C: later, after a state manifest that changes its deployments
    C->>W: GET /api/v1/registry-credentials
    W-->>C: 200 the complete credential set
```

If the caller is not accepted, the WFM answers `403` and the WFM Client gets no credential.

### 4. Rules

These rules cover the interface: what is exchanged, what the exchanged fields mean, and what each
side does on the interface. They add minimum rules for the two holders of a credential, the WFM
(section 4.1) and the WFM Client (section 4.2). How the operator hands a credential to a WFM, how
a WFM shows it, and whether it passes a stored credential through, are its implementation and the
operator's policy.

The rules for a WFM Client are in three places: how it reads a response (Client Validation Rules,
section 3), how it uses the set (this section), and how it holds a credential (section 4.2). What
applies to a mirror is collected in section 4.3.

The WFM:

- MUST recognize the caller and authorize every request as the WFM Identity Profile requires for
  the Management Interface, including the accepted-client policy.
- MUST answer only for registries that the deployments of the caller need. These are the Component
  Registries named in the
  [Application Descriptions](https://docs.margo.org/specification/applications/application-description/)
  of those deployments, and the registries the operator assigned to those deployments. It MUST
  include an entry for each of them for which it holds or can obtain a credential. Section 5
  describes how a WFM learns these registries, and section 4.3 the entry for a mirror.
- MUST return, with every `200`, the complete set that is valid for the caller at that moment.

For a credential in the response the following holds:

- `expiresAt` bounds how long the WFM Client uses an entry. What the credential allows at the
  registry, and whether the registry itself stops accepting it then, depends on how the WFM obtained
  it and is not fixed here (section 7.1). This proposal fixes no number for a lifetime: registries
  allow different lifetimes. A credential that is passed through has no expiry of its own; the WFM
  sets `expiresAt` for it, and the WFM Client then asks again.
- An entry is meant for both pullers: the WFM Client's pull of the component and the container
  runtime's pull of the images. Section 4.3 says how that holds for a mirror.

The WFM Client, in addition to the client validation rules of section 3:

- MUST present a credential only to the registry its entry names, and to the token service that
  registry names in its authentication challenge. A credential for a mirror is not presented to
  the registry it mirrors, and the other way round. Towards the container runtime this means: the
  WFM Client passes a credential on for the host its entry names and for no other. What a runtime
  then does with it is described in section 6 and is not in the hands of the WFM Client.
- MUST NOT present a credential over a connection that is not protected by TLS.
- Where no entry matches a repository, it uses a credential provisioned on the device if one
  exists, as today, and otherwise pulls without a credential.
- MUST NOT put a credential into the
  [deployment status](https://docs.margo.org/specification/margo-management-interface/deployment-status/).
- MUST report a failed pull in the deployment status of the deployment it belongs to, and MUST NOT
  stop a workload that already runs because of a failed request or a failed pull. A failed request
  has no status of its own; it shows where a pull then fails.

When the WFM Client requests the set:

- after it has adopted a state manifest that changes its deployments;
- after it has started, where it holds deployments and no set;
- before an entry expires that a later pull still needs, for example where the container runtime
  pulls an image again on its own;
- after a registry rejected a credential that has not expired.

It SHOULD NOT request the set otherwise. A request can make the WFM have a registry issue new
credentials, so a WFM Client that polls would cause load at the WFM and at the registry without a
benefit. An operator who replaces a credential in the WFM reaches a WFM Client through these
occasions: the old credential is rejected or expires, and the next response carries the new one.
After a failed request it MUST retry with a growing delay, and it MUST honor `Retry-After`. A
request has failed where the table below says so.

| Answer | What the WFM Client does |
| --- | --- |
| `200` | Replaces its set |
| `403` | Discards the entries it received from the WFM, because the WFM no longer accepts it; it does not retry on its own. Credentials provisioned on the device are not affected, and a workload that runs is not stopped |
| `404`, `406`, `501` | The WFM does not offer the route, or not in this format. Credentials provisioned on the device apply, as today. The WFM Client does not retry on its own |
| `429`, any other `5xx`, no answer | The request has failed. Keeps the entries that have not expired and retries with a growing delay |

#### 4.1 The WFM as holder

A WFM that offers the route:

- MUST let the operator store, replace and remove the credential for a registry, optionally
  limited to repository path prefixes, and name the registries it mirrors, without changing a
  deployment. A replacement or a removal MUST show in the next `200` response. By which means the
  operator does this is not defined.
- MUST protect a stored secret at rest, by encryption or in a secret provider, and MUST NOT put it
  into the desired state, into a log or into the answer of another Management Interface route.
- MUST keep the credentials of different tenants apart where it serves several, and MUST NOT answer
  a WFM Client with a credential that was stored for the deployments of another tenant, also where
  both use the same registry.
- SHOULD record which WFM Client received an entry for which registry and when, without the
  secret. After a leak the record tells the operator which devices held the credential.

#### 4.2 The WFM Client as holder

The WFM Client:

- MUST NOT make a credential available to a workload, for example as an environment variable or
  as a file inside a container.
- MUST pass a credential on only to the container runtime that pulls for its deployments.
- MUST NOT keep a secret in clear text in persistent storage of its own. An encoding such as
  base64 is clear text.
- Towards the container runtime it MUST use a way that keeps the secret out of clear-text
  persistent storage where the runtime offers one (section 6). Where the runtime offers none, the
  WFM Client MUST limit access to what it wrote to itself and that runtime; the copy that remains
  is a residual risk (section 7.4).
- MUST remove an entry, also from where it passed it on as far as the runtime allows, when the
  entry has expired, is no longer in the set, or its last deployment was removed.
- SHOULD keep a credential in memory only, or in storage protected by hardware where the device
  has it. Hardware is not required here, as MIAF does not require it for the key of the SVID
  either.
- MAY keep its entries across a restart in encrypted storage, so that it can pull without its WFM
  until they expire. The expiry of an entry holds there as well.

#### 4.3 Mirrors

A mirror is the usual answer where a site cannot reach a registry, or where an operator does not
want a credential of a vendor's registry on its devices: only the mirror holds that credential, and
the devices receive one for the mirror. A reference in a component keeps naming the original
registry; the entry with `mirrorOf` connects the two.

- **The entry.** Where the operator named a mirror for one of the registries the caller's
  deployments need, the entry for the mirror carries that registry in `mirrorOf`. The fields are
  described under Response Body Attributes (section 3).
- **Choosing an entry and pulling.** The Client Validation Rules (section 3) say when a mirror entry
  is chosen, from where the WFM Client then pulls, and when it may fall back to the host the
  reference names. A mirror entry comes first because the operator named the mirror on purpose: the
  site cannot reach the original, or the credential for the original is not meant to be on the
  device. Falling back is allowed and not required, since it only helps where the original can be
  reached.
- **Both pullers.** The WFM Client applies a mirror to its own pull itself. It passes a mirror on to
  the container runtime, together with the credential, where the runtime can take one without
  interrupting workloads that run (section 6). Where the device is already configured with that
  mirror, the entry supplies the credential for it.
- **The credential.** The rule that a credential is presented only to the registry its entry names
  (section 4) keeps the credential for a mirror and the one for the registry it mirrors apart.
- **The operator.** The operator runs the mirror and tells the WFM which registries it mirrors
  (sections 4.1 and 5). The deployment technology specifications describe how a mirror is set up for
  each runtime ([Helm](https://github.com/margo/deployment-specification-helm#local-registries),
  [Compose](https://github.com/margo/deployment-specification-compose#local-registries)).
- **Runtimes.** What the common runtimes accept differs (section 6).
- **Risks.** Sections 7.1 and 7.4.
- **Not covered.** A mirror under a different repository path, a mirror without TLS, and the trust
  anchor for a registry's TLS certificate (see the list of what is proposed to be out of scope).

### 5. How a WFM comes to hold a credential (informative)

This section adds no rule. It says who is responsible for what, so that the route of section 3 can
be read in its context.

| Party | Responsible for |
| --- | --- |
| Whoever runs the registry, for example an application vendor | Gives the operator access to the repositories. Whether and on which terms is entitlement and stays between the parties |
| Operator | Makes sure the WFM holds what it needs for every private registry its deployments use. Runs a mirror where a site needs one, and tells the WFM which registries it mirrors |
| WFM | Answers each WFM Client with the set for its deployments (section 4) |
| WFM Client | Uses the set for both pullers (section 4) |

A WFM can come to hold a credential in two ways. The WFM Client cannot tell them apart and does
not need to.

- **Stored and passed through.** The operator stores a credential for a registry in the WFM, and
  the WFM hands it out unchanged. This works with every registry. The credential is long-lived,
  and every WFM Client that needs the registry receives the same one.
- **Issued for the caller.** The WFM holds an account at the registry that may create credentials,
  and has the registry issue one for the calling WFM Client: expiring, and pull-only and limited to
  repositories as far as the registry offers that. Registries offer it under different names, for
  example robot accounts or scoped access tokens. The WFM then holds no credential that a device
  ever sees, at the price of an integration for each kind of registry.

Where a WFM keeps a stored credential is its implementation. A WFM may integrate with a secret
provider for this, but such integration is neither required nor standardized. The WFM Client is
not affected: it calls the route of section 3 and never a secret provider.

Mirrors are described in section 4.3.

When a WFM obtains a credential, on the request or ahead of it, and whether it keeps one for later
requests, is left to it. What is fixed is the outcome: every `200` carries the complete set that
is valid at that moment.

A WFM reads the Application Description and nothing inside a component. It therefore learns the
Component Registries on its own, and no other registry. The registries of the images are named in
the Compose file or in what a Helm chart renders, which a WFM does not inspect. For them the
operator assigns a registry to a deployment, to an application or to all of its deployments, when
storing the credential. A WFM is not expected to read a component.

A declaration of the image registries in the Application Description would let a WFM learn them on
its own. This proposal defines none; where a later proposal adds one, the rule in section 4 can name
it as a third source without a change to the route.

### 6. Use with common runtimes (informative)

Read from the product documentation. None of it was run for this proposal.

**Docker**

- How the credential reaches it: A credential helper that the Docker client calls, or the client's
  configuration file.
- Limit: Keyed by registry host, not by repository path.
- Without a clear-text copy on disk: Passing the credential with each pull through the Engine API,
  which leaves authentication to the client, or a credential helper. The configuration file holds
  the secret base64-encoded, which is clear text.

**Podman**

- How the credential reaches it: A key in `auth.json`, which may carry the repository path, or a
  credential helper.
- Limit: The default file lies in the user's runtime directory; whether that directory is
  persistent depends on the system.
- Without a clear-text copy on disk: A credential helper. The default file holds the secret
  base64-encoded under the user's runtime directory; whether that directory is kept in memory
  depends on the system.

**Kubernetes**

- How the credential reaches it: An image pull secret, which the WFM Client renews; or the kubelet
  credential provider, which matches a path prefix.
- Limit: A pull secret is stored in the cluster. The credential provider needs kubelet configuration
  and a binary on every node.
- Without a clear-text copy on disk: The kubelet credential provider: the kubelet keeps what the
  provider returns in memory. An image pull secret is stored base64-encoded and unencrypted unless
  the cluster encrypts secrets at rest.

**Helm**

- How the credential reaches it: A registry login for the chart; the images follow what is said for
  Kubernetes.
- Limit: One login per registry host.
- Without a clear-text copy on disk: A WFM Client that pulls the chart with its own OCI client needs
  no stored login. A registry login is stored the way the Docker client stores it.

The type `basic`, a username and a secret, fits all four. A runtime may pull an image again later,
for example when a pod is rescheduled; the WFM Client has to hold a valid entry then.

The two token types fit fewer. The Docker Engine API and the registry configuration of containerd
take an identity token, and the Container Runtime Interface has a field for each of the two. An
image pull secret and the kubelet credential provider carry a username and a password; the
documentation read for this proposal names no way to hand either token to Kubernetes through them.
Where a runtime takes no token, an entry of that type serves the WFM Client's own pull, and the
`basic` entry behind it serves the runtime.

Mirrors differ more:

- **containerd**, and with it the common Kubernetes distributions, accepts a mirror for any
  registry host in its host configuration directory and reads a change there without a restart.
  A credential for the mirror can only be set in the CRI registry configuration, which is
  deprecated, holds the secret unencrypted and takes effect after a restart of containerd. k3s
  writes both from `registries.yaml`, which it reads when it starts.
- **Kubernetes** matches an image pull secret and a credential provider to the image the
  reference names, so neither is keyed by a mirror.
- **Podman** accepts mirrors for any registry or path prefix, tries them in order and the original
  location last, and can limit a mirror to pulls by digest.
- **The Docker daemon** accepts mirrors for Docker Hub only.

The documentation leaves three points open: whether a credential that the kubelet passes for the
named registry is presented to a mirror, under which key Podman looks up the credential for a
mirror, and how the Docker daemon authenticates to a mirror.

A mirror that needs a credential is therefore straightforward for the WFM Client's own pull, and
with containerd it costs a clear-text secret in the node configuration and a restart. A mirror
that needs no credential fits all of them except Docker. Where a runtime cannot be given a mirror
for a host, the images of that host are pulled from the host itself, with the entry that applies
directly if there is one.

### 7. Security

#### 7.1 What protects the credential

- **Between WFM Client and WFM.** mTLS under the [MIAF TLS
  requirements](https://docs.margo.org/specification/identity/tls-requirements/): both sides are
  authenticated by their X.509-SVID and the body is encrypted. The response is marked
  `Cache-Control: no-store`. MIAF does not support a proxy that inspects the traffic.
  A TLS-offloading proxy the operator runs in front of the WFM sees the body, and the hop behind it
  is the operator's to protect.
- **Who gets a credential.** The recognition rules of the WFM Identity Profile on every request, the
  accepted-client policy, and the limitation to the registries the caller's deployments need.
- **What a credential can do.** Recommended, and the operator's policy: the WFM hands out an issued
  credential that is pull-only, limited to the repositories it knows the caller's deployments need,
  and no longer accepted by the registry after `expiresAt`. With pass-through none of this holds.
- **What is pulled.** Not the credential. The Compose Archive is fixed by its OCI digest, and an
  image reference in it that carries a digest (`name@sha256:...`) fixes the image as well. A
  reference with a tag only can name other bytes later, and with a mirror it is the mirror that
  decides which bytes a tag names.
- **On the device.** Not used after `expiresAt`, never put into the deployment status, not available
  to a workload, not kept in clear text in persistent storage of the WFM Client, kept out of
  clear-text storage of the runtime where the runtime offers a way, removed when no longer needed
  (sections 3, 4 and 4.2). Memory only, where the runtime allows it, is the obvious choice.
- **In the WFM.** Protected at rest and kept out of the desired state and the logs (section 4.1).
  Which store a WFM uses, and whether it passes a credential through, is its implementation and the
  operator's policy.
- **Between puller and registry.** The registry's own TLS, validated against a web or enterprise
  PKI. This connection is outside MIAF; the X.509-SVID is never presented on it.

#### 7.2 Revocation

Revocation follows MIAF. Where the WFM lists its clients one by one, removing a client from the
accepted-client policy makes the next request fail. A WFM Client that follows this proposal then
discards its entries (section 4). One that does not, for example because it is compromised, keeps
its registry access until the entries it holds expire. A WFM Client whose SVID expired, or whose
Trust Bundle no longer validates the WFM, has no mTLS connection and gets no credential: issuance
fails closed. A workload that already runs is not stopped by this proposal.

A deployment that is withdrawn does not shorten a credential at the registry: there it stays valid
until it expires. The WFM Client removes it once none of its deployments needs it (section 4.2).

Removing a credential in the WFM ends its delivery, not its validity. A credential that was passed
through stays valid at the registry until the operator replaces or disables it there. Only an
issued credential ends on its own, at its expiry.

#### 7.3 Threats

| Case | Today, a login on the device | With this proposal |
| --- | --- | --- |
| A listener on the network | Sees nothing | Sees nothing |
| Root on one device | Keeps access; it cannot be revoked from the WFM | Access until the client is removed from the accepted-client policy, then until expiry |
| A leaked credential | Valid without end | An issued credential is valid until expiry, for the repositories it is limited to |
| A stolen SVID of a WFM Client | Reaches the desired state | Reaches the desired state and, in addition, pull access to the registries of its deployments |
| A compromised WFM | Holds what it uses for the Application Registry | Holds, in addition, what it needs for Component Registries and image registries, which for a registry it does not control is a credential of the tenant |
| Pass-through in use | - | As today's login on the device: the credential is long-lived, and every device that receives it can leak it |

The specification recommends an Authentication Service between WFM and
[Application Registry](https://docs.margo.org/specification/applications/application-registry/) and
does not define it further. A WFM that follows the recommendation already holds a credential for
application packages. This proposal makes the WFM a holder for Component Registries and image
registries as well. For a registry it does not control that is a long-lived credential of the
tenant, which it exchanges by the registry's own means or, if the operator chose so, passes
through.

#### 7.4 Residual risks

- A registry credential is a bearer secret and is not bound to the device. Whoever obtains it can
  use it from anywhere until it expires.
- Root on a device, and whoever steals the SVID and key of a WFM Client, can request credentials as
  long as the client is accepted. MIAF requires no hardware binding of the key.
- A WFM that accepts every client of its namespace, without listing them, cannot withdraw one
  client without narrowing its policy to explicit entries or rotating the Trust Bundle.
- Other local users of the container runtime may be able to use a credential that was passed to
  it.
- A mirror serves the bytes in place of the registry it mirrors. A digest in the reference fixes
  them; with a tag the mirror is trusted like the registry. A WFM that names a mirror thereby
  decides where a WFM Client pulls from.
- How a credential reaches the container runtime is implementation-specific (section 6). Where a
  runtime takes a credential only as a file or as a stored object, a clear-text copy lies on the
  device until the WFM Client removes it. Whoever reads the disk of the device, or a backup of it,
  obtains the credential.
- A credential does not fix what is pulled. An image that a component names by a tag only can be
  replaced by whoever may push to its repository; a digest in the image reference prevents that,
  and this proposal does not require one.
- A device that cannot reach its WFM cannot renew its set. A workload that runs keeps running, but a
  pull after the expiry fails, for example when a container runtime fetches an image again. Whoever
  chooses the lifetime of a credential weighs this against the time a leaked credential stays
  usable; a site that has to run without its WFM for long is better served by a mirror at the site.
  A WFM Client that keeps its entries in encrypted storage (section 4.2) bridges a restart, not the
  expiry.
- With pass-through, none of the limits of an issued credential hold.
- An issued credential expires at the registry. A device with a wrong clock cannot extend it, but
  it may drop an entry too early or try one that is no longer valid.

### 8. Why the registry does not become a MIAF principal (informative)

The alternative that comes to mind first is that a puller presents its X.509-SVID to the registry.
The specification allows a registry to hold a MIAF identity. This proposal does not build on that,
for the following reasons.

- **A registry serves many Trust Domains.** A WFM and its WFM Clients share one Trust Domain, and an
  operator may run several. The registry of an application vendor serves the devices of every
  operator that uses the vendor's applications. To validate their SVIDs it would have to take in the
  Trust Bundle of each of these Trust Domains, keep it current and decide, operator by operator,
  whether to accept it. The specification defines recognition inside one Trust Domain; trust across
  Trust Domains is not defined in this release, and MIAF does not claim conformance with SPIFFE
  Federation. The number of Trust Domains is the same whichever form of SVID is presented.
- **An SVID does not say what may be pulled.** It names a WFM Client in a Trust Domain that the
  registry does not govern. Which repositories that client needs follows from its deployments, which
  only its WFM knows. The registry would need this for every device of every operator, and with it a
  further interface.
- **The registries in use would not conform.** A registry is typically accessed with a username and
  a secret, or with a token obtained with them. A requirement to accept SVIDs would rule out
  registries that an operator or a vendor does not run itself. This proposal asks nothing of a
  registry.
- **The puller of the images holds no SVID.** The container runtime pulls the images and is not a
  principal. The WFM Client would have to pull every image itself, or hand the SVID and its private
  key to the runtime. The key that authenticates the device to its WFM would then lie in a second
  place, and a key held in hardware cannot be handed over at all.
- **The specification points the other way.** For an interface into an ecosystem with its own
  authentication convention it expects the SVID to be the root credential and not the wire-level one
  (see Reason for proposal). No identity profile for a registry exists.

With the route, a registry keeps trusting what it trusts today, an account that the operator or the
vendor manages, and only the WFM has to recognize the devices, inside the Trust Domain it already
shares with them.

This does not close the way for later. In this proposal the X.509-SVID is never presented to a
registry. An identity profile for registries, together with a further `auth.type`, could add that
for a registry inside the operator's own Trust Domain, for example one at a plant, without changing
the route.

## Breaking Changes

None. The proposal adds the use of private registries; what works today keeps working.

- One additive route. A WFM Client that does not call it behaves as today.
- A WFM without the route answers `404` or `501`, and credentials provisioned on the device apply
  as today.
- Where the WFM supplies no entry for a repository, a credential provisioned on the device still
  applies.
- Nothing is asked of a registry; no existing registry becomes non-conformant.
- The desired-state documents are unchanged.

## Alternatives considered (optional)

None of these is excluded. They are not what a WFM and a WFM Client that support private registries
have to implement, for the reason given with each.

- **The registry as a MIAF principal, mTLS with the SVID.** Needs a new identity profile and reaches
  registries inside the Trust Domain only. Section 8 gives the reasons.
- **A JWT-SVID presented to the registry.** MIAF is X.509-SVID only and defines no federation. It is
  the later stage sketched in the discussion of #129; this route can stay beside it. It can be added
  later as a further `auth.type` that tells the WFM Client to present an identity of its own to the
  registry instead of a secret from the WFM.
- **A separate broker.** A broker that exchanges the X.509-SVID for a registry credential, as
  sketched in the discussion of #129. This is what the route does, with the WFM as the broker: it
  authenticates the SVID over mTLS and answers with a credential the registry accepts. A broker of
  its own would be one more component and principal, and one more party every registry or operator
  has to trust.
- **Direct WFM Client access to an external secret provider.** Requires additional identity,
  authorization, networking and provider integration on the device, and the provider does not know
  which registries a caller's deployments need; only the WFM does. A WFM may still use one behind
  the route (section 5).
- **Credentials inside the ApplicationDeployment.** A registry credential is used by the pullers
  only and is not meant to reach a workload, and it expires and is replaced more often than a
  deployment changes. Desired state is persisted and addressed by its digest, so every replacement
  would change the deployment. Values that a workload consumes are a different case and the subject
  of #145.
- **The WFM as a registry proxy.** Not required of every WFM: it would make every WFM a registry. A
  WFM MAY still be one and name itself as a mirror; the route then answers with the entry for that
  host.
- **The manual login.** Stays as the fallback where a WFM lacks the route or supplies no entry. As
  the only way it is not central, not revocable, not interoperable.

## Rejection reason

Not applicable.
