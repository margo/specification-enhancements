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

This SUP introduces the following discipline on the part of Application Suppliers while providing a `version` value.

### Additions to [Application Description](https://docs.margo.org/specification/applications/application-description) 

- The `version` MUST follow the [Semantic Versioning 2.0 Format](https://semver.org/spec/v2.0.0.html)
- The `version` MUST be updated for a new version of the application, this includes the following use-cases :
  * An Application component version changed or an Application's components were added  / removed.
  * An Application's configuration changed.
  * An Application's parameter(s) changed.
  * The Application `DeploymentProfile` underwent a change 
- The `minimumUpgradableVersion` MAY be provided in case an upgrade is restricted to a minimum previous version.
- The process does not distinguish between an upgrade or rollback, as a rollback MUST also introduce a new `version` 

### Change / Additions to [Metadata Attribute](https://docs.margo.org/specification/applications/application-description#metadata-attributes)
| Attribute | Type | Required? | Description |
| --- | --- | --- | --- |
| version | string | Y | Follows the [Semantic Versioning 2.0 Format](https://semver.org/spec/v2.0.0.html) |
| minimumUpgradableVersion | string | N | (Optional) Indicates the minimum version that must already be installed before being able to upgrade to this version. If no value is set, it indicates there are no upgrade restrictions |


## Breaking Changes

This SUP enforces discipline in the format of the `version` attribute.
The other additions to the `metadata` section are optional parameters.

## Alternatives considered

The following additions were considered out of scope for GA1 -

### Alternative version maintenance
A scheme where an Application Supplier should provide the `previousVersion` along with `version`, without necessarily following Semantic Versioning.
This would establish the forward linkage of a new version, but may complicate maintenance release numbering.

### Out of scope for GA1

- The introduction of an `upgradeStrategy` as a means for Application Suppliers to provide a hint to the Device Suppliers / Device-Runtime Suppliers on the most suitable way of upgrading an application, as supported by the application's helm or supporting scripts
- The addition of `upgradeReadiness` to check if the application instance is OK for some down-time

| Attribute | Type | Required? | Description |
| --- | --- | --- | --- |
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


## Rejection reason

> If a SUP is rejected, indicate the reason why it was rejected.
> 
> Complete if SUP is rejected at Phase 2: Proposal Creation or Phase 4: Final Decision 
