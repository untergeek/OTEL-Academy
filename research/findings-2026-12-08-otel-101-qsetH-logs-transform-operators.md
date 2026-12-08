---
measured_utc: 2026-12-08T16:01:25Z
host: hermes-researcher
topic: otel-101-qsetH
doc_type: Finding
brief: work-2026-12-08-otel-101-function-brief
---

# Q-set H — Logs Transform Processor operators (v0.166.0)

Scope: Q-set H ONLY. Q-set I not answered. No analogy declared. Every
claim below is a verbatim quote from the page named beside it. Fetched
directly (curl / raw.githubusercontent.com); Firecrawl NOT used.

## Q1 — Which operators does it say it can apply?

Entry point: heading "Processors", URL
https://opentelemetry.io/docs/collector/components/processor/
("Last modified March 16, 2026"). Row verbatim:

> [Logs Transform Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/processor/logstransformprocessor) | contrib | - | - | development

Processor README: heading "Logs Transform Processor", URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/logstransformprocessor/README.md
Status table verbatim: "| Stability     | [development]: logs   |".

> "NOTE - This processor is experimental, with the intention that its functionality will be reimplemented in the [transform processor](../transformprocessor/README.md) in the future. For this reason, the processor is not included in the `contrib` distribution."

> "The logs transform processor can be used to apply [log operators](../../pkg/stanza/docs/operators) to logs coming from any receiver. Please refer to [config.go](./config.go) for the config spec."

The ONLY operator name + config shape the README itself shows is in its
Examples block, verbatim:

```yaml
processors:
  logstransform:
    operators:
      - type: regex_parser
        regex: '^(?P<time>\d{4}-\d{2}-\d{2}) (?P<sev>[A-Z]*) (?P<msg>.*)$'
        timestamp:
          parse_from: body.time
          layout: "%Y-%m-%d"
        severity:
          parse_from: body.sev
```

The README names no other operator; it defers to the linked operator
doc. Operator index: heading "What operators are available?", URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/docs/operators/README.md

> "An operator is the most basic unit of log processing in Stanza. Each operator fulfills a single responsibility, such as reading lines from a file, or parsing JSON from a field. Operators are then chained together in a pipeline to achieve a desired result."

> "transforming operators (parsers and general purpose) can be used in the Stanza-based receivers using the `operators` configuration option"

> "output operators are not exposed at all - data from Stanza pipelines is sent into the Collector's pipeline."

Parsers, verbatim list (13 lines): csv_parser, json_parser,
json_array_parser, otelcol, regex_parser, scope_name_parser,
syslog_parser, severity_parser, time_parser, trace_parser, uri_parser,
key_value_parser, container.

General purpose, verbatim list (14 lines): add, copy, filter, flatten,
move, noop, recombine, regex_replace, remove, retain, router,
sanitize_utf8, unquote, assign_keys.

## Q2 — Does any linked page name grok, dissect, regex, json, csv, xml, or key-value parsing?

YES for regex, json, csv, key-value. NO for grok, dissect, xml (see Gaps
for the absence measurement).

- regex — regex_parser.md, URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/docs/operators/regex_parser.md
heading "## `regex_parser` operator":

> "The `regex_parser` operator parses the string-type field selected by `parse_from` with the given regular expression pattern."

> "This operator makes use of [Go regular expression](https://github.com/google/re2/wiki/Syntax)."

- json — json_parser.md, URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/docs/operators/json_parser.md
heading "## `json_parser` operator":

> "The `json_parser` operator parses the string-type field selected by `parse_from` as JSON."

- csv — csv_parser.md, URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/docs/operators/csv_parser.md
heading "## `csv_parser` operator":

> "The `csv_parser` operator parses the string-type field selected by `parse_from` with the given header values."

- key-value — key_value_parser.md, URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/stanza/docs/operators/key_value_parser.md
heading "## `key_value_parser` operator":

> "The `key_value_parser` operator parses the string-type field selected by `parse_from` into key value pairs. All values are of type string."

## Q3 — If grok is named, quote the config shape the page shows

Grok is NOT named on any fetched page. No config shown, nothing
invented. Per the brief rule: "If the page does not name grok, regex,
dissect, json, or another function, Gap it." Grok and dissect are
Gapped below. No grok config is quoted anywhere in this Finding.

## Gaps

- grok: NOT named. Measured: `grep -niE 'grok|dissect|xml'` over the
  processor README, the operator index, and all four operator docs
  above = 0 hits. The v0.166.0 operator directory listing (37 files,
  GitHub contents API at ref v0.166.0) contains csv_parser.md,
  json_parser.md, json_array_parser.md, key_value_parser.md,
  regex_parser.md, regex_replace.md and NO grok, dissect, or xml file
  (directory-name grep exit 1). Whether grok exists outside these
  fetched pages was not checked.
- dissect: NOT named (same measurement as above).
- xml: NOT named (same measurement as above). No xml parser appears
  in the Parsers list or the 37-file directory listing.
- The operator docs' own linked pages (types/, complex parsers) and
  testdata/config.yaml were not fetched; only the README-linked
  operator index and the four named parser docs were read.
- Q-set I (Attributes, Transform, Filter, Span, GeoIP) deliberately
  not answered here.
