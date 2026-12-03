# Specification Update Proposal: Kubernetes cluster characteristics for the Helm deployment specification

## Owner(s)

- Josh Swanson
@jjaswanson4
Red Hat

- Tim Mirth
@mirthguitar
Red Hat

- Luca Ferrari
@lucamaf
Red Hat

## Summary

The approved [schema-agnostic matching SUP][sam] replaced the fixed device capabilities schema with a device profile made of characteristics: each one is a key/property. It leaves the definition of characteristics to each deployment technology specification. The approved [deployment specification separation SUP][dss] moves all Helm/Kubernetes content into an independent Helm deployment specification.

This SUP defines the **Kubernetes cluster characteristics** for the Helm deployment specification. It also defines how a Margo agent running on a cluster derives them from the Kubernetes API.

The guiding principle is that a Kubernetes cluster is a **managed endpoint**: an opaque workload target that exposes a conformant Kubernetes API. Margo decides *whether* a cluster is an eligible target for a deployment. The Kubernetes scheduler decides *where* inside the cluster each pod runs. Margo does not prescribe, inspect, or report the cluster's internal architecture (control plane layout, node roles, leader election, datastore).

The agent reports:

1. **API surface**: the Kubernetes version, the API groups and versions served, and installed Custom Resource Definitions (CRDs)
2. **Cluster resources**: allocatable and available CPU, memory, ephemeral storage, and extended resources (e.g., GPUs), aggregated across the cluster, plus an optional anonymized per-node summary with architecture and kernel
3. **Cluster features**: StorageClasses, IngressClasses, and RuntimeClasses as structured objects, with whether each RuntimeClass's handler is installed where the cluster reports it
4. **Install access scope**: which cluster-scoped resources the identity that applies deployments can create, whether that is the agent itself or a tool it delegates to

Application descriptions match against these characteristics using the approved `matchExpressions` grammar. Nothing in this SUP requires a workload fleet manager (WFM) to understand these characteristics. A WFM in passthrough mode works unchanged, and a WFM that knows the Core vocabulary can use the recommended [Dynamic WFM mappings](#6-recommended-dynamic-wfm-mappings).

## Reason for proposal

### 1. The Helm deployment specification needs cluster characteristics

The schema-agnostic matching SUP gives only made-up examples for Helm, and says explicitly that "defining these deployment characteristics is not within the scope of this SUP". Step 3a of the split (margo/specification#221) is a pure relocation of existing content and explicitly excludes cluster targeting. Without a definition like this one, every Kubernetes device vendor will invent its own characteristic keys, and application suppliers will have nothing interoperable to match against.

### 2. Cluster architecture is not Margo's concern

The historical device roles ("Standalone Cluster", "Cluster Leader") [[2]] and the MIAF multi-holder identity model for multi-node clusters [[3]] both forced Margo to understand the internal topology of the cluster. None of the following affects whether a cluster can accept a Helm chart deployment:

- whether the cluster is single-node or multi-node
- whether it uses etcd or an external datastore
- whether it runs on bare metal or virtual machines
- how it implements leader election

Worse, once a WFM starts reasoning about which node a workload should land on, Margo has built a second scheduler. That scheduler competes with the Kubernetes scheduler, is wrong whenever its snapshot is stale, and conflicts with taints, priorities, autoscalers, and quotas the cluster already enforces.

### 3. Device-shaped resource reporting misrepresents cluster capacity

The common characteristics suggested in the schema-agnostic matching SUP (e.g., `margo.org/resource/cpu` as a list of CPUs with core counts) describe a physical machine. For a Kubernetes cluster, the relevant quantities are what the Kubernetes API reports as **allocatable** across the cluster's Ready nodes [[4]], net of kubelet and system reservations. So does how much of that is still **available** after the requests of pods already scheduled, and whether any single node can fit a given pod.

### 4. The Kubernetes API already provides a rich capabilities model

Kubernetes clusters already expose the information needed for eligibility decisions:

- API discovery (`/api`, `/apis`) [[5]]
- CRDs [[6]]
- Node allocatable resources [[4]]
- StorageClasses [[7]], IngressClasses [[8]], and RuntimeClasses [[9]]
- ResourceQuotas [[10]]

Margo should reflect this surface rather than invent a parallel, less expressive model.

### 5. Alignment with the broader ecosystem

Fleet management tools (Open Cluster Management / Red Hat ACM, Rancher Fleet, Azure Arc, Google Anthos) all treat clusters as first-class logical endpoints, not as hardware devices. Aligning Margo with this model reduces friction for implementers.

> **Note:** The original version of this SUP also argued that device-centric identity fields (`vendor`, `modelNumber`, `serialNumber`) don't fit clusters. The schema-agnostic matching SUP resolves this: nameplate information is only a *suggested* common characteristic, and nothing in Core requires a cluster to report it.

## Requirements alignment acknowledgement

This SUP addresses:

- margo/specification#213 ([Define how Kubernetes edge devices can become targetable via Margo conformant applications](https://github.com/margo/specification/issues/213)). It defines standardized cluster characteristics, how deployments declare what they need, and how eligibility is decided by matching rather than by role assumptions. Per the boundary stated in #213, the cluster's own orchestrator remains solely responsible for scheduling and placement.
- margo/specification#105 ([Kubernetes operators](https://github.com/margo/specification/issues/105)), partially. It provides the reporting and matching half: which CRDs are installed, at which versions, and whether the agent has cluster-scoped access. Whether applications may install operators/CRDs remains #105's decision.
- margo/specification#221 ([Step 3a: Helm/Kubernetes deployment specification creation](https://github.com/margo/specification/issues/221)). This SUP is **additive** content for the Helm deployment specification created by #221. It does not change the relocation itself.

The following items are out of scope:

- Defining Core vocabulary or common characteristics (Core / common guidelines responsibility)
- The Helm deployment type identifier itself (defined by #221; this SUP uses a placeholder)
- Changes to Helm chart packaging, OCI artifacts, or the desired state protocol
- Whether applications may install CRDs/operators (#105)
- Multi-cluster federation or cross-cluster placement
- Kubernetes distribution conformance. Margo relies on the CNCF Certified Kubernetes program [[17]]
- Any mechanism by which Margo influences pod-to-node placement inside a cluster
- The hardware a cluster runs on (vendor, model and serial number of each machine). Matching on product identity belongs in a vendor-specific deployment specification, not in this one
- Characteristics for devices that aren't Kubernetes clusters, such as Compose hosts. Those need a sibling SUP for the Compose deployment specification. Where the two overlap (kernel, accelerators), it SHOULD use the same property names as this SUP, so one application description can match both

### SUP dependencies

- [Replace device capabilities with schema-agnostic device profile and characteristics][sam] (approved, [vote](https://github.com/margo/specification-enhancements/issues/107); Option 1, Dynamic WFM mappings, selected). Provides the profile endpoint, the characteristic envelope, the evolution rules, the matching grammar, and the mapping endpoint used here.
- [Separate Margo Core from deployment specifications][dss] (approved, [vote](https://github.com/margo/specification-enhancements/issues/108)). Places this content in the Helm deployment specification and forbids it from requiring WFM changes.
- [API artifact improvements: apiVersion & kind alterations](https://github.com/margo/specification-enhancements/issues/86) (approved). No typed manifest kinds.
- [Device specific parameter values](https://github.com/margo/specification-enhancements/blob/main/proposals/device-specific-parameter-values.md) (approved), as amended by schema-agnostic matching §11. Device-specific parameters are resolved on the device.
- [Replace device roles with capabilities](https://github.com/margo/specification-enhancements/blob/main/completed/sup_device_roles_to_capabilities.md) (approved). Removed cluster roles.

## Technical proposal

### Overview

This SUP defines the following characteristics, all owned by the Helm deployment specification:

| Key | Required? | Purpose |
|-----|-----------|---------|
| `margo.org/deployment/kubernetes` *(placeholder, see note)* | Y | Deployment characteristic: Kubernetes version and served API groups. Its presence is what makes the cluster a Helm target. |
| `margo.org/kubernetes/custom-resources` | N | Installed CRDs with group, kind, and served versions |
| `margo.org/kubernetes/resources` | Y | Cluster-aggregated allocatable and available resources, node count, optional per-node summary |
| `margo.org/kubernetes/storage-classes` | N | Available StorageClasses |
| `margo.org/kubernetes/ingress-classes` | N | Available IngressClasses |
| `margo.org/kubernetes/runtime-classes` | N | Available RuntimeClasses |
| `margo.org/kubernetes/access` | N | Which cluster-scoped resources the identity that applies deployments can create |

> **Note on the deployment characteristic key:** The Helm deployment type identifier is defined by the Helm deployment specification (margo/specification#221). `margo.org/deployment/kubernetes` is used throughout this SUP as a placeholder. The properties defined in [§3.1](#31-deployment-characteristic) attach to whatever identifier is chosen.
>
> This SUP recommends that the identifier be `margo.org/deployment/kubernetes` rather than one that names Helm. Nothing in these characteristics is specific to Helm. They describe the Kubernetes API a deployment is applied to. The first release can support only Helm charts. Plain Kubernetes manifests can then be added later as a non-breaking change under the same key, rather than needing a new one.

Each characteristic is a separate key, so each can evolve independently under the schema-agnostic matching evolution rules. A destructive change to, say, the StorageClass characteristic then requires a new key only for StorageClasses, not for the whole cluster description.

---

### 1. Managed endpoint model and the scheduler boundary

The following rules are normative for the Helm deployment specification:

1. A Kubernetes cluster is reported as **one** device profile, regardless of how many nodes it has. Individual nodes MUST NOT be reported as separate devices or profiles.
2. Characteristics describe the cluster as a workload target. They MUST NOT describe the cluster's internal architecture: no control plane node counts, node roles, etcd/datastore topology, leader election state, node names, IP addresses, labels, or taints. The agent MAY read node labels to derive a defined property (for example, `realtime` in [§3.3](#33-resources)), but MUST NOT report the labels themselves.
3. Matching decides only whether the cluster is **eligible** for a deployment. Placing pods on nodes is the responsibility of the Kubernetes scheduler [[18]].
4. A WFM, the Margo agent, and the Helm deployment process MUST NOT inject, add, or rewrite node selectors, node/pod affinity, tolerations, topology spread constraints, or any other placement directive in the application's manifests. Placement intent belongs in the chart, expressed with native Kubernetes primitives (see [§10](#10-chart-authoring-guidance-non-normative)).
5. The optional per-node summary in [§3.3](#33-resources) exists only to answer "can any single node fit this pod at all?" (e.g., a pod requesting 4 GPUs). It MUST NOT be used as a placement hint.

---

### 2. Conventions used by these characteristics

- **Units.** Per the schema-agnostic matching SUP, the WFM must never convert units, so every numeric property has exactly one unit:
  - CPU in **cores**, as a JSON number (millicore precision is preserved as a decimal, e.g. `47.5`)
  - memory in **MiB** (`Mi`), as a JSON number
  - ephemeral storage in **GiB** (`Gi`), as a JSON number
  - extended resources as integer **counts**

  The agent MUST convert Kubernetes quantity strings (`"48000m"`, `"196608Mi"`, `"1500Gi"`) into these units. Kubernetes quantity strings MUST NOT appear in numeric properties.

  Real nodes rarely report round numbers. Kubelets report memory in `Ki` that doesn't divide evenly into `Mi` (e.g., `"15720592Ki"`), and ephemeral storage often as plain bytes (e.g., `"114381692328"`). So that two agents report the same value for the same cluster:
  - The agent MUST sum quantities in their base unit (millicores, bytes) and convert once, after summing and after subtracting requests. Rounding each node before summing compounds the error across nodes.
  - CPU MUST be reported to millicore precision (at most three decimal places).
  - Memory MUST be rounded down to a whole `Mi`. Ephemeral storage MUST be rounded down to two decimal places of `Gi`. Rounding down means a matcher never sees capacity the cluster doesn't have.
  - Resources with no domain prefix that aren't CPU, memory or ephemeral storage (`pods`, `hugepages-2Mi`, `hugepages-1Gi`) are not extended resources and MUST NOT be reported in `extendedResources`.
- **Case.** Matching compares strings exactly and case-sensitively. Values copied from the Kubernetes API (kinds, API group names, resource names, `scope`, `volumeBindingMode`, class names) MUST be reported exactly as the API returns them, so that an application matches on the same value it writes in its own manifests. Values this SUP defines itself and that aren't copied from the API, such as `platform`, MUST be lowercase.
- **Matchable and informational properties.** Every property in these characteristics has a use in matching, except the ones marked *Informational*. Informational properties exist for WFMs that choose to couple to this deployment specification, for example to display them or to help with support. Application descriptions SHOULD NOT match on them. They are `kubernetesVersion.gitVersion` and `platform` ([§3.1](#31-deployment-characteristic)), and `kernel.version` ([§3.3](#33-resources)).
- **Omission.** If the agent cannot determine a characteristic (e.g., its RBAC does not permit listing CRDs), it MUST omit that characteristic rather than report it empty. An empty array means "determined, and there are none"; omission means "unknown".
- **Snapshots.** All values are point-in-time snapshots. The Kubernetes scheduler remains authoritative. A deployment matched against stale data may still be rejected by quota or remain Pending, and existing deployment status reporting covers that case.
- **Presence is not health.** A reported StorageClass, IngressClass, RuntimeClass or CRD means the object exists. It does not mean the provisioner, controller or operator behind it works. For example, a cluster can report a default StorageClass whose provisioner has no usable disks, so every PersistentVolumeClaim stays Pending. Matching on these characteristics is necessary, not sufficient. Install-time failures are reported through existing deployment status.
- **Matching gates placement, not updates.** `available` subtracts what deployments already running on the cluster request. Once a deployment is running, its own requests count against `available`. An application holding the only GPU makes the GPU unavailable, so matching it again on its next update would refuse the update. Matching on `available` is only meaningful before a deployment is first placed. When matching applies is Core's decision, not this SUP's. This SUP asks Core to state that matching gates the first placement of a deployment on a device, and that a WFM or agent SHOULD NOT remove or block a running deployment because it no longer matches.
- **Evolution.** These characteristics follow the schema-agnostic matching evolution rules: only additive changes under the same key, and a new key for any destructive change.

---

### 3. Characteristic definitions

#### 3.1 Deployment characteristic

The deployment characteristic identifies the cluster as a Helm/Kubernetes target and reports what determines which charts can be rendered and applied: the API server version and the served API groups.

This addresses the gap in the current device requirements, where the `.Capabilities.APIVersions.Has` Helm function needs the list of Kubernetes APIs to be provided out-of-band [[11]]. With this characteristic, the agent reports it directly.

| Property | Type | Required? | Description |
|----------|------|-----------|-------------|
| kubernetesVersion | object | Y | Kubernetes API server version, from `/version`. |
| kubernetesVersion.major | integer | Y | Major version. The agent MUST strip any non-numeric suffix from the `/version` `major` field. |
| kubernetesVersion.minor | integer | Y | Minor version. The agent MUST strip any non-numeric suffix (some distributions report e.g. `"31+"`). |
| kubernetesVersion.gitVersion | string | Y | *Informational.* The `gitVersion` field from `/version` (e.g., `"v1.31.2+k3s1"`). |
| apiGroups | array | Y | API groups served by the cluster, from `/api` (core group) and `/apis`. MUST contain at least the core group. |
| apiGroups[].name | string | Y | API group name (e.g., `"apps"`, `"gateway.networking.k8s.io"`). The core group MUST be the empty string `""`. |
| apiGroups[].versions | array of string | Y | Served versions in this group (e.g., `["v1", "v1beta1"]`). The preferred version SHOULD be listed first. |
| platform | string | N | *Informational.* The Kubernetes distribution, in lowercase (e.g., `"k3s"`, `"openshift"`, `"microshift"`, `"rke2"`). Application descriptions SHOULD match on API surface instead. |

<details>
<summary>JSON Schema</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://margo.org/schemas/helm/deployment.characteristic.schema.json",
  "title": "HelmDeploymentCharacteristic",
  "type": "object",
  "additionalProperties": false,
  "required": ["key", "properties"],
  "properties": {
    "key": { "const": "margo.org/deployment/kubernetes" },
    "properties": {
      "type": "object",
      "additionalProperties": false,
      "required": ["kubernetesVersion", "apiGroups"],
      "properties": {
        "kubernetesVersion": {
          "type": "object",
          "additionalProperties": false,
          "required": ["major", "minor", "gitVersion"],
          "properties": {
            "major": { "type": "integer", "minimum": 1 },
            "minor": { "type": "integer", "minimum": 0 },
            "gitVersion": { "type": "string" }
          }
        },
        "apiGroups": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["name", "versions"],
            "properties": {
              "name": { "type": "string" },
              "versions": { "type": "array", "minItems": 1, "items": { "type": "string" } }
            }
          }
        },
        "platform": { "type": "string", "pattern": "^[a-z0-9.-]+$" }
      }
    }
  }
}
```

</details>

Example:

```json
{
  "key": "margo.org/deployment/kubernetes",
  "properties": {
    "kubernetesVersion": { "major": 1, "minor": 31, "gitVersion": "v1.31.2+k3s1" },
    "apiGroups": [
      { "name": "", "versions": ["v1"] },
      { "name": "apps", "versions": ["v1"] },
      { "name": "batch", "versions": ["v1"] },
      { "name": "networking.k8s.io", "versions": ["v1"] },
      { "name": "policy", "versions": ["v1"] },
      { "name": "storage.k8s.io", "versions": ["v1"] },
      { "name": "node.k8s.io", "versions": ["v1"] },
      { "name": "gateway.networking.k8s.io", "versions": ["v1", "v1beta1"] }
    ],
    "platform": "k3s"
  }
}
```

> **Why structured API groups rather than a flat `"group/version"` string list?** Both are matchable. The structured form lets an application require "group X at any of versions [v1, v1beta1]" with one `itemSelector`, instead of enumerating every `group/version` string. It also keeps the CRD characteristic and the API group characteristic in the same shape.

#### 3.2 Custom resources

| Property | Type | Required? | Description |
|----------|------|-----------|-------------|
| crds | array | Y | CRDs installed on the cluster, from `apiextensions.k8s.io/v1` CustomResourceDefinitions. |
| crds[].group | string | Y | API group of the CRD (e.g., `"cert-manager.io"`). |
| crds[].kind | string | Y | Kind defined by the CRD (e.g., `"Certificate"`). |
| crds[].versions | array of string | Y | **Served** versions, in `.spec.versions` order (e.g., `["v1"]`). |
| crds[].scope | string | N | `"Namespaced"` or `"Cluster"`, from `.spec.scope`. |

<details>
<summary>JSON Schema</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://margo.org/schemas/helm/custom-resources.characteristic.schema.json",
  "title": "KubernetesCustomResourcesCharacteristic",
  "type": "object",
  "additionalProperties": false,
  "required": ["key", "properties"],
  "properties": {
    "key": { "const": "margo.org/kubernetes/custom-resources" },
    "properties": {
      "type": "object",
      "additionalProperties": false,
      "required": ["crds"],
      "properties": {
        "crds": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["group", "kind", "versions"],
            "properties": {
              "group": { "type": "string" },
              "kind": { "type": "string" },
              "versions": { "type": "array", "minItems": 1, "items": { "type": "string" } },
              "scope": { "enum": ["Namespaced", "Cluster"] }
            }
          }
        }
      }
    }
  }
}
```

</details>

Example:

```json
{
  "key": "margo.org/kubernetes/custom-resources",
  "properties": {
    "crds": [
      { "group": "cert-manager.io", "kind": "Certificate", "versions": ["v1"], "scope": "Namespaced" },
      { "group": "nvidia.com", "kind": "ClusterPolicy", "versions": ["v1"], "scope": "Cluster" },
      { "group": "longhorn.io", "kind": "Volume", "versions": ["v1beta2"], "scope": "Namespaced" }
    ]
  }
}
```

This lets an application supplier say "this chart requires cert-manager's `Certificate` at `v1`" without Margo standardizing cert-manager. It is also the reporting mechanism discussed in margo/specification#105 for matching against pre-provisioned operators.

> **Note on size:** This is usually the largest characteristic. On a single-node OpenShift 4.22 cluster it lists more than 200 CRDs, and the full profile is about 60 KB. WFM implementations should expect profiles of this size.

#### 3.3 Resources

All values are aggregated over nodes whose `Ready` condition is `True`, excluding nodes marked unschedulable (`.spec.unschedulable: true`).

| Property | Type | Required? | Description |
|----------|------|-----------|-------------|
| nodeCount | integer | Y | Number of Ready, schedulable nodes. |
| allocatable | ResourceSet | Y | Sum of each node's `.status.allocatable` [[4]]. |
| available | ResourceSet | N | `allocatable` minus the requests of pods on those nodes, per resource, floored at zero. See below. Matching cannot do arithmetic, so this value has to be reported directly. |
| nodes | array of NodeSummary | N | Anonymized per-node summary. RECOMMENDED when nodes are heterogeneous (mixed architectures, accelerators on a subset of nodes) and whenever any node runs a real-time kernel, since `kernel` is only reported here. See [§1](#1-managed-endpoint-model-and-the-scheduler-boundary) rule 5. |

**ResourceSet**

| Property | Type | Required? | Unit | Description |
|----------|------|-----------|------|-------------|
| cpu | number | Y | cores | e.g., `47.5` |
| memory | number | Y | Mi | e.g., `196608` |
| ephemeralStorage | number | N | Gi | Omit if nodes do not report `ephemeral-storage`. |
| extendedResources | array | N | count | Every allocatable resource whose name has a domain prefix other than `kubernetes.io` or a `*.kubernetes.io` subdomain. These are mostly resources exposed by device plugins, including GPUs. |
| extendedResources[].name | string | Y | | Kubernetes extended resource name, `<domain>/<resource>` (e.g., `"nvidia.com/gpu"`, `"example.com/fpga"`). |
| extendedResources[].count | integer | Y | count | |

> Extended resources are an array of `{name, count}` rather than a map keyed by resource name. That keeps them matchable with `ContainsAll` + `itemSelector`, and avoids JSON Pointer escaping of `/` in resource names (`nvidia.com~1gpu`).

Not every extended resource is a device. Platforms also advertise capacity counters and sentinels this way. For example, OpenShift workload partitioning advertises `management.workload.openshift.io/cores` (1000 per core), and the KubeVirt device plugins advertise `devices.kubevirt.io/kvm` with a count of 1000. The agent reports them unchanged. Application descriptions MUST match extended resources by exact name, never by "any extended resource with a count of at least N".

The requests subtracted for `available` are the effective resource requests of all non-terminated pods (phase not `Succeeded`/`Failed`) bound to the counted nodes. "Effective" means the same value the scheduler uses [[19]]: the larger of the summed app container requests and the largest regular init container request, plus pod overhead. Restartable init containers (native sidecars) [[28]] run for the life of the pod, so their requests are added to the app containers. They also count toward any regular init container that starts after them.

> **Why report `available` at all?** Platform components consume a large share of a small cluster. On a single-node OpenShift cluster with 23.5 allocatable cores, the platform's own pods request about 10 of them. A deployment matched against `allocatable` alone would be offered capacity that doesn't exist.
>
> **Why not report the requested total as well?** No application needs to match on it. What an application needs is what's left, and that's `available`. A WFM that wants the requested total can compute it as `allocatable` minus `available`.

**NodeSummary**

Per-node entries deliberately contain no node name, address, label, taint, or condition detail.

| Property | Type | Required? | Description |
|----------|------|-----------|-------------|
| architecture | string | Y | Value of the node's `kubernetes.io/arch` label (`"amd64"`, `"arm64"`, `"arm"`). |
| kernel | object | N | The node's running kernel. |
| kernel.version | string | Y | *Informational.* `.status.nodeInfo.kernelVersion` (e.g., `"5.14.0-570.12.1.el9_6.x86_64+rt"`). |
| kernel.realtime | boolean | Y | `true` if the kernel is built with `PREEMPT_RT`. See below. |
| allocatable | ResourceSet | Y | This node's `.status.allocatable`. |
| available | ResourceSet | N | This node's allocatable minus the requests of pods bound to it. REQUIRED if top-level `available` is reported. |

Soft PLCs and motion control need a real-time (`PREEMPT_RT`) kernel. The Kubernetes API has no field that says whether a node has one. The agent determines `kernel.realtime` as follows:

1. If the node has the Node Feature Discovery [[30]] label `feature.node.kubernetes.io/kernel-config.PREEMPT_RT`, `realtime` is `true` when the label's value is `"true"`, and `false` otherwise.
2. Otherwise, the agent MAY infer it from `kernel.version`. Real-time kernels are recognizable by their release strings: RHEL 9.4 and later end in `+rt`, earlier RHEL and upstream `PREEMPT_RT` kernels contain `.rtNN` or `-rtNN` (e.g., `"6.6.30-rt30"`), and Ubuntu's end in `-realtime`.
3. If neither applies, `realtime` is `false`.

> **Why a derived boolean instead of matching on `kernel.version`?** The matching grammar has no substring or regular expression operator. An application can't say "the version contains `rt`". It can only test a value the agent has already worked out.

<details>
<summary>JSON Schema</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://margo.org/schemas/helm/resources.characteristic.schema.json",
  "title": "KubernetesResourcesCharacteristic",
  "type": "object",
  "additionalProperties": false,
  "required": ["key", "properties"],
  "$defs": {
    "resourceSet": {
      "type": "object",
      "additionalProperties": false,
      "required": ["cpu", "memory"],
      "properties": {
        "cpu": { "type": "number", "minimum": 0 },
        "memory": { "type": "number", "minimum": 0 },
        "ephemeralStorage": { "type": "number", "minimum": 0 },
        "extendedResources": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["name", "count"],
            "properties": {
              "name": { "type": "string", "pattern": "^[A-Za-z0-9.-]+/[A-Za-z0-9._-]+$" },
              "count": { "type": "integer", "minimum": 0 }
            }
          }
        }
      }
    }
  },
  "properties": {
    "key": { "const": "margo.org/kubernetes/resources" },
    "properties": {
      "type": "object",
      "additionalProperties": false,
      "required": ["nodeCount", "allocatable"],
      "properties": {
        "nodeCount": { "type": "integer", "minimum": 0 },
        "allocatable": { "$ref": "#/$defs/resourceSet" },
        "available": { "$ref": "#/$defs/resourceSet" },
        "nodes": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["architecture", "allocatable"],
            "properties": {
              "architecture": { "type": "string" },
              "kernel": {
                "type": "object",
                "additionalProperties": false,
                "required": ["version", "realtime"],
                "properties": {
                  "version": { "type": "string" },
                  "realtime": { "type": "boolean" }
                }
              },
              "allocatable": { "$ref": "#/$defs/resourceSet" },
              "available": { "$ref": "#/$defs/resourceSet" }
            }
          }
        }
      }
    }
  }
}
```

</details>

Example (three nodes, GPUs on one of them, a real-time kernel on another):

```json
{
  "key": "margo.org/kubernetes/resources",
  "properties": {
    "nodeCount": 3,
    "allocatable": {
      "cpu": 47.5, "memory": 190464, "ephemeralStorage": 1400,
      "extendedResources": [ { "name": "nvidia.com/gpu", "count": 4 } ]
    },
    "available": {
      "cpu": 35.25, "memory": 149504, "ephemeralStorage": 1380,
      "extendedResources": [ { "name": "nvidia.com/gpu", "count": 3 } ]
    },
    "nodes": [
      { "architecture": "amd64",
        "kernel": { "version": "5.14.0-570.12.1.el9_6.x86_64", "realtime": false },
        "allocatable": { "cpu": 15.5, "memory": 63488 },
        "available":   { "cpu": 11.0, "memory": 50176 } },
      { "architecture": "amd64",
        "kernel": { "version": "5.14.0-570.12.1.el9_6.x86_64+rt", "realtime": true },
        "allocatable": { "cpu": 16, "memory": 63488 },
        "available":   { "cpu": 12.5, "memory": 49152 } },
      { "architecture": "amd64",
        "kernel": { "version": "5.14.0-570.12.1.el9_6.x86_64", "realtime": false },
        "allocatable": { "cpu": 16, "memory": 63488,
                         "extendedResources": [ { "name": "nvidia.com/gpu", "count": 4 } ] },
        "available":   { "cpu": 11.75, "memory": 50176,
                         "extendedResources": [ { "name": "nvidia.com/gpu", "count": 3 } ] } }
    ]
  }
}
```

In this example a pod needing 3 GPUs is eligible (one node has 3 available). A pod needing 4 GPUs on a single node is not eligible, even though the cluster's allocatable total is 4.

#### 3.4 StorageClasses

| Property | Type | Required? | Description |
|----------|------|-----------|-------------|
| classes | array | Y | From `storage.k8s.io/v1` StorageClass [[7]]. |
| classes[].name | string | Y | `.metadata.name` |
| classes[].provisioner | string | Y | `.provisioner` (e.g., `"driver.longhorn.io"`) |
| classes[].isDefault | boolean | Y | `true` if annotation `storageclass.kubernetes.io/is-default-class` is `"true"` |
| classes[].volumeBindingMode | string | N | `.volumeBindingMode` (`"Immediate"` or `"WaitForFirstConsumer"`) |
| classes[].allowVolumeExpansion | boolean | N | `.allowVolumeExpansion` |

#### 3.5 IngressClasses

| Property | Type | Required? | Description |
|----------|------|-----------|-------------|
| classes | array | Y | From `networking.k8s.io/v1` IngressClass [[8]]. |
| classes[].name | string | Y | `.metadata.name` |
| classes[].controller | string | Y | `.spec.controller` (e.g., `"k8s.io/ingress-nginx"`) |
| classes[].isDefault | boolean | Y | `true` if annotation `ingressclass.kubernetes.io/is-default-class` is `"true"` |

#### 3.6 RuntimeClasses

| Property | Type | Required? | Description |
|----------|------|-----------|-------------|
| classes | array | Y | From `node.k8s.io/v1` RuntimeClass [[9]]. |
| classes[].name | string | Y | `.metadata.name` (e.g., `"kata"`) |
| classes[].handler | string | Y | `.handler` (e.g., `"kata-runtime"`) |
| classes[].handlerAvailable | boolean | N | `true` if at least one Ready, schedulable node lists `handler` in `.status.runtimeHandlers` [[29]]. Omit when no node reports `.status.runtimeHandlers`. |

A RuntimeClass is a name a pod can ask for. It doesn't mean the container runtime on any node has the handler behind it. A pod that names a missing handler fails at start, after matching has already said yes. Two real clusters show how far apart the objects and the runtime can be:

- k3s installs ten RuntimeClasses from a packaged manifest (`crun`, `nvidia`, `spin`, `wasmtime`, and others). On a k3s node whose containerd has only `runc`, every one of them fails at pod start.
- OpenShift creates no RuntimeClass objects at all, while CRI-O serves `crun` and `runc`.

Since Kubernetes 1.30, the kubelet publishes the handlers its container runtime serves in `.status.runtimeHandlers`, when the runtime reports them. `handlerAvailable` uses that. An application that needs a handler SHOULD match on `handlerAvailable` as well as the name. On clusters whose nodes don't report handlers, the property is omitted, so an expression on it doesn't match. An application that would rather run on those clusters than skip them matches on the name alone.

<details>
<summary>JSON Schemas (§3.4–3.6)</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://margo.org/schemas/helm/storage-classes.characteristic.schema.json",
  "title": "KubernetesStorageClassesCharacteristic",
  "type": "object",
  "additionalProperties": false,
  "required": ["key", "properties"],
  "properties": {
    "key": { "const": "margo.org/kubernetes/storage-classes" },
    "properties": {
      "type": "object",
      "additionalProperties": false,
      "required": ["classes"],
      "properties": {
        "classes": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["name", "provisioner", "isDefault"],
            "properties": {
              "name": { "type": "string" },
              "provisioner": { "type": "string" },
              "isDefault": { "type": "boolean" },
              "volumeBindingMode": { "enum": ["Immediate", "WaitForFirstConsumer"] },
              "allowVolumeExpansion": { "type": "boolean" }
            }
          }
        }
      }
    }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://margo.org/schemas/helm/ingress-classes.characteristic.schema.json",
  "title": "KubernetesIngressClassesCharacteristic",
  "type": "object",
  "additionalProperties": false,
  "required": ["key", "properties"],
  "properties": {
    "key": { "const": "margo.org/kubernetes/ingress-classes" },
    "properties": {
      "type": "object",
      "additionalProperties": false,
      "required": ["classes"],
      "properties": {
        "classes": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["name", "controller", "isDefault"],
            "properties": {
              "name": { "type": "string" },
              "controller": { "type": "string" },
              "isDefault": { "type": "boolean" }
            }
          }
        }
      }
    }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://margo.org/schemas/helm/runtime-classes.characteristic.schema.json",
  "title": "KubernetesRuntimeClassesCharacteristic",
  "type": "object",
  "additionalProperties": false,
  "required": ["key", "properties"],
  "properties": {
    "key": { "const": "margo.org/kubernetes/runtime-classes" },
    "properties": {
      "type": "object",
      "additionalProperties": false,
      "required": ["classes"],
      "properties": {
        "classes": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["name", "handler"],
            "properties": {
              "name": { "type": "string" },
              "handler": { "type": "string" },
              "handlerAvailable": { "type": "boolean" }
            }
          }
        }
      }
    }
  }
}
```

</details>

#### 3.7 Install access scope

Enterprise clusters are commonly multi-tenant, and the Margo agent is often restricted to one or more namespaces (see the discussion in margo/specification#105). Charts that create cluster-scoped resources (CRDs, ClusterRoles, webhooks) will fail on such clusters. This characteristic lets an application declare the install rights it needs. A WFM can then avoid offering it to a cluster that can't grant them.

The characteristic describes the identity that applies a deployment's resources to the cluster. When the agent applies charts itself, that identity is the agent. When the agent hands rendering and apply to a local tool, such as an Argo CD application controller, it is that tool's identity, and the agent reports that tool's access instead of its own.

Real clusters don't split cleanly into "cluster-wide" and "namespaced." For example, a cluster-scoped OpenShift GitOps instance can create Namespaces and ClusterRoles but not CRDs. `clusterResources` describes access at that level of detail, while `scope` keeps the common case simple.

The characteristic doesn't list the namespaces the identity can write to. An application can't know a cluster's namespace names ahead of time, so it has nothing to match them against. Choosing the namespace a deployment goes into is the agent's job, not matching's.

| Property | Type | Required? | Description |
|----------|------|-----------|-------------|
| scope | string | Y | `"Cluster"` if the identity can create every resource in the reference set below; `"Namespaced"` otherwise. |
| clusterResources | array | Y | The resources from the reference set that the identity can create. An empty array means none. |
| clusterResources[].group | string | Y | API group. The core group is the empty string `""`. |
| clusterResources[].resource | string | Y | Plural resource name (e.g., `"clusterroles"`). |

Reference set of cluster-scoped resources, each checked with the `create` verb:

| Group | Resource |
|-------|----------|
| `""` | `namespaces` |
| `apiextensions.k8s.io` | `customresourcedefinitions` |
| `rbac.authorization.k8s.io` | `clusterroles` |
| `rbac.authorization.k8s.io` | `clusterrolebindings` |
| `admissionregistration.k8s.io` | `validatingwebhookconfigurations` |
| `admissionregistration.k8s.io` | `mutatingwebhookconfigurations` |

The agent SHOULD determine these values with access reviews [[20]] rather than configuration: `SelfSubjectAccessReview` for its own identity, or `SubjectAccessReview` for the identity it delegates to.

<details>
<summary>JSON Schema</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://margo.org/schemas/helm/access.characteristic.schema.json",
  "title": "KubernetesAccessCharacteristic",
  "type": "object",
  "additionalProperties": false,
  "required": ["key", "properties"],
  "properties": {
    "key": { "const": "margo.org/kubernetes/access" },
    "properties": {
      "type": "object",
      "additionalProperties": false,
      "required": ["scope", "clusterResources"],
      "properties": {
        "scope": { "enum": ["Cluster", "Namespaced"] },
        "clusterResources": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["group", "resource"],
            "properties": {
              "group": { "type": "string" },
              "resource": { "type": "string" }
            }
          }
        }
      }
    }
  }
}
```

</details>

Example, for the OpenShift GitOps instance described above:

```json
{
  "key": "margo.org/kubernetes/access",
  "properties": {
    "scope": "Namespaced",
    "clusterResources": [
      { "group": "", "resource": "namespaces" },
      { "group": "rbac.authorization.k8s.io", "resource": "clusterroles" },
      { "group": "rbac.authorization.k8s.io", "resource": "clusterrolebindings" }
    ]
  }
}
```

---

### 4. Complete device profile example

`PUT /api/v1/profile/{targetName}`

```json
{
  "characteristics": [
    {
      "key": "margo.org/deployment/kubernetes",
      "properties": {
        "kubernetesVersion": { "major": 1, "minor": 31, "gitVersion": "v1.31.2+k3s1" },
        "apiGroups": [
          { "name": "", "versions": ["v1"] },
          { "name": "apps", "versions": ["v1"] },
          { "name": "batch", "versions": ["v1"] },
          { "name": "networking.k8s.io", "versions": ["v1"] },
          { "name": "policy", "versions": ["v1"] },
          { "name": "storage.k8s.io", "versions": ["v1"] },
          { "name": "gateway.networking.k8s.io", "versions": ["v1", "v1beta1"] }
        ],
        "platform": "k3s"
      }
    },
    {
      "key": "margo.org/kubernetes/custom-resources",
      "properties": {
        "crds": [
          { "group": "cert-manager.io", "kind": "Certificate", "versions": ["v1"], "scope": "Namespaced" },
          { "group": "nvidia.com", "kind": "ClusterPolicy", "versions": ["v1"], "scope": "Cluster" }
        ]
      }
    },
    {
      "key": "margo.org/kubernetes/resources",
      "properties": {
        "nodeCount": 3,
        "allocatable": { "cpu": 47.5, "memory": 190464, "ephemeralStorage": 1400,
                         "extendedResources": [ { "name": "nvidia.com/gpu", "count": 4 } ] },
        "available":   { "cpu": 35.25, "memory": 149504, "ephemeralStorage": 1380,
                         "extendedResources": [ { "name": "nvidia.com/gpu", "count": 3 } ] }
      }
    },
    {
      "key": "margo.org/kubernetes/storage-classes",
      "properties": {
        "classes": [
          { "name": "local-path", "provisioner": "rancher.io/local-path", "isDefault": true,
            "volumeBindingMode": "WaitForFirstConsumer" },
          { "name": "longhorn", "provisioner": "driver.longhorn.io", "isDefault": false,
            "allowVolumeExpansion": true }
        ]
      }
    },
    {
      "key": "margo.org/kubernetes/ingress-classes",
      "properties": {
        "classes": [ { "name": "traefik", "controller": "traefik.io/ingress-controller", "isDefault": true } ]
      }
    },
    {
      "key": "margo.org/kubernetes/runtime-classes",
      "properties": { "classes": [] }
    },
    {
      "key": "margo.org/kubernetes/access",
      "properties": { "scope": "Namespaced", "clusterResources": [] }
    }
  ]
}
```

Here `runtime-classes` is reported with an empty array: the agent checked and the cluster has none. Omitting it would mean "unknown".

---

### 5. Matching examples

Application descriptions use the approved `placementConstraints` / `matchExpressions` grammar. `property` is an RFC 6901 JSON Pointer relative to the characteristic's `properties` object.

```yaml
deploymentProfiles:
  - key: margo.org/deployment/kubernetes        # placeholder, see §Overview
    id: com-northstarida-vision-helm
    description: GPU inference service, needs Gateway API, cert-manager, and expandable storage.
    components:
      - name: vision-inference
        properties:
          repository: oci://northstarida.azurecr.io/charts/vision-inference
          revision: 2.1.0
    placementConstraints:
      - matchExpressions:
          # Kubernetes 1.29 or newer
          - key: margo.org/deployment/kubernetes
            property: /kubernetesVersion/minor
            operator: GtEq
            values: [29]
          # Gateway API at v1
          - key: margo.org/deployment/kubernetes
            property: /apiGroups
            operator: ContainsAll
            itemSelector:
              matchExpressions:
                - property: /name
                  operator: In
                  values: ["gateway.networking.k8s.io"]
                - property: /versions
                  operator: In
                  values: ["v1"]
          # cert-manager Certificate at v1
          - key: margo.org/kubernetes/custom-resources
            property: /crds
            operator: ContainsAll
            itemSelector:
              matchExpressions:
                - property: /group
                  operator: In
                  values: ["cert-manager.io"]
                - property: /kind
                  operator: In
                  values: ["Certificate"]
                - property: /versions
                  operator: In
                  values: ["v1"]
          # At least 4 cores and 8 GiB currently available
          - key: margo.org/kubernetes/resources
            property: /available/cpu
            operator: GtEq
            values: [4]
          - key: margo.org/kubernetes/resources
            property: /available/memory
            operator: GtEq
            values: [8192]
          # Some single node can fit a pod needing 1 GPU
          - key: margo.org/kubernetes/resources
            property: /nodes
            operator: ContainsAny
            itemSelector:
              matchExpressions:
                - property: /available/extendedResources
                  operator: ContainsAll
                  itemSelector:
                    matchExpressions:
                      - property: /name
                        operator: In
                        values: ["nvidia.com/gpu"]
                      - property: /count
                        operator: GtEq
                        values: [1]
          # A StorageClass that supports volume expansion
          - key: margo.org/kubernetes/storage-classes
            property: /classes
            operator: ContainsAny
            itemSelector:
              matchExpressions:
                - property: /allowVolumeExpansion
                  operator: In
                  values: [true]
```

> **Note on array operators:** The matching grammar tests arrays in two ways. `In` tests an array of scalars. It is true when any element equals one of `values`, so `/versions In ["v1"]` means "v1 is served". `ContainsAll` and `ContainsAny` test arrays of objects and require an `itemSelector`. Both are true when at least one element matches; they differ in what "matches" means. Under `ContainsAll` the element must satisfy every item expression (AND), and under `ContainsAny` it must satisfy one (OR). A match on several properties of the same element, such as a GPU's name and its count, must use `ContainsAll`. With `ContainsAny`, a node with any extended resource at a count of 1 would match the GPU expression above.

An application that needs real redundancy (replicas on separate nodes) can add:

```yaml
          - key: margo.org/kubernetes/resources
            property: /nodeCount
            operator: GtEq
            values: [2]
```

The spreading itself is expressed in the chart with `topologySpreadConstraints` and a PodDisruptionBudget, and enforced by the Kubernetes scheduler. Margo only confirms the cluster has enough nodes for that to be possible.

An application whose chart installs CRDs adds:

```yaml
          - key: margo.org/kubernetes/access
            property: /clusterResources
            operator: ContainsAll
            itemSelector:
              matchExpressions:
                - property: /group
                  operator: In
                  values: ["apiextensions.k8s.io"]
                - property: /resource
                  operator: In
                  values: ["customresourcedefinitions"]
```

A chart that only creates ClusterRoles matches on `clusterroles` the same way. It still runs on a cluster whose `scope` is `"Namespaced"`, such as the OpenShift GitOps example in [§3.7](#37-install-access-scope). Matching `/scope In ["Cluster"]` remains the simplest form, and the strictest.

A soft PLC that needs a real-time kernel on some node adds:

```yaml
          - key: margo.org/kubernetes/resources
            property: /nodes
            operator: ContainsAll
            itemSelector:
              matchExpressions:
                - property: /kernel/realtime
                  operator: In
                  values: [true]
```

This confirms that a real-time node exists. On a cluster where only some nodes are real-time, the chart still has to steer its pod there, for example with node affinity on the Node Feature Discovery `PREEMPT_RT` label. Margo doesn't place the pod ([§1](#1-managed-endpoint-model-and-the-scheduler-boundary)).

An application that runs its pods under Kata Containers adds:

```yaml
          - key: margo.org/kubernetes/runtime-classes
            property: /classes
            operator: ContainsAll
            itemSelector:
              matchExpressions:
                - property: /handler
                  operator: In
                  values: ["kata"]
                - property: /handlerAvailable
                  operator: In
                  values: [true]
```

An application whose chart creates Ingress objects with ingress-nginx annotations needs that controller. Ingress annotations are specific to each controller, and another controller ignores them:

```yaml
          - key: margo.org/kubernetes/ingress-classes
            property: /classes
            operator: ContainsAll
            itemSelector:
              matchExpressions:
                - property: /controller
                  operator: In
                  values: ["k8s.io/ingress-nginx"]
```

An application whose chart creates an Ingress without `ingressClassName` needs a default IngressClass, or no controller serves it. A chart that creates PersistentVolumeClaims without `storageClassName` needs a default StorageClass in the same way:

```yaml
          - key: margo.org/kubernetes/ingress-classes
            property: /classes
            operator: ContainsAll
            itemSelector:
              matchExpressions:
                - property: /isDefault
                  operator: In
                  values: [true]
          - key: margo.org/kubernetes/storage-classes
            property: /classes
            operator: ContainsAll
            itemSelector:
              matchExpressions:
                - property: /isDefault
                  operator: In
                  values: [true]
```

---

### 6. Recommended Dynamic WFM mappings

The schema-agnostic matching SUP selected Option 1, Dynamic WFM mappings, for well-known values a WFM may need to interpret. Core defines the vocabulary. This SUP does not. When Core defines vocabulary items for CPU, memory, and storage, a Helm-conformant agent SHOULD publish mappings that point at the cluster resources characteristic, via `PUT /api/v1/profile/mapping/{targetName}`.

The following example assumes Core vocabulary names of `cpuCores`, `memory`, and `storage`. The final names, types, and units come from Core.

```json
{
  "cpuCores": {
    "key": "margo.org/kubernetes/resources",
    "property": "$.allocatable.cpu",
    "type": "decimal"
  },
  "memory": {
    "key": "margo.org/kubernetes/resources",
    "property": "$.allocatable.memory",
    "type": "decimal",
    "unit": "Mi"
  },
  "storage": {
    "key": "margo.org/kubernetes/resources",
    "property": "$.allocatable.ephemeralStorage",
    "type": "decimal",
    "unit": "Gi"
  }
}
```

If Core later defines separate vocabulary for currently available capacity, those items SHOULD map to `$.available.*`. Because units are fixed by [§2](#2-conventions-used-by-these-characteristics), no conversion is ever required between the characteristic and the mapping.

---

### 7. Margo agent behavior on Kubernetes clusters

The Margo agent (WFM client) on a cluster:

1. MUST derive every characteristic from the Kubernetes API at runtime, not from static configuration:

   | Characteristic | Source |
   |----------------|--------|
   | deployment | `/version`, `/api`, `/apis` |
   | custom-resources | `apiextensions.k8s.io/v1` CustomResourceDefinitions |
   | resources | `v1` Nodes (`.status.allocatable`, `.status.conditions`, `.spec.unschedulable`, `.status.nodeInfo.kernelVersion`, `kubernetes.io/arch` and `feature.node.kubernetes.io/kernel-config.PREEMPT_RT` labels), and `v1` Pods (`.spec.containers[].resources.requests`, `.spec.initContainers`, `.spec.overhead`, `.spec.nodeName`, `.status.phase`) for `available` |
   | storage-classes | `storage.k8s.io/v1` StorageClasses |
   | ingress-classes | `networking.k8s.io/v1` IngressClasses |
   | runtime-classes | `node.k8s.io/v1` RuntimeClasses, and `v1` Nodes (`.status.runtimeHandlers`) for `handlerAvailable` |
   | access | `authorization.k8s.io/v1` SelfSubjectAccessReview for the agent's own identity, or SubjectAccessReview for a delegated identity (e.g., a local Argo CD application controller) |

2. MUST submit the full profile with `PUT /api/v1/profile/{targetName}` (full replace, per the schema-agnostic matching SUP) on startup and whenever a reported value changes.
3. SHOULD rate-limit updates (RECOMMENDED: no more than once per 60 seconds), and MAY apply a change threshold to `available` to avoid continuous churn on busy clusters. `available` moves every time a pod starts or stops, so without a threshold a busy cluster resends its full profile every minute.
   - RECOMMENDED threshold: a relative change of more than 10% in available CPU or memory.
   - Changes to API groups, CRDs, classes, node count, or `allocatable` SHOULD NOT be suppressed by a threshold.
   - An agent that applies a threshold SHOULD still send the full profile at least every 10 minutes, so the WFM's copy of `available` never drifts far.
4. MUST NOT report any information prohibited by [§1](#1-managed-endpoint-model-and-the-scheduler-boundary) rule 2.
5. MUST NOT require `cluster-admin`. It needs:
   - read access (`get`/`list`/`watch`) to the cluster-scoped resources above: Nodes, StorageClasses, IngressClasses, RuntimeClasses, CustomResourceDefinitions. A read-only ClusterRole is sufficient.
   - `list`/`watch` on Pods cluster-wide, **only** if it reports `available`
   - `create` on `subjectaccessreviews`, **only** if it delegates applying to another identity and reports that identity's access ([§3.7](#37-install-access-scope))
   - write access only within its designated namespace(s), unless the cluster provider grants cluster-scoped access. When the agent delegates applying, the delegate holds the write access instead.

   If any read permission is missing, the agent MUST omit the affected characteristic or property ([§2](#2-conventions-used-by-these-characteristics), Omission) rather than fail.

---

### 8. Helm deployment-specific device parameters

Per the schema-agnostic matching SUP §11, device-specific parameters are resolved on the device and not sent to the WFM by Core. The Helm deployment specification SHOULD define the following cluster-resolved parameters. The agent resolves them at deployment time from the cluster's own API objects:

| Parameter | Resolution |
|-----------|------------|
| `margo.cluster.storageClass` | Name of the StorageClass annotated `storageclass.kubernetes.io/is-default-class: "true"`, unless overridden by the cluster provider |
| `margo.cluster.ingressClass` | Name of the IngressClass annotated `ingressclass.kubernetes.io/is-default-class: "true"`, unless overridden by the cluster provider |
| `margo.cluster.hostname` | Provider-configured cluster FQDN for ingress/certificate DNS names |

The Helm deployment specification MAY also publish these parameters as optional information, for WFMs that choose to couple to the Helm specification.

---

### 9. Cluster requirements for the Helm deployment specification

These requirements replace the former "Cluster Leader" / "Cluster Worker" device requirements:

1. **Kubernetes API conformance.** The cluster MUST expose a Kubernetes API conformant with a Certified Kubernetes distribution [[17]]. Margo does not specify node roles, control-plane layout, or which node runs which component.
2. **Margo agent.** A Margo agent MUST run in the cluster with the permissions in [§7](#7-margo-agent-behavior-on-kubernetes-clusters). Where it runs is up to the cluster provider and the Kubernetes scheduler.
3. **Observability coverage.** Telemetry for all Ready nodes and all Margo-deployed workloads in the cluster MUST be collected and exported per the Core OpenTelemetry requirements. This is a coverage requirement. The collector deployment topology is up to the cluster provider. The RECOMMENDED pattern follows upstream OpenTelemetry guidance [[21]]: a per-node DaemonSet collector, because node-local container logs and kubelet/host metrics cannot be collected from another node, plus a single-replica Deployment collector for cluster-level metrics and events.
4. **Version skew.** The cluster MUST operate within the upstream Kubernetes version skew policy [[22]] (e.g., kubelets no newer than the API server, and no more than three minor versions older). Skew is intended for rolling upgrades, not as a steady state. For matching, the only version Margo considers is the API server version reported in [§3.1](#31-deployment-characteristic).
5. **Single accountable provider.** One cluster provider is accountable for the cluster's Margo conformance, regardless of the hardware vendors of the underlying nodes. *(Open question for margo/specification#213: confirm whether "vendor-homogeneous clusters" was intended to mean this, or something stricter.)*

---

### 10. Chart authoring guidance (non-normative)

The Helm deployment specification SHOULD point chart authors at existing upstream guidance rather than defining its own:

- Helm Chart Best Practices [[23]], including the guidance on CRDs [[24]]
- Pod Topology Spread Constraints [[25]] for spreading replicas across nodes or zones
- Disruptions and PodDisruptionBudgets [[26]] for keeping replicas available during node maintenance
- Resource requests and limits [[19]]. Charts SHOULD set requests, because `available` and the scheduler both depend on them
- Kubernetes configuration best practices [[27]]

Charts SHOULD express placement and spread intent with these native primitives. They SHOULD NOT depend on specific node names or provider-specific node labels, since Margo does not report those.

---

### 11. Placement in the Helm deployment specification

| Content | Helm deployment specification section |
|---------|---------------------------------------|
| §1 Managed endpoint model | Overview / scope |
| §2–3 Characteristic conventions and definitions, with JSON Schemas | Schema-agnostic Helm device definition |
| §4–5 Examples | Schema-agnostic Helm device definition (examples) |
| §6 Recommended mappings | Schema-agnostic Helm device definition |
| §7 Agent behavior | Device requirements |
| §8 Device-specific parameters | Parameters |
| §9 Cluster requirements | Device requirements |
| §10 Chart guidance | Application/chart authoring guidance (non-normative) |
| §12 Open questions | Resolved before approval; not carried into the specification |

The JSON Schemas SHOULD be published with the Helm deployment specification, and conformance tests SHOULD validate agent-reported characteristics against them.

This content is layered on top of the relocated Helm specification produced by margo/specification#221. It is not part of #221's no-new-functionality relocation.

---

### 12. Open questions

These came out of running an implementation of this SUP against single-node OpenShift and k3s clusters. Each needs a decision before this SUP is approved.

1. **LoadBalancer Services.** Some applications need a `LoadBalancer` Service that actually gets an address, such as an OPC UA server that has to be reachable from the plant network. Nothing here can say that. A profile can show MetalLB's CRDs, but not whether an address pool is configured. k3s's ServiceLB serves `LoadBalancer` Services without any CRD at all. The options:
   - Add a property, such as `loadBalancer: true`, that the agent sets when it finds a working implementation. That's hard to define across implementations.
   - Report configured address pools for known implementations. That couples the SUP to specific projects.
   - Leave it to applications to match on an implementation's CRDs, and accept that this is presence, not health ([§2](#2-conventions-used-by-these-characteristics)).
2. **StorageClass health.** A default StorageClass can exist while its provisioner can't provision. On three single-node clusters, the default class's storage operator had failed for lack of a usable disk, and PersistentVolumeClaims sat Pending for 7 days. A matcher would have called each of them eligible. This SUP currently accepts that as a snapshot limitation ([§2](#2-conventions-used-by-these-characteristics), "Presence is not health"). The alternative is for the agent to omit classes whose provisioner isn't healthy, but Kubernetes has no generic signal for provisioner health, unlike `.status.runtimeHandlers` for runtime classes.
3. **The cost of `available`.** Computing it takes a cluster-wide list or watch on Pods ([§7](#7-margo-agent-behavior-on-kubernetes-clusters)). Its cost on large or busy clusters hasn't been measured yet. Neither has whether the 60-second rate limit and 10% threshold in §7 rule 3 are the right defaults. Both should be measured before approval.

## Breaking changes

- **None for the WFM.** Every characteristic here travels through the Core profile endpoint and is matched by the Core grammar. A passthrough WFM needs no changes, which satisfies the deployment specification separation SUP.
- **Helm-conformant device agents** must report these characteristics. Today's Kubernetes devices already have to migrate from the device capabilities document to the device profile under the schema-agnostic matching SUP. This SUP defines what they report after that migration.
- **The former Cluster Leader / Cluster Worker device requirements** are replaced by [§9](#9-cluster-requirements-for-the-helm-deployment-specification).
- **Application descriptions** that matched on the old capabilities fields are already broken by the schema-agnostic matching SUP. This SUP provides the Kubernetes characteristics to match against instead.

## Alternatives considered

### Report clusters only with the suggested common characteristics

Use only `margo.org/resource/cpu`, `margo.org/peripherals/gpu`, and so on, as suggested in the schema-agnostic matching SUP.

**Not chosen because** those characteristics are shaped like a single physical machine: a list of CPUs with core counts, a list of GPUs. They cannot express allocatable vs. available capacity, per-node fit, API surface, CRDs, or storage/ingress/runtime classes. They are also being removed from Core, and characteristics now live in each deployment technology specification. Margo may define common characteristics later. Until then, describing a cluster in the terms Kubernetes itself uses fits the deployment technology better than a machine-shaped description shared across technologies.

### Report per-node characteristics so the WFM can choose nodes

Report full node details (names, labels, taints, roles) so the WFM or application description can target specific nodes.

**Rejected because** it turns the WFM into a second scheduler that competes with the Kubernetes scheduler using stale data. It also leaks cluster internals across the Margo interface, and brings back the node-role model removed by the roles-to-capabilities SUP. Placement intent belongs in the chart, using native primitives.

### Model each Kubernetes node as a separate Margo device

**Rejected because** workloads are submitted to the cluster's API server, not to nodes. This is the same scheduler conflict as above.

### Forward raw Kubernetes discovery and node objects

Send `/apis` responses, node objects, and so on to the WFM verbatim.

**Rejected because** it couples application descriptions to Kubernetes API object shapes and their churn, leaks node-level detail, and has no fixed units. The characteristics here are a stable, versioned-by-key projection of that data.

### A single combined "cluster" characteristic

Put everything under one key.

**Not chosen because** under the schema-agnostic matching evolution rules, any destructive change would force a new key for the entire cluster description. Separate keys limit the blast radius of future changes.

## References

[sam]: https://github.com/margo/specification-enhancements/blob/main/proposals/schema-agnostic-matching.md
[dss]: https://github.com/margo/specification-enhancements/blob/main/proposals/deployment-specification-separation.md

### Margo

| Ref | Document |
|-----|----------|
| [sam] | [Replace device capabilities with schema-agnostic device profile and characteristics](https://github.com/margo/specification-enhancements/blob/main/proposals/schema-agnostic-matching.md) (approved) |
| [dss] | [Separate Margo Core from deployment specifications](https://github.com/margo/specification-enhancements/blob/main/proposals/deployment-specification-separation.md) (approved) |
| [2] | [Gateway SUP](https://github.com/margo/specification-enhancements/blob/main/completed/gateway.md): historical `roles` field ("Standalone Cluster", "Cluster Leader") |
| [3] | [MIAF multi-holder identities and cluster topology](https://github.com/margo/specification-enhancements/blob/main/completed/miaf-pr3-inputs/miaf-multi-holder-identities-and-cluster-topology.md) |
| [11] | [Device requirements](https://github.com/margo/specification/blob/main/system-design/specification/margo-devices/device-requirements.md): Helm-enabled device requirements and the `.Capabilities.APIVersions.Has` note |
| | [margo/specification#213](https://github.com/margo/specification/issues/213), [#221](https://github.com/margo/specification/issues/221), [#105](https://github.com/margo/specification/issues/105) |

### Kubernetes

| Ref | Resource |
|-----|----------|
| [4] | [Node `.status.allocatable`](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/node-v1/#NodeStatus) |
| [5] | [API discovery](https://kubernetes.io/docs/reference/using-api/api-concepts/#api-discovery) |
| [6] | [CustomResourceDefinition](https://kubernetes.io/docs/reference/kubernetes-api/extend-resources/custom-resource-definition-v1/) |
| [7] | [StorageClass](https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/storage-class-v1/) |
| [8] | [IngressClass](https://kubernetes.io/docs/reference/kubernetes-api/service-resources/ingress-class-v1/) |
| [9] | [RuntimeClass](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/runtime-class-v1/) |
| [10] | [ResourceQuota](https://kubernetes.io/docs/concepts/policy/resource-quotas/) |
| [17] | [CNCF Certified Kubernetes](https://www.cncf.io/training/certification/software-conformance/) |
| [18] | [Kubernetes scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/) |
| [19] | [Resource management for pods and containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| [20] | [Authorization: checking API access](https://kubernetes.io/docs/reference/access-authn-authz/authorization/#checking-api-access) |
| [22] | [Version skew policy](https://kubernetes.io/releases/version-skew-policy/) |
| [25] | [Pod topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) |
| [26] | [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) / [Configure a PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) |
| [27] | [Configuration best practices](https://kubernetes.io/docs/concepts/configuration/overview/) |
| [28] | [Sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) |
| [29] | [Node `.status.runtimeHandlers`](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/node-v1/#NodeStatus) |
| [30] | [Node Feature Discovery: feature labels](https://kubernetes-sigs.github.io/node-feature-discovery/stable/usage/features.html) |

### Helm and OpenTelemetry

| Ref | Resource |
|-----|----------|
| [21] | [OpenTelemetry: Kubernetes getting started](https://opentelemetry.io/docs/platforms/kubernetes/getting-started/) / [Important components for Kubernetes](https://opentelemetry.io/docs/platforms/kubernetes/collector/components/) |
| [23] | [Helm Chart Best Practices](https://helm.sh/docs/chart_best_practices/) |
| [24] | [Helm: Custom Resource Definitions](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/) |

## Rejection reason
