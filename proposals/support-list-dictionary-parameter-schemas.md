# Specification Update Proposal: Support array and dictionary parameter schemas

## Owner

@phil-abb

## Summary

This proposal defines flat arrays and dictionaries as configurable application parameter types, so users can provide ordered groups of values and named groups of values. It also lets string, integer, and double values be restricted to typed option lists, including when they are array items or dictionary values.

## Reason for proposal

The [Application Description](https://docs.margo.org/specification/applications/application-description#schema-attributes) defines configurable parameters and schemas used to validate user input. Although the current model mentions array-valued parameters, it does not define complete, implementable rules for validating each array item or applying a structured array target. The schema also lacks an explicit dictionary type and corresponding value and key validation rules. This leaves application authors and workload fleet managers (WFMs) without interoperable ways to describe, present, validate, and apply these values, leading to workarounds for configuration that naturally consists of multiple values or key/value entries.

The current [SelectValidationSchema](https://docs.margo.org/specification/applications/application-description#selectvalidationschema-attributes) separates option choices from scalar type schemas, defines its options as strings, and uses `multiselect` to produce an array. This makes selection behavior difficult to compose with typed values and collection member schemas. This proposal instead attaches typed `options` directly to string, integer, or double schemas and uses an array whose item schema has `options` for multiple selections.

This proposal formalizes `array` as the supported ordered collection type and adds `dictionary`, reusing the existing parameter, target, schema, and configuration-section model. It defines replacement semantics for a collection target and distinguishes an absent optional value from an explicitly empty collection, avoiding ambiguity between “leave the current target unchanged” and “clear it.”

## Requirements alignment acknowledgement

This proposal applies to the existing Application Description parameter and configuration surface; it does not add a new Margo interface or change deployment behavior.

The support for parameters has been in the Application Description since the beginning so this is enhancing an existing feature to address limitations. For this reason it is associated with [child epic 13](https://github.com/margo/product_management/issues/13).

**Scope:** Define the `array` and `dictionary` schema types and the validation, user-interface, target-application, and compatibility behavior described below. Define an optional `options` list for `string`, `integer`, and `double` schemas, including scalar schemas used for collection members. Remove `SelectValidationSchema` and its `multiselect` attribute. `array` is the sole ordered collection type in this proposal.

**Out of scope:**

- Nested arrays, nested dictionaries, arrays as dictionary values, or dictionaries as array items.
- Additional scalar types beyond `string`, `integer`, `double`, and `boolean`.
- Selectable options for `boolean` schemas since there are only two choices.
- Changes to device-supplied values, parameter sources, or deployment-provider-specific configuration formats.

## Technical proposal

### Specification surface and model

Update the Application Description **Schema Attributes** and the schema definition in the Application Description model. A schema definition with `dataType: array` validates an ordered sequence; one with `dataType: dictionary` validates a mapping. Each uses an inline schema to define one scalar type for all members:

- `items` is required for an array schema and defines the type and validation rules for every item.
- `values` is required for a dictionary schema and defines the type and validation rules for every value.
- The inline schema **MUST** specify exactly one scalar `dataType`: `string`, `integer`, `double`, or `boolean`.
- Inline schemas **MAY** use validation rules applicable to that scalar type.
- A `string`, `integer`, or `double` schema **MAY** define `options`, an array of allowed values of that schema's data type. If present, `options` **MUST** contain at least one value, and every value **MUST** have the declared data type. A value validated by that schema **MUST** equal one of the listed options, in addition to satisfying any other applicable validation rules. Matching **MUST NOT** coerce values between data types.
- `options` applies to one scalar value. Placing `options` on `items` for Arrays or `values` for Dictionaries, restricts each entry to one of the listed values; the collection can therefore represent multiple selected values without a `multiselect` attribute.
- The separate `SelectValidationSchema` and its `multiselect` attribute are removed and  the existing selection behavior is represented by the `options` attribute on the corresponding scalar schema.
- `null`, nested arrays, nested dictionaries, and collections as array items or dictionary values are not valid.
- `Parameter.value` **MUST** permit an array or dictionary as a default value, in addition to the existing scalar defaults. A default collection **MUST** conform to the corresponding setting schema. A WFM **MUST** preserve the collection as a structured value when passing it to a workload target via the Application Deployment manifest.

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
    value: {primary: 3, backup: 1}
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
      dataType: array
      minItems: 1
      items:
        dataType: string
        minLength: 1
        options: [server1, server2, server3]
    - name: RetryLimits
      dataType: dictionary
      keyRegexMatch: '^[a-z]+$'
      values:
        dataType: integer
        minValue: 0
        maxValue: 10
```

In this example, every `serverNames` array item must be a non-empty string equal to one of the listed options, and every `retryLimits` value must be an integer from 0 through 10, inclusive. The array and dictionary are whole parameter values; the corresponding `targets[].pointer` identifies the entire destination, not an individual member.

### Proposed schema attributes

#### Array schema

| Attribute | Type | Required? | Description |
|---|---|---:|---|
| `allowEmpty` | boolean | No | If `true`, the user may leave the parameter unspecified and may provide an empty array, subject to all other validation rules. Defaults to `false`. |
| `items` | inline scalar schema | Yes | Schema applied independently to every array item. |
| `minItems` | integer | No | Inclusive minimum number of items in a present array. |
| `maxItems` | integer | No | Inclusive maximum number of items in a present array. |

#### Dictionary schema

| Attribute | Type | Required? | Description |
|---|---|---:|---|
| `allowEmpty` | boolean | No | If `true`, the user may leave the parameter unspecified and may provide an empty dictionary, subject to all other validation rules. Defaults to `false`. |
| `values` | inline scalar schema | Yes | Schema applied independently to every dictionary value. |
| `minEntries` | integer | No | Inclusive minimum number of entries in a present dictionary. |
| `maxEntries` | integer | No | Inclusive maximum number of entries in a present dictionary. |
| `keyRegexMatch` | string | No | Regular expression that every dictionary key must match, using the same regular-expression semantics as the existing `regexMatch` schema attribute. |

#### Scalar schema options

The following optional attribute is available on scalar schemas with `dataType: string`, `dataType: integer`, or `dataType: double`, including scalar schemas nested under `items` or `values`. It is not available on `boolean`, `array`, or `dictionary` schemas.

| Attribute | Type | Required? | Description |
|---|---|---:|---|
| `options` | array of the schema's scalar data type | No | Non-empty list of allowed values. When present, a value validated by this schema **MUST** equal one of the listed values as well as satisfy all other schema rules. Values are matched by type and value; implementations **MUST NOT** coerce types. |

For example, `options: [1, 3, 5]` on an integer schema accepts only those integer values, subject to any other rules such as `minValue` or `maxValue`. On an array schema, options apply to each item rather than to the array as a whole; an array can contain multiple selected values, and no separate `multiselect` flag is defined.

All collection size limits **MUST** be non-negative integers. If both minimum and maximum are specified, the minimum **MUST NOT** exceed the maximum. These limits apply to an explicitly supplied or defaulted array or dictionary, including an empty collection; they do not apply when an optional collection is absent. Consequently, `allowEmpty: true` does not override a `minItems` or `minEntries` constraint that rejects an empty collection.

Dictionary keys **MUST** be non-empty strings and **MUST** be unique. Key comparison is case-sensitive; implementations **MUST NOT** silently normalize keys or resolve duplicate keys by keeping one value. A dictionary value **MUST** conform to the single scalar schema specified by `values`.

### Validation and user-interface behavior

1. A WFM **MUST** validate the collection type, collection-size limits, dictionary keys, and every member against the declared inline scalar schema before producing the deployment specification.
2. When a scalar schema defines `options`, a WFM **MUST** reject any supplied or default value that does not match an option. For arrays and dictionaries, it **MUST** apply this validation to each item or value, respectively.
3. A WFM user interface **SHOULD** present a scalar schema with `options` as a choice among those options. For a collection whose schema defines `options`, it **SHOULD** allow multiple values to be selected and provide controls to add, edit, remove, and reorder collection entries.
4. A WFM **SHOULD** report member-validation errors with a location identifying the array index or dictionary key and the failed rule.
5. A WFM interface **SHOULD** distinguish an absent optional collection from an explicitly supplied empty array or dictionary. It **MUST NOT** treat an absent value as an empty collection.
6. A WFM **MUST NOT** coerce a collection or its scalar members to strings, or change scalar types, to make a value pass validation.

### Parameter resolution and target application

- When a user supplies a collection, the WFM **MUST** validate and use that value.
- If the user does not supply a value and the parameter defines a default `value`, the WFM **MUST** validate and use that default.
- If the collection is optional (`allowEmpty: true`), has no default, and the user leaves it unspecified, the WFM **MUST** omit the parameter from the generated deployment specification. It **MUST NOT** serialize it as `null`, `[]`, or `{}`. Omitting it means that this parameter does not modify its target.
- An explicitly supplied empty array or dictionary is a value, not an omission. It **MUST** be serialized as the corresponding empty collection when it passes `allowEmpty` and all collection-size rules. Applying an array or dictionary parameter **MUST** replace the target's entire sequence or map; it is not a merge or per-member patch. An empty collection therefore clears the target.
- Every target associated with the parameter receives the collection as a whole. A target **MUST** preserve array order and the scalar value types admitted by the inline schema.
- A collection target is valid only where the applicable deployment configuration can represent a structured array or dictionary. The WFM **MUST NOT** invent a string encoding, such as comma-separated values, for a target that cannot represent a collection; support for provider-specific encodings is outside this proposal.

### Immutability

The existing setting-level `immutable` property **MUST** apply to an array or dictionary as one value. If `immutable: true`, once the collection has been set and used to install the application, the WFM **MUST NOT** allow the collection to be changed on a later update. This applies to every item, key, and value collectively; there is no per-item or per-entry immutability.

### Schema and conformance updates

The Application Description schema **MUST** define `array` and `dictionary` as the supported collection `dataType` values, define the attributes and constraints above, allow `items` and `values` to contain only inline scalar schemas, and allow `Parameter.value` to contain conforming array and dictionary defaults. It **MUST** define the optional typed `options` attribute on `string`, `integer`, and `double` schemas, and remove `SelectValidationSchema` and `multiselect`. The Application Deployment **MUST** preserve the structured parameter value.

The current [Application Description model source](https://github.com/margo/specification/blob/pre-draft/src/specification/applications/application-description.linkml.yaml) mentions typed forms such as `array[string]` among parameter value types while noting that array support is still TBD; its `Parameter.value` schema currently enumerates only scalar types. This SUP formalizes arrays as a flat ordered collection with one `dataType: array` and an inline scalar `items` schema, and updates `Parameter.value` to permit collection defaults. It does not add nested arrays or dictionaries and does not change existing scalar-schema behavior. The final specification update **MUST** reconcile the existing tentative array wording, the LinkML model, generated schemas, and examples so they define one canonical representation.

#### Migration and compatibility for existing array forms

The canonical array schema proposed here is `dataType: array` with an inline scalar schema under `items`. For example, a schema currently written using a typed `array[string]` spelling is represented as:

```yaml
dataType: array
items:
  dataType: string
```

The current source labels array support as TBD, so this SUP does not assume that the typed spellings are a stable, implemented contract.

## Breaking Changes

Removing `SelectValidationSchema` and `multiselect` changes the Application Description schema contract. Existing descriptions using that schema **MUST** be migrated to scalar `options` or an array with `items.options`, as applicable. Existing scalar parameter values and behavior remain unchanged when `options` is absent. The proposal also formalizes array behavior that the current model marks TBD and adds dictionary behavior.

## Alternatives considered (optional)

Keeping a separate `SelectValidationSchema` would continue to duplicate data-type validation and make selection behavior awkward to compose with array and dictionary member schemas. Moving `options` onto scalar schemas lets the same typed validation rule apply to scalar parameters and collection members; using an array with constrained items covers multiple selections without a special-purpose flag.

## Rejection reason

Not applicable; this proposal has not been rejected.
