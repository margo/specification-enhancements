# Specification Update Proposal

## Owner

Nilanjan Samajdar, nilanjan.samajdar@capgemini.com

## Summary

The Margo specification define how Application Suppliers can create an Application Description manifest for their application and the Workload Fleet Manager uses this information to deploy instances of the application to workload compute devices.
However, the specifications do not clarify how updates to an application are managed in terms of versioning, configuration-updates, upgrade-paths as well as rollback.

## Reason for proposal

Application updates as well as configuration updates are central to managing the lifecycle of applications in deployments.
The Margo specifications need to specify how app updates are to be managed, including the following issues - 
- How an Application Supplier can specify that the new version of an app precedes or supersedes any previous versions.
- How to indicate if a new version of an app will require the deletion of a previous running version(s).
- Application Suppliers can have independent versioning schemes, does Margo need to enforce a common versioning scheme for apps.
- There may be changes only to the configuration of an app, does that require a new version to be created ?

## Requirements alignment acknowledgement

This SUP fulfills the requirements in [TWG Feature #201](https://github.com/margo/specification/issues/201) and expands [TWG Feature #156](https://github.com/margo/specification/issues/156)

## Technical proposal



The `Application Description` contains a `version` attribute in the `metadata` section.
This `version` attribute does not follow any conventions, hence it is difficult to identify if an app version precedes or supersedes a running app version.

This SUP introduces an optional parameter-group in the `metadata` called `upgradeInfo`.
This allows the Application Supplier to provide additional information for Operators.
Attributes added under `upgradeInfo` are as below - 
| Attribute | Type | Required? | Description |
| --- | --- | --- | --- |
| `previousVersion` | string | Y | Provides the previous version to establish the antecedants |
| `replaceTargetVersions` | []string | N | Provides the previous versions of the app which need to be mandatorily replaced by this version. Any running versions NOT mentioned here, will not be replaced. If this parameter is NOT provided, then none of the previously running versions of the app will be replaced  |
| `upgradeStrategy` | UpgradeStrategy | N | Provides a hint to how a `DeploymentProfile` should action the upgrade. If this parameter is NOT provided, the `DeploymentProfile` will choose the default action supported  |
| `upgradeReadiness` | UpgradeReadiness | N | Specifies if the WFM Client should with the app, if it is ready for an upgrade before interrupting it as required by the `upgradeStrategy`. If NOT provided, the WFM and WFM Client will interrupt the running app as defined in `upgradeStrategy` |

**UpgradeReadiness**

| Attribute | Type | Required? | Description |
| --- | --- | --- | --- |
| `upgradeReadinessProbeNeeded` | boolean | Y | if yes, a corresponding HTTP:REQUEST string which the app can respond to needs to be provided in `upgradeReadinessProbe` |
| `upgradeReadinessProbe` | string | N | HTTP request sent to the application, if a HTTP 200 is received, then it means the app can be upgraded. Example - "GET http://localhost:8080/readyToUpgrade" |

**UpgradeStrategies**

List of possible `UpgradeStrategies`, Application Supplier must choose a single, most appropriate value -
| Permissible Values |	Description |
| --- | --- |
| recreateUpgrade | Stop the existing application instance, then deploy the new version. |
| rollingUpgrade | Gradually replace running replicas with the new version while maintaining application availability. |
| blueGreenUpgrade | Deploy the new version alongside the existing version, then switch traffic to the new version. |
| blueGreenUpgrade | Deploy the new version alongside the existing version, then switch traffic to the new version. |
| canaryUpgrade | Deploy the new version alongside the existing version and progressively shift a controlled proportion of traffic to it. |
| manualCutoverUpgrade | Deploy the new version alongside the existing version. The Operator explicitly decides when to deactivate the old version and activate the new one. |

The `upgradeStrategy` acts as a hint from the Application Supplier to the Operator and the Device Supplier on what should be the style of upgrade.
However, the Application Supplier MUST ensure the app supports the required automation for the `upgradeStrategy` provided.


## Breaking Changes

This SUP does not break existing features and functions.
The additions to the `metadata` section are optional parameters.

## Alternatives considered (optional)

> List any alternative solutions considered while working on the SUP and the reason for not choosing them. If the SUP owner knows that there are alternative SUPs being worked on, this section can be used to highlight potential advantages this SUP has over the alternatives.
> 
> Complete as part of Phase 3: SUP Technical Development

## Rejection reason

> If a SUP is rejected, indicate the reason why it was rejected.
> 
> Complete if SUP is rejected at Phase 2: Proposal Creation or Phase 4: Final Decision 
