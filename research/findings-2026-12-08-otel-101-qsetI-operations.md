---
measured_utc: 2026-12-08T16:01:51Z
host: researcher
topic: otel-101-qsetI-operations
doc_type: Finding
---
# OTEL 101 — operations inside other processors (Q-set I)

Scope: Q-set I only, per work-2026-12-08-otel-101-function-brief. Q-set H not answered. No analogy is declared. Each processor below quotes the operation or action list its README states at the same v0.166.0 tree already cited in findings-2026-12-08-otel-101-qsetF-processors-full (opentelemetry-collector-contrib v0.166.0), fetched directly via raw.githubusercontent.com, not via Firecrawl. URLs are the raw README URLs; tree pages are the corresponding github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/<name> directories. Line numbers are README lines at that tag. Every list below is the README's own list. Where a README states no insert/update/delete-style list, that is recorded as a measured absence in the Gaps, not filled by analogy.

## 1. Attributes Processor — 7 actions: insert, update, upsert, delete, hash, extract, convert

Heading: `# Attributes Processor` (README line 2)
URL: https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/attributesprocessor/README.md
Tree: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/attributesprocessor
Version/date: v0.166.0.

Purpose (for orientation, not the list): "The attributes processor modifies attributes of a span, log, or metric." (line 21)

Operation list (lines 27-40), quoted:
"It takes a list of actions which are performed in order specified in the config."
"The supported actions are:"
- `insert`: Inserts a new attribute in input data where the key does not already exist.
- `update`: Updates an attribute in input data where the key does exist.
- `upsert`: Performs insert or update. Inserts a new attribute in input data where the key does not already exist and updates an attribute in input data where the key does exist.
- `delete`: Deletes an attribute from the input data.
- `hash`: Hashes (SHA2-256) an existing attribute value.
- `extract`: Extracts values using a regular expression rule from the input key to target keys specified in the rule. If a target key already exists, it will be overridden. Note: It behaves similar to the Span Processor `to_attributes` setting with the existing attribute as the source.
- `convert`: Converts an existing attribute to a specified type.

This is the complete list: 7 actions. The README's action config examples use exactly these `action:` values (insert, update, upsert, delete, hash, extract, convert).

## 2. Transform Processor — OTTL, plus 15 metrics-only, 4 logs-only, 1 traces-only functions

Heading: `# Transform Processor` (README line 2)
URL: https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/transformprocessor/README.md
Tree: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/transformprocessor
Version/date: v0.166.0.

Purpose (for orientation): "The Transform Processor modifies telemetry based on configuration using the OpenTelemetry Transformation Language (OTTL)." (line 21)
"It" … "statements" model: "For each signal type, the processor takes a list of statements and executes them against the incoming telemetry, following the order specified in the configuration. Each statement can access and transform telemetry using functions, and allows the use of a condition to help decide whether the function should be executed." (lines 23-24)

Operation list ("Supported functions:", lines 259-298), quoted:
"These common functions can be used for any Signal."
- [OTTL Functions](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl/ottlfuncs)
"In addition to the common OTTL functions, the processor defines its own functions to help with transformations specific to this processor:"

Metrics only functions (15):
- convert_sum_to_gauge
- convert_gauge_to_sum
- extract_avg_metric
- extract_count_metric
- extract_percentile_metric
- extract_sum_metric
- convert_summary_count_val_to_sum
- convert_summary_quantile_val_to_gauge
- convert_summary_sum_val_to_sum
- copy_metric
- scale_metric
- aggregate_on_attributes
- convert_exponential_histogram_to_histogram
- aggregate_on_attribute_value
- merge_histogram_buckets

Logs only functions (4):
- ParseCEF
- ParseCLF
- ParseELF
- ParseLEEF

Traces only functions (1):
- set_semconv_span_name

"Experimental functions": "There are currently no experimental functions."

OTTL functions named in the README's own Examples (lines 926-1031, operation verbs shown in the examples, not a separate action list): `set(...)`, `delete_key(...)`, `replace_all_patterns(...)`, `Concat(...)`, `merge_maps(..., "upsert")`, `ParseJSON(...)`, `IsMatch(...)`. The README does not state an insert/update/delete action list for Transform; it states OTTL statements/functions. No insert/update/delete list is quoted because none is stated.

## 3. Filter Processor — drop via `*_conditions` (OTTL conditions ORed), plus 2 metrics-only OTTL functions

Heading: `# Filter Processor` (README line 2)
URL: https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/filterprocessor/README.md
Tree: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/filterprocessor
Version/date: v0.166.0. README note (lines 24-25): "This documentation applies only to version `0.146.0` and later."

Purpose (for orientation): "The Filter Processor allows dropping spans, span events, metrics, datapoints, and logs from the collector." (line 4)

Operation list (lines 29-31, 41-48), quoted:
"The Filter Processor utilizes the OpenTelemetry Transformation Language to create conditions that determine when telemetry should be dropped."
"If any condition is met, the telemetry is dropped (each condition is ORed together)."
"The list can be made of:"
- OTTL conditions. This option will meet most user's needs.
- Objects, which allows users to apply configuration options to a specific list of conditions.
"The OTTL allows the use of `and`, `or`, and `()` in conditions."

Config keys stated: `error_mode: ignore` and `<trace|metric|log|profile>_conditions: []` (lines 35-39). error_mode values (lines 98-104): `ignore` (default), `silent`, `propagate`.

OTTL Functions section (lines 318-326), quoted:
"The filter processor has access to all OTTL Converter functions"
"In addition, the processor defines a few of its own functions:"
"Metrics only functions"
- HasAttrKeyOnDatapoint
- HasAttrOnDatapoint

Function signatures quoted in the README:
- `HasAttrKeyOnDatapoint(key)` — "Returns `true` if the given key appears in the attribute map of any datapoint on a metric." (lines 330-333)
- `HasAttrOnDatapoint(key, value)` — "Returns `true` if the given key and value appears in the attribute map of any datapoint on a metric." (lines 350-353)

Legacy (deprecated) config list (lines 370-383): traces.resource, traces.span, traces.spanevent, metrics.resource, metrics.metric, metrics.datapoint, logs.resource, logs.log_record, profiles.resource, profiles.profile — each migrating to the corresponding `*_conditions` key. The Filter Processor states drop conditions, not insert/update/delete/hash actions. No insert/update/delete/hash list is quoted because none is stated.

## 4. Span Processor — 2 actions: name, status (plus `to_attributes` extraction under `name`)

Heading: `# Span Processor` (README line 2)
URL: https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/spanprocessor/README.md
Tree: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/spanprocessor
Version/date: v0.166.0.

Purpose (for orientation): "The span processor modifies the span name based on its attributes or extract span attributes from the span name. It also allows to change span status." (lines 19-20)

Operation list (lines 24-27), quoted:
"The following actions are supported:"
- `name`: Modify the name of attributes within a span
- `status`: Modify the status of the span

Sub-operations stated under those actions:
- `name`: "from_attributes: The attribute value for the keys are used to create a new name in the order specified in the configuration." plus optional `separator` (lines 31-38). The `to_attributes` extraction (lines 66-89): "Takes a list of regular expressions to match span name against and extract attributes from it based on subexpressions." Required `rules`, plus `break_after_match` (default = false) and `keep_original_name` (default = false).
- `status`: required `code` — "One of the following values "Unset", "Error", "Ok"." (line 130); `description` allowed only for code "Error" (lines 132-133). Config shape: `status: code/description` (lines 142-145: `code: Error`, `description: "some error description"`).

Span states exactly 2 actions (name, status). No insert/update/delete/hash list is stated.

## 5. GeoIP Processor — enrichment: geo attribute append, `providers`/`context`/`attributes`/`error_mode`

Heading: `# GeoIP Processor` (README line 2)
URL: https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/geoipprocessor/README.md
Tree: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/geoipprocessor
Version/date: v0.166.0.

Purpose (for orientation): "The geoIP processor `geoipprocessor` enhances the attributes of a span, log, or metric by appending information about the geographical location of an IP address." (lines 4-5)

The README states no insert/update/delete/hash action list. It states the following configurable operations (lines 42-54), quoted:
"- `providers`: A map containing geographical location information providers. These providers are used to search for the geographical location attributes associated with an IP. Supported providers:"
  - maxmind
"- `context` (default: `resource`): Allows specifying the underlying telemetry context the processor will work with. Available values:"
  - `resource`: Resource attributes.
  - `record`: Attributes within a data point, log record or a span.
"- `attributes` (default: `[client.address, source.address]`): An array of attribute names, which are used for the IP address lookup."
"- `error_mode` (default: `propagate`): Determines how the processor reacts to errors that occur while looking up geolocation data for an IP address. Available values:"
  - `propagate`: Log the error and return it, halting processing of the telemetry item.
  - `ignore`: Log the error and continue processing (the geolocation attributes are simply not added).
  - `silent`: Continue processing without logging the error.

Geographical location metadata the README says the processor adds (lines 26-38): geo.city_name, geo.postal_code, geo.country_name, geo.country.iso_code, geo.continent_name, geo.continent.code, geo.region_name, geo.region.iso_code, geo.timezone, geo.location.lat, geo.location.lon.

## Gaps

- Every quoted list above comes from the v0.166.0 README.md fetched directly (not Firecrawl). Measured-utc is the fetch date (2026-12-08). If the v0.166.0 tag moves, these quotes go stale and must be re-pinned — that is unmeasured in this run.
- Transform processor: the README's "Supported functions" list is complete as quoted (15 + 4 + 1 plus the common OTTL Functions pointer). The README's Examples name additional OTTL built-ins (set, delete_key, replace_all_patterns, Concat, merge_maps, ParseJSON, IsMatch); these are quoted as example usage, not as a turnkey named operation list. No insert/update/delete action enum is stated in the Transform README — recorded as absence, not filled.
- Filter processor: the only operation the README states is drop-on-match (any condition met, ORed) via OTTL conditions. The 2 Metrics only OTTL functions are the full processor-defined set. The README states no insert/update/delete/hash/extract/convert action list — recorded as absence.
- Span processor: exactly 2 actions (name, status) are stated. `to_attributes` is stated as a sub-mode of `name`, not a third top-level action.
- GeoIP processor: the README states a configuration list (providers, context, attributes, error_mode) and the geo attributes it appends. It states no insert/update/delete/hash action list — recorded as absence.
- Attributes Processor `extract` behavior quote ("behaves similar to the Span Processor `to_attributes` setting") is the README's own sentence (line 38-39); this Finding declares no analogy of its own.
