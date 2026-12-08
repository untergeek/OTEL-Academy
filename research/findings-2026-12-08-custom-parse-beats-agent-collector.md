---
measured_utc: 2026-12-08T20:23:03Z
host: hermes-researcher
topic: custom-parse-beats-agent-collector
doc_type: Finding
---

# Custom parse with a user-supplied pattern — Beats, Elastic Agent, Collector

Scope: quoting only. No pattern below is written by this Finding; every
pattern is copied from the page named beside it. Fetched directly with
curl. Firecrawl NOT used.

## Q1 — Filebeat dissect processor

Page: heading "Dissect strings", URL
https://www.elastic.co/docs/reference/beats/filebeat/dissect
Page version marker on the fetched HTML, verbatim: `current-version='9.0&#x2B;'`
(i.e. 9.0+). No date stamp was present on the fetched page.

Purpose sentence, verbatim:

> "The dissect processor tokenizes incoming strings using defined patterns."

Official example, verbatim:

```yaml
processors:
 - dissect:
 tokenizer: "%{key1} %{key2} %{key3|convert_datatype}"
 field: "message"
 target_prefix: "dissect"
```

Field it reads. Setting `field`, verbatim:

> "(Optional) The event field to tokenize. Default is message ."

Setting `tokenizer`, verbatim:

> "The field used to define the dissection pattern. Optional convert datatype can be provided after the key using | as separator to convert the value from string to integer, long, float, double, boolean or ip."

Field names it writes. Setting `target_prefix`, verbatim:

> "(Optional) The name of the field where the values will be extracted. When an empty string is defined, the processor will create the keys at the root of the event. Default is dissect ."

By the example pattern the written names are key1, key2, key3 under the
target prefix (default `dissect`). No other field names are written by
this example.

Grok example on the same page: NONE. The fetched page shows no grok
processor example; "grok" appears only in navigation side-bar links
(e.g. /docs/reference/ingest-processor/grok-processor), not in the
processor body. The grok processor JSON is quoted under Q2 instead, from
the official ingest-processor page.

## Q2 — Elastic Agent / ingest pipelines

Page (dissect): heading "Dissect processor", URL
https://www.elastic.co/docs/reference/ingest-processor/dissect-processor
Page version marker, verbatim: `current-version='9.0&#x2B;'` (9.0+).

Purpose sentence, verbatim:

> "Similar to the Grok Processor , dissect also extracts structured fields out of a single text field within a document. However unlike the Grok Processor , dissect does not use Regular Expressions ."

Official processor JSON, verbatim:

```json
{
 "dissect": {
 "field": "message",
 "pattern" : "%{clientip} %{ident} %{auth} [%{@timestamp}] \"%{verb} %{request} HTTP/%{httpversion}\" %{status} %{size}"
 }
}
```

Settings table rows, verbatim: `field` — "The field to dissect";
`pattern` — "The pattern to apply to the field".

Page (grok): heading "Grok processor", URL
https://www.elastic.co/docs/reference/ingest-processor/grok-processor
Page version marker, verbatim: `current-version='9.0&#x2B;'` (9.0+).

Purpose sentence, verbatim:

> "Extracts structured fields out of a single text field within a document. You choose which field to extract matched fields from, as well as the grok pattern you expect will match."

Official processor JSON, verbatim:

```json
POST _ingest/pipeline/_simulate
{
 "pipeline": {
 "description" : "...",
 "processors": [
 {
 "grok": {
 "field": "message",
 "patterns": ["%{IP:client} %{WORD:method} %{URIPATHPARAM:request} %{NUMBER:bytes:int} %{NUMBER:duration:double}"]
 }
 }
 ]
 },
 "docs":[
 {
 "_source": {
 "message": "55.3.244.1 GET /index.html 15824 0.043"
 }
 }
 ]
}
```

Custom ingest pipeline sentence: NO such sentence exists on the fetched
integration page. Measured: grep for "no integration", "unknown format",
and parse/format variants over the fetched tutorial and the dissect/grok
pages returned no matching sentence. The closest sentence on the
integration page, heading "Transform data with custom ingest pipelines",
URL https://www.elastic.co/docs/reference/fleet/data-streams-pipeline-tutorial,
page version marker `current-version='9.0&#x2B;'`, verbatim:

> "This tutorial explains how to add a custom ingest pipeline to an Elastic Integration. Custom pipelines can be used to add custom data processing, like adding fields, obfuscate sensitive information, and more."

No elastic-agent.yml is quoted in this Finding; none was on any fetched
page.

## Q3 — Collector at v0.166.0

Prior Finding cited: findings-2026-12-08-otel-101-qsetH-logs-transform-operators.

### regex_parser operator example (Logs Transform README)

Page: heading "Logs Transform Processor", URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/logstransformprocessor/README.md

Status rows, verbatim: "| Stability     | [development]: logs   |" and
"| Distributions | [] |". Distribution-limit repeat, verbatim:

> "NOTE - This processor is experimental, with the intention that its functionality will be reimplemented in the [transform processor](../transformprocessor/README.md) in the future. For this reason, the processor is not included in the `contrib` distribution."

Example, verbatim:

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

So parse_from appears twice on that example: `body.time` and `body.sev`,
and the pattern is the regex line above. No pattern was added here.

### Processor in core/contrib (not experimental Logs Transform) that extracts named groups

YES. The Transform Processor. Page: heading "Transform Processor", URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md

Status row, verbatim: "| Distributions | [core], [contrib], [k8s] |" and
"| Stability     | [beta]: traces, metrics, logs   |".

Purpose sentence, verbatim:

> "The Transform Processor modifies telemetry based on configuration using the [OpenTelemetry Transformation Language](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl) (OTTL)."

OTTL function page, URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md

ExtractPatterns, verbatim:

> "`ExtractPatterns(target, pattern)`"

> "The `ExtractPatterns` Converter returns a `pcommon.Map` struct that is a result of extracting named capture groups from the target string. If not matches are found then an empty `pcommon.Map` is returned."

> "`target` is a Getter that returns a string. `pattern` is a regex string."

> "If `target` is not a string or nil `ExtractPatterns` will return an error. If `pattern` does not contain at least 1 named capture group then `ExtractPatterns` will error on startup."

ExtractPatterns example applied to a log body, verbatim:

> "`ExtractPatterns(log.body, \"^(?P<timestamp>\\\\w+ \\\\w+ [0-9]+:[0-9]+:[0-9]+) (?P<hostname>([A-Za-z0-9-_]+)) (?P<process>\\\\w+)(\\\\[(?P<pid>\\\\d+)\\\\])?: (?P<message>.*)$\")`"

ExtractGrokPatterns, verbatim:

> "`ExtractGrokPatterns(target, pattern, Optional[namedCapturesOnly], Optional[patternDefinitions])`"

> "The `ExtractGrokPatterns` Converter parses unstructured data into a format that is structured and queryable."

> "It returns a `pcommon.Map` struct that is a result of extracting named capture groups from the target string. If no matches are found then an empty `pcommon.Map` is returned."

> "- `pattern` is a grok pattern string."

ExtractGrokPatterns log-body example, verbatim:

> "`ExtractGrokPatterns(log.body, \"^(?P<timestamp>\\\\w+ \\\\w+ [0-9]+:[0-9]+:[0-9]+) (?P<hostname>([A-Za-z0-9-_]+)) (?P<process>\\\\w+)(\\\\[(?P<pid>\\\\d+)\\\\])?: (?P<message>.*)$\")`"

Conclusion on the distribution question: it is NOT only Logs Transform.
The core/contrib Transform Processor extracts named capture groups from
log.body with ExtractPatterns (regex) or ExtractGrokPatterns (grok).

### filelog receiver setting that reads a file of raw lines

Page: heading "File Log Receiver", URL
https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/receiver/filelogreceiver/README.md

Opening line, verbatim:

> "This receiver tails and parses logs from files."

Config-table row, verbatim: "`include` | required | A list of file glob
patterns that match the file paths to be read."

Example "Tailing a plaintext file", verbatim:

```yaml
receivers:
  file_log:
    include: [ /simple.log ]
    operators:
      - type: regex_parser
        regex: '^(?P<time>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) (?P<sev>[A-Z]*) (?P<msg>.*)$'
        timestamp:
          parse_from: attributes.time
          layout: '%Y-%m-%d %H:%M:%S'
        severity:
          parse_from: attributes.sev
```

Follow-up sentence, verbatim:

> "The above configuration will read logs from the \"simple.log\" file."

## Gaps

- Beats dissect page: no date stamp on the fetched HTML; version is the
  9.0+ marker only. The legacy /guide/en/beats/filebeat/current/dissect.html
  URL redirects to the same /docs/reference/beats/filebeat/dissect page.
- No Beats grok-processor page under /docs/reference/beats/filebeat/
  (grok and processor-grok both returned 404); Filebeat's on-page grok
  reference is the ingest-processor grok page quoted in Q2.
- The "custom pipeline parses a format no integration knows" sentence
  was not found on any fetched page; not invented.
- filelogreceiver README shows no bare include-only example without
  operators; the plaintext example above pairs include with a
  regex_parser operator block.
