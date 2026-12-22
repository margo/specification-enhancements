# Device-specific Parameter Values: Implementation Plan

## Introduction

The original [Specification Update Proposal](./device-specific-parameter-values.md) was accepted by official vote before the specification was split into the core and deployment technology specifications and before `DeviceCapabilitiesManifest` was removed. This implementation plan explains how to navigate the implementation of the accepted SUP under those changed conditions.

The plan preserves the SUP's objective while proposing adaptations to the current Profile, Desired State, and Helm and Compose deployment specifications. 

## Owner
Arne Broering, Siemens AG

## How to implement the SUP 
The SUP adds an optional `valueFrom` field to an Application Description `Parameter`, allowing a parameter to be resolved from the workload target selected for deployment. For GA1, the only standard source is the workload target's local install context. The WFM passes the resolution request to the workload fleet management client (WFMC), which resolves it locally before invoking the deployment provider.

The existing `value` field remains the static default and fallback. A user-provided value takes precedence; otherwise, the device value is used, then the static default if the device key is missing. If the key is missing and no fallback is defined, the parameter is omitted when optional and deployment fails when required. An invalid device value is an error, not a missing value, and causes deployment to fail even if a fallback is defined. The source reference is carried in Desired State, but device context values are not added to the placement profile.

The current core specification reports workload target characteristics through Profiles and uses them for workload placement. Profiles are deliberately not a general-purpose channel for application configuration: WFM implementations are not required to understand characteristic schemas. Device-specific install values therefore need a separate, local resolution path rather than being added to profile characteristics.


## Technical Implementation Clarifications

### Adding a new optional `valueFrom` field to Application Description Parameter

The current `Parameter` has `name`, `value` (a default value), and `targets` ([core schema](https://github.com/margo/specification/blob/main/src/specification/applications/application-description.linkml.yaml)). Add the following optional source field:

```yaml
valueFrom:
  device:
    key: margo.cluster.hostname
    required: true # optional; defaults to true
```

**Normative semantics**

* `valueFrom` is optional and identifies a value source to resolve for this parameter. For GA1, `device` is the only standardized source.
* `valueFrom.device.key` is required and identifies a key in the selected workload target's local install context.
* `valueFrom.device.required` is optional and defaults to `true`. It indicates whether deployment must fail when neither the source nor a fallback value can supply the parameter.
* Resolution happens for the exact workload target selected for deployment, after placement. A gateway MUST NOT resolve a child target's value from an aggregate or a different target's context.
* When a user-provided value exists, the WFM MUST use it and MUST NOT send a device resolution request for that parameter. Otherwise, when `valueFrom.device` is present, the WFMC MUST try the selected target's local context. A successfully resolved device value takes precedence over `value`.
* `value` remains the static fallback: use it if the device key is missing. If the key is missing and no `value` is defined, the WFMC MUST fail deployment when `required` is true; when false, it MUST omit the parameter.
* An omitted parameter MUST NOT be serialized as `null` or a data-type-specific empty value. An empty string returned by a source is a concrete value, not an absent value. The current `allowEmpty` attribute continues to control user-input validation; it MUST NOT cause a missing source value to be serialized as an empty value.
* Resolved values MUST conform to the device-source contract, including the type defined for the key, before being passed to Helm or Compose. If a provider returns an invalid value or an unexpected type, the WFMC MUST report a deployment failure rather than use the fallback or omit the parameter, regardless of `required`.
* Application Description configuration schemas and their validation rules are intended for UI generation and human input validation. The WFMC MUST NOT apply those rules to device-supplied values, and the WFM MUST NOT copy them into Desired State for that purpose. This also applies when no configuration schema is associated with a device-sourced parameter.

This intentionally amends the current WFM rule that uses a static default when no user value is supplied: for a parameter with `valueFrom`, the device value is preferred over that default. Parameters without `valueFrom` retain the existing user-value-then-default behavior.

Parameters that are expected to be supplied by the device are added to the `parameters` element of the **ApplicationDescription** with the `valueFrom` indicator specified as `device` as shown below:

```yaml
kind: ApplicationDescription
...
parameters:
  ingressHost:
    name: ingressHost
    # PROPOSED EXTENSION: tells Margo that the device supplies this value
    valueFrom:
      device:
        key: margo.cluster.hostname
        required: true
    targets:
      # Helm values.yaml target(s)
      - pointer: ingress.host
        components:
          - fi-web-helm
      - pointer: certificate.dnsNames[0]
        components:
          - fi-web-helm
      # Compose env var target(s)
      - pointer: APP_HOSTNAME
        components:
          - fi-web-compose
```


### Passing resolution requests through Desired State

The core Desired State schema currently models `spec.parameters` as resolved values. Extend its `Parameter` model to also carry a resolution request to the WFMC:

```yaml
spec:
  parameters:
    ingressHost:
      name: ingressHost
      valueFrom:
        device:
          key: margo.cluster.hostname
          required: true
      value: edge01.plant-a.example.com
      targets:
        - pointer: ingress.host
          components: [fi-web-helm]
```

In Desired State, `value` MAY be absent only when `valueFrom` is present. The WFM MUST send a user-provided value as a concrete `value` without `valueFrom`; otherwise, for a parameter with `valueFrom`, it MUST send the source reference and any static fallback. The WFMC resolves the request, then passes only concrete values to the deployment provider. The Desired State contract MUST require at least one of `value` or `valueFrom`, and MUST retain the existing rule that clients do not carry forward values from previous deployments for omitted targets. If an optional device key is missing and has no fallback, the WFMC MUST omit that parameter and MUST NOT reuse a value from a previous deployment.

### Workload target local install context

The current specification has no `DeviceCapabilitiesManifest`; workload targets report placement characteristics through the Profile API. We cannot add install-time values to Profile characteristics, which are intentionally opaque to WFM implementations and intended for placement. Profiles remain placement data and do not transport install context. 

Instead, we define a standardized local install-context provider contract for each workload target, as a WFMC requirement in the core device requirements. The WFMC MUST be able to resolve a namespaced key against the selected target's local context. The contract defines the expected type of each standardized key; for example, `margo.cluster.hostname` supplies a string. A missing key follows the fallback and `required` rules above. An invalid value or unexpected type MUST cause a clearly reported deployment failure, even when a fallback exists or the source is optional. Application Description UI validation rules are not applied to device-supplied values.

The context is local to the workload target and is not reported to the WFM. Only explicitly exposed, non-secret configuration values are in scope; secret and credential references require a separate mechanism. Each resolution request is evaluated for every install or update; a context change alone does not redeploy an existing application. The WFMC MUST avoid logging resolved values.

Example local context maintained locally by the WFMC:

```yaml
installContext:
  margo.cluster.hostname:
    type: string
    value: edge01.plant-a.example.com
    description: Hostname used for externally reachable application URLs.
  margo.cluster.ingressClass:
    type: string
    value: nginx
    description: Recommended ingress class for this workload target.
```

### Deployment-technology Markdown changes

The core specification defines the `valueFrom` schema, precedence, failure/omission behavior, and local provider contract. This SUP updates the deployment-technology specifications to document how each deployment provider applies the resolved values.

#### Compose deployment specification

##### Application Description supplemental material

In [`specification/applications/application-description.md`](https://github.com/margo/deployment-specification-compose/blob/main/specification/applications/application-description.md), this SUP retains the existing `parameter.targets[].pointer` rule and adds the following under **Application Description Property Handling**:

> Before invoking the Compose deployment provider for an installation or update, the WFMC MUST resolve each parameter's device-sourced parameters according to the core Application Description and Desired State specifications. For each resolved parameter, the WFMC MUST supply its concrete value using the environment-variable name in the target `pointer`, for the specified component. The WFMC MUST NOT supply a `valueFrom` reference itself as an environment-variable value.
>
> When an optional device key is missing and has no fallback, the WFMC MUST NOT inject that parameter or reuse its previous value. When a required device key is missing and has no fallback, or when the source returns an invalid value or an unexpected type, the WFMC MUST report the deployment as failed before invoking Compose. An explicitly resolved empty value is not a missing value.

This SUP adds a device-sourced parameter to the existing **Example Application Description**, using its existing Compose component name:

```yaml
parameters:
  appHostname:
    valueFrom:
      device:
        key: margo.cluster.hostname
        required: false
    targets:
      - pointer: APP_HOSTNAME
        components: ["digitron-orchestrator-docker"]
```

This SUP adds an example after the Application Description showing how the Compose file can consume the parameter:

```yaml
services:
  app:
    image: example.com/digitron-orchestrator:1.0.0
    environment:
      APP_HOSTNAME: ${APP_HOSTNAME-localhost}
```

If the target resolves `margo.cluster.hostname` to `edge01.plant-a.example.com`, an implementation could supply `APP_HOSTNAME=edge01.plant-a.example.com` through an environment file; this is an example, not a required implementation method. If the optional key is missing, the WFMC does not supply `APP_HOSTNAME` and the Compose expression uses `localhost`. The `-` form preserves an explicitly supplied empty string; `:-` would also replace it.

The supplemental material also explains that omitting a variable from an environment file alone does not ensure it is absent from Compose's interpolation environment: inherited variables or other environment files may still supply it. The implementation must prevent stale or unrelated values from being substituted for an omitted parameter. If an application references an optional parameter, its Compose file MUST define the intended behavior for an unset variable. Without a default, Compose may substitute an empty string; applications that cannot tolerate this should use a required parameter instead.

##### Workload target requirements supplemental material

In [`specification/margo-workload-targets/workload-target-requirements.md`](https://github.com/margo/deployment-specification-compose/blob/main/specification/margo-workload-targets/workload-target-requirements.md), this SUP adds a section after the component list, linking to the proposed core local install-context requirements:

> **Device-sourced application parameters**
>
> A workload target supporting device-sourced application parameters MUST make the selected target's local install context available to its WFMC as specified in the core workload target requirements. Before starting or updating a Compose component, the WFMC MUST resolve and validate its applicable device-sourced parameters according to the core specification. It MUST NOT log their resolved values.

The core specification determines whether support is mandatory and defines precedence, validation, and error reporting; the supplemental text does not introduce a separate Compose-specific resolution contract.

##### Compose Profile Characteristics

No change to [`specification/margo-management-interface/compose-profile-characteristics.md`](https://github.com/margo/deployment-specification-compose/blob/main/specification/margo-management-interface/compose-profile-characteristics.md) is proposed for this local-resolution design. In particular, this SUP does not add `installContext` to a Profile characteristic: Profile reporting and placement remain unchanged.

#### Helm deployment specification

##### Application Description supplemental material

In [`specification/applications/application-description.md`](https://github.com/margo/deployment-specification-helm/blob/main/specification/applications/application-description.md), this SUP retains the existing dot-notation pointer rule and adds the following under **Application Description Property Handling**:

> Before deploying a Helm component, the WFMC MUST resolve each parameter's device-sourced parameters according to the core Application Description and Desired State specifications. For each resolved parameter, the WFMC MUST supply the concrete value to the specified chart using the target `pointer` as the Helm values path. The WFMC MUST NOT pass a `valueFrom` reference itself as a chart value.
>
> When an optional device key is missing and has no fallback, the WFMC MUST NOT supply an override for that parameter or reuse a previous deployment's value; the packaged chart value applies. When a required device key is missing and has no fallback, or when the source returns an invalid value or an unexpected type, the WFMC MUST report the deployment as failed before deploying the chart. An explicitly resolved empty value is not a missing value.

This SUP adds a device-sourced parameter to the existing **Example Application Description**, using its existing Helm component name:

```yaml
parameters:
  storageClass:
    valueFrom:
      device:
        key: margo.cluster.storageClass
        required: false
    targets:
      - pointer: persistence.storageClassName
        components: ["digitron-orchestrator"]
```

This SUP adds an accompanying example showing the chart's packaged `values.yaml`:

```yaml
persistence:
  storageClassName: standard
```

If the target resolves the key to `edge-fast-local`, the WFMC supplies `persistence.storageClassName: edge-fast-local` as an override. If the optional key is missing and has no fallback, it supplies no override for that path, so `standard` applies. The implementation must ensure an upgrade does not retain a previous override for the omitted path. The example does not require `helm install`, `--set`, or a particular chart-rendering method.

##### Workload target requirements supplemental material

In [`specification/margo-workload-targets/workload-target-requirements.md`](https://github.com/margo/deployment-specification-helm/blob/main/specification/margo-workload-targets/workload-target-requirements.md), this SUP adds a section after **Helm deployment approaches**, linking to the proposed core local install-context requirements:

> **Device-sourced application parameters**
>
> A workload target supporting device-sourced application parameters MUST make the selected target's local install context available to its WFMC as specified in the core workload target requirements. The WFMC MUST resolve and validate applicable device-sourced parameters before invoking the deployment provider, whether the provider interacts with the Kubernetes API or renders templates. Both deployment approaches MUST receive the same resolved values and obey the same omission and failure rules. The WFMC MUST NOT log resolved values.

This SUP does not require Kubernetes API access or use of a Helm template function for resolution. The core specification determines whether support is mandatory and defines precedence, validation, and error reporting.

##### Helm Profile Characteristics

No change to [`specification/margo-management-interface/helm-profile-characteristics.md`](https://github.com/margo/deployment-specification-helm/blob/main/specification/margo-management-interface/helm-profile-characteristics.md) is proposed for this local-resolution design. In particular, this SUP does not add `installContext` to a Profile characteristic: Profile reporting and placement remain unchanged.

No changes are needed to the Compose Application Registry or either technology's observability material: they do not define parameter resolution or application parameter injection. The repository READMEs already link to the affected supplemental pages and would need updating only if implementation creates a new page rather than extending these existing ones.


### Margo-reserved Keys

* `margo.cluster.hostname` - FQDN used as the basis for externally reachable application URLs and certificate DNS names. An application may use a subdomain or path-based routing.

* `margo.cluster.storageClass` - For PersistentVolume/PersistentVolumeClaim on Kubernetes devices.

* `margo.cluster.ingressClass` - The recommended ingress class to use by applications.

* `margo.device.dataPath` - Device-defined host path for application data. This key is only applicable where the deployment technology explicitly supports host-path mounts.

### End-to-end example

The Application Description uses the current profile-based deployment model. The selected workload target resolves:

* `ingressHost` from `margo.cluster.hostname`
* `storageClass` from `margo.cluster.storageClass`

The resolved values are then injected into:

* Helm values such as `ingress.host` and `persistence.storageClassName`
* Compose environment variables such as `APP_HOSTNAME`

#### Current-schema Application Description excerpt

The excerpt below shows only the parameter portion; deployment profiles and placement constraints are defined by the current core and deployment-technology specifications.

```yaml
parameters:
  ingressHost:
    name: ingressHost
    valueFrom:
      device:
        key: margo.cluster.hostname
        required: true
    targets:
      - pointer: ingress.host
        components: [fi-web-helm]
      - pointer: APP_HOSTNAME
        components: [fi-web-compose]

  ingressClass:
    name: ingressClass
    value: nginx
    valueFrom:
      device:
        key: margo.cluster.ingressClass
        required: false
    targets:
      - pointer: ingress.ingressClassName
        components: [fi-web-helm]

  storageClass:
    name: storageClass
    valueFrom:
      device:
        key: margo.cluster.storageClass
        required: false
    targets:
      - pointer: persistence.storageClassName
        components: [fi-web-helm]

  dataPath:
    name: dataPath
    valueFrom:
      device:
        key: margo.device.dataPath
        required: false
    targets:
      - pointer: APP_DATA_HOST_PATH
        components: [fi-web-compose]
```

In the `ingressClass` example, the device value is preferred and `value: nginx` is the fallback. If the optional `storageClass` or `dataPath` key is missing and has no fallback, the parameter is omitted.



#### Compose File Example

This example assumes the application is a simple web service plus an NGINX reverse proxy. The important part is that the device-supplied values are consumed through environment variables. 

The ``APP_HOSTNAME`` is resolved from the local install context key `margo.cluster.hostname`.
The ``APP_DATA_HOST_PATH`` is resolved from `margo.device.dataPath`. It is a host path mounted at `/var/lib/factory-insights` in the container; it is not the container's data directory.

```yaml
services:
  fi-app:
    image: registry.example.vendor.com/factory-insights:1.2.0
    container_name: factory-insights-app
    restart: unless-stopped
    environment:
      APP_HOSTNAME: ${APP_HOSTNAME}
      APP_DATA_DIR: /var/lib/factory-insights
    volumes:
      - ${APP_DATA_HOST_PATH}:/var/lib/factory-insights
    expose:
      - "8080"

  fi-proxy:
    image: nginx:1.27-alpine
    container_name: factory-insights-proxy
    restart: unless-stopped
    depends_on:
      - fi-app
    ports:
      - "80:80"
    environment:
      APP_HOSTNAME: ${APP_HOSTNAME}
    volumes:
      - ./nginx/default.conf.template:/etc/nginx/templates/default.conf.template:ro
```

The values for these environment variables are resolved before Compose starts the container. `APP_DATA_HOST_PATH` is declared as a parameter target in the Application Description excerpt above. The WFMC generates an `.env` file after resolution:

```
APP_HOSTNAME=edge01.plant-a.example.com
APP_DATA_HOST_PATH=/srv/margo/app-data/factory-insights
```

#### Helm Chart Example

The following is a minimal Helm chart example showing how to use this SUP with the parameter-only Application Description excerpt above.

``` 
factory-insights/
  Chart.yaml
  values.yaml
  templates/
    deployment.yaml
    service.yaml
    ingress.yaml
    pvc.yaml
```

##### 1. Chart.yaml

This is the entry point to the Helm specified application.

```yaml
apiVersion: v2
name: factory-insights
description: Helm chart for Factory Insights edge application
type: application
version: 1.2.0
appVersion: "1.2.0"
```

##### 2. values.yaml

After resolving ``valueFrom.device`` keys locally, the WFMC passes concrete values to the Helm deployment provider as shown below.

```yaml
replicaCount: 1

image:
  repository: registry.example.vendor.com/factory-insights
  tag: "1.2.0"
  pullPolicy: IfNotPresent

service:
  port: 8080

app:
  supportEmail: "support@example.vendor.com"

ingress:
  enabled: true
  ingressClassName: "" # after resolving: "nginx"
  host: "" # after resolving: "edge01.plant-a.example.com"
  path: /
  pathType: Prefix

persistence:
  enabled: true
  size: 10Gi
  storageClassName: "" # after resolving: "edge-fast-local"
```

In summary, the mapping between device-specified parameter values and Helm Chart values is as such:

| Device-specified parameter | Helm Chart value |
| --------------- | ---------- |
| margo.cluster.storageClass | persistence.storageClassName |
| margo.cluster.ingressClass | ingress.ingressClassName |
| margo.cluster.hostname | ingress.host | 


##### 3. templates/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
  labels:
    app.kubernetes.io/name: factory-insights
    app.kubernetes.io/instance: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app.kubernetes.io/name: factory-insights
      app.kubernetes.io/instance: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: factory-insights
        app.kubernetes.io/instance: {{ .Release.Name }}
    spec:
      containers:
        - name: factory-insights
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: {{ .Values.service.port }}

          env:
            - name: SUPPORT_EMAIL
              value: {{ .Values.app.supportEmail | quote }}

          volumeMounts:
            - name: app-data
              mountPath: /var/lib/factory-insights

      volumes:
        - name: app-data
          persistentVolumeClaim:
            claimName: {{ .Release.Name }}-data
```

##### 4.  templates/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
spec:
  selector:
    app.kubernetes.io/name: factory-insights
    app.kubernetes.io/instance: {{ .Release.Name }}
  ports:
    - port: 80
      targetPort: {{ .Values.service.port }}
      protocol: TCP
```

##### 5. templates/service.yaml

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Release.Name }}
spec:
  {{- if .Values.ingress.ingressClassName }}
  ingressClassName: {{ .Values.ingress.ingressClassName | quote }}
  {{- end }}

  rules:
    - host: {{ .Values.ingress.host | quote }}
      http:
        paths:
          - path: {{ .Values.ingress.path | quote }}
            pathType: {{ .Values.ingress.pathType }}
            backend:
              service:
                name: {{ .Release.Name }}
                port:
                  number: 80
{{- end }}
```

##### 6. templates/pvc.yaml

```yaml
{{- if .Values.persistence.enabled }}
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: {{ .Release.Name }}-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: {{ .Values.persistence.size }}

  {{- if .Values.persistence.storageClassName }}
  storageClassName: {{ .Values.persistence.storageClassName | quote }}
  {{- end }}
{{- end }}
```
