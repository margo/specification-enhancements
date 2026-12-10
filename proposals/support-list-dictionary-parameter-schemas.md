# Specification Update Proposal: Support list and dictionary parameter schemas

## Owner

@phil-abb

## Summary

This proposal adds list and dictionary types to configurable application parameters, so users can provide ordered groups of values and named groups of values. This is a result of real-world limitations we are facing based on the schema types currently defined in the application description.

## Reason for proposal

The [Application Description](https://docs.margo.org/specification/applications/application-description#schema-attributes) defines configurable parameters and schemas used to validate user input. The current schema model does not provide a complete, explicit way to define structured list and dictionary parameter values with validation for each member. This leaves application authors and workload fleet managers (WFMs) without interoperable rules for describing, presenting, validating, and applying such values, leading to odd workarounds for configuration that naturally consists of multiple values or key/value entries.

This proposal adds bounded collection types while reusing the existing parameter, target, schema, and configuration-section model. It defines replacement semantics for a collection target and distinguishes an absent optional value from an explicitly empty collection, avoiding ambiguity between “leave the current target unchanged” and “clear it.”

## Requirements alignment acknowledgement

This proposal applies to the existing Application Description parameter and configuration surface; it does not add a new Margo interface or change deployment behavior.

The support for parameters has been in the Application Description since the beginning so this is enhancing a feature that already exists to address limitations. For this reason it is associated [child epic 13](https://github.com/margo/product_management/issues/13).

**Scope:** Add `list` and `dictionary` schema types and the validation, user-interface, target-application, and compatibility behavior described below.

**Out of scope:**

- Nested lists, nested dictionaries, arrays as list items, or collections as dictionary values.
- Additional scalar types beyond `string`, `integer`, `double`, and `boolean`.
- Changes to device-supplied values, secret handling, parameter sources, or deployment-provider-specific configuration formats.
- Implicit conversion of structured collections to strings for deployment targets that cannot represent structured values.

## Technical proposal

### Specification surface and model

Update the Application Description **Schema Attributes** and the schema definition in the Application Description model. A schema definition with `dataType: list` validates a sequence; one with `dataType: dictionary` validates a mapping. Both use an inline schema to define one scalar type for all members:

- `items` is required for a list schema and defines the type and validation rules for every item.
- `values` is required for a dictionary schema and defines the type and validation rules for every value.
- The inline schema **MUST** specify exactly one scalar `dataType`: `string`, `integer`, `double`, or `boolean`.
- Inline schemas **MAY** use validation rules applicable to that scalar type, including `options` where supported by the scalar schema. An inline schema **MUST NOT** use `multiselect`.
- If `options` is specified, each option **MUST** have the inline schema's scalar type.
- `null`, arrays, nested lists, and nested dictionaries are not valid collection values, items, or dictionary values.

The following YAML illustrates the proposed shape within the existing Application Description model:

```yaml
parameters:
  serverNames:
    value:
      - server1
      - server2
    targets:
      - pointer: servers
        components: [example-app]
  retryLimits:
    value: 
      primary: 3
      backup: 1
    targets:
      - pointer: retryLimits
        components: [example-app]
configuration:
  sections:
    - name: Connection Settings
      settings:
        - parameter: serverNames
          name: Server Names
          schema: ServerNames
        - parameter: retryLimits
          name: Retry Limits
          schema: RetryLimits
  schema:
    - name: ServerNames
      dataType: list
      minItems: 1
      items:
        dataType: string
        minLength: 1
    - name: RetryLimits
      dataType: dictionary
      keyRegexMatch: '^[a-z]+$'
      values:
        dataType: integer
        minValue: 0
        maxValue: 10
```

In this example, every `serverNames` item must be a non-empty string, and every `retryLimits` value must be an integer from 0 through 10, inclusive. The list and dictionary values are collections in the parameter value; the corresponding `targets[].pointer` identifies the entire destination, not an individual member.

### Proposed schema attributes

#### List schema

| Attribute | Type | Required? | Description |
|---|---|---:|---|
| `allowEmpty` | boolean | No | If `true`, the user may leave the parameter unspecified and may provide an empty list, subject to all other validation rules. Defaults to `false`. |
| `items` | inline scalar schema | Yes | Schema applied independently to every list item. |
| `minItems` | integer | No | Inclusive minimum number of items in a present list. |
| `maxItems` | integer | No | Inclusive maximum number of items in a present list. |
| `fixedSet` | boolean | No | If `true`, a user should not be allow to add or remove items and only be allowed to modify item values. If `true` the set of fixed list items must be defined as the default parameter value. Defaults to `false`. |

#### Dictionary schema

| Attribute | Type | Required? | Description |
|---|---|---:|---|
| `allowEmpty` | boolean | No | If `true`, the user may leave the parameter unspecified and may provide an empty dictionary, subject to all other validation rules. Defaults to `false`. |
| `values` | inline scalar schema | Yes | Schema applied independently to every dictionary value. |
| `minEntries` | integer | No | Inclusive minimum number of entries in a present dictionary. |
| `maxEntries` | integer | No | Inclusive maximum number of entries in a present dictionary. |
| `keyRegexMatch` | string | No | Regular expression that every dictionary key must match, using the same regular-expression semantics as the existing `regexMatch` schema attribute. |
| `fixedSet` | boolean | No | If `true`, a user should not be allow to add or remove entries and only be allow to modify the value and not the key. If `true` the set of fixed dictionary entries must be defined as the default parameter value. Defaults to `false`. |

All collection size limits **MUST** be non-negative integers. If both minimum and maximum are specified, the minimum **MUST NOT** exceed the maximum. These limits apply to an explicitly supplied or defaulted collection, including an empty collection; they do not apply when an optional collection is absent. Consequently, `allowEmpty: true` does not override a `minItems` or `minEntries` constraint that rejects an empty collection.

Dictionary keys **MUST** be non-empty strings and **MUST** be unique. Key comparison is case-sensitive; implementations **MUST NOT** silently normalize keys or resolve duplicate keys by keeping one value. A dictionary value **MUST** conform to the single scalar schema specified by `values`.

### Validation and user-interface behavior

1. A WFM **MUST** validate the collection type, collection-size limits, dictionary keys, and every member against the declared inline scalar schema before producing the deployment specification.
2. A WFM user interface **SHOULD** provide controls to add, edit, remove, and reorder list items, and to add, edit, and remove dictionary entries.
3. A WFM **SHOULD** report member-validation errors with a location identifying the list index or dictionary key and the failed rule.
4. A WFM interface **SHOULD** distinguish an absent optional collection from an explicitly supplied empty list or dictionary. It **MUST NOT** treat an absent value as an empty collection.
5. A WFM **MUST NOT** coerce a collection or its scalar members to strings, or change scalar types, to make a value pass validation.

### Parameter resolution and target application

- When a user supplies a collection, the WFM **MUST** validate and use that value.
- If the user does not supply a value and the parameter defines a default `value`, the WFM **MUST** validate and use that default.
- If the collection is optional (`allowEmpty: true`), has no default, and the user leaves it unspecified, the WFM **MUST** omit the parameter from the generated deployment specification. It **MUST NOT** serialize it as `null`, `[]`, or `{}`. Omitting it means that this parameter does not modify its target.
- An explicitly supplied empty list or dictionary is a value, not an omission. It **MUST** be serialized as the corresponding empty collection when it passes `allowEmpty` and all collection-size rules. Applying a list or dictionary parameter **MUST** replace the target's entire sequence or map; it is not a merge or per-member patch. An empty collection therefore clears the target.
- Every target associated with the parameter receives the collection as a whole. A target **MUST** preserve list order and the scalar value types admitted by the inline schema.
- A collection target is valid only where the applicable deployment configuration can represent a structured list or dictionary. The WFM **MUST NOT** invent a string encoding, such as comma-separated values, for a target that cannot represent a collection; support for provider-specific encodings is outside this proposal.

### Immutability

The existing setting-level `immutable` property **MUST** apply to a list or dictionary as one value. If `immutable: true`, once the collection has been set and used to install the application, the WFM **MUST NOT** allow the collection to be changed on a later update. This applies to every item, key, and value collectively; there is no per-item or per-entry immutability.

### Schema and conformance updates

The Application Description schema **MUST** define `list` and `dictionary` as supported collection `dataType` values, define the attributes and constraints above, and allow `items` and `values` to contain only inline scalar schemas. Conformance examples **MUST** cover valid and invalid collections, including empty-versus-absent behavior, invalid member types, size limits, duplicate or empty keys, and nested-collection rejection.

The current [Application Description model source](https://github.com/margo/specification/blob/pre-draft/src/specification/applications/application-description.linkml.yaml) mentions `array[...]` among parameter value types while noting that array support is still TBD. This proposal defines the new `list` schema shape requested here and does not define nested or recursive collections or change existing scalar-schema behavior. The final specification update should reconcile any existing array wording with the accepted collection model so the prose, model, and generated validation schemas agree.

## Breaking Changes

No change to the meaning or processing of existing valid scalar parameter documents is proposed. The new collection `dataType` values are additive.

## Alternatives considered (optional)

- **Encode collections as strings**, for example comma-separated items or serialized JSON. Rejected because it loses native scalar typing, creates escaping and parsing ambiguity, and does not provide interoperable per-item validation.
- **Use the existing multiselect control for lists.** Rejected because it does not express arbitrary ordered values, item-level scalar constraints, or dictionary entries, and can impose option-selection semantics where they are not intended.
- **Defining multiple single value parameters**, for example defining parameters like `ip_address_1`, `ip_address_2`, etc. when it's possible to have a list or dictionary. This is rejected because it is not dynamic enough.

## Rejection reason
