# Same job: split a line no built-in parser knows

Course: OTEL 101. This page is ours. The line below is made up. It is not CEF, syslog, or JSON. No built-in codec parses it.

Config keys are copied from the pages named under each block. The pattern string that matches this line is ours. It uses only the `%{name}` or `(?P<name>...)` syntax those pages show. A block that is missing was not on the quoted page.

The line:

```
ACME|2026-12-08T19:30:00Z|web-01|checkout|42|payment declined
```

Fields we want: a vendor token, a timestamp, a host, an application, a code, and the message.

Sources:

- [Logstash dissect and grok](https://viewer.untergeek.net/?id=findings-2026-12-08-logstash-custom-parse)
- [Beats, Agent, and Collector](https://viewer.untergeek.net/?id=findings-2026-12-08-custom-parse-beats-agent-collector)

## Logstash

Dissect filter v1.3.0, released 2026-03-26. The mapping is `field => value`. The delimiter sits in the value. A missing key is an error, and the original event is not modified.

The stdin input reads one line per event. The block below uses that input. The mapping string is ours.

```
input {
  stdin {
    id => "my_plugin_id"
  }
}

filter {
  dissect {
    mapping => {
      "message" => "%{vendor}|%{ts}|%{host}|%{app}|%{code}|%{msg}"
    }
  }
}

output {
  elasticsearch {
    hosts => "hostname"
    data_stream => "true"
  }
}
```

`hosts` and `data_stream` are the Elasticsearch output page's basic example. `hostname` is that page's placeholder.

Grok can do the same job. Its syntax is `%{SYNTAX:SEMANTIC}`. This page uses dissect because the line is delimited, not a regular expression.

## Beats

The Filebeat dissect processor reads `message` by default and writes the keys under `dissect` unless you set another prefix. The tokenizer string is ours. The keys around it are the page's example.

```yaml
processors:
  - dissect:
      tokenizer: "%{vendor}|%{ts}|%{host}|%{app}|%{code}|%{msg}"
      field: "message"
      target_prefix: "dissect"
```

Copied Elasticsearch output example. `https://myEShost:9200` is the page's placeholder.

```yaml
output.elasticsearch:
  hosts: ["https://myEShost:9200"]
```

The Filebeat dissect page does not show a grok processor. The written fields are `dissect.vendor`, `dissect.ts`, `dissect.host`, `dissect.app`, `dissect.code`, and `dissect.msg`.

## Elastic Agent

No integration page says a custom pipeline is how you parse a format no integration knows. The tutorial says a custom ingest pipeline can add custom data processing, like adding fields. No `elastic-agent.yml` is on those pages, so none is written here.

The parse step that is quoted is an ingest pipeline processor. You would not hand-write the shipper. You would attach this processor to the pipeline the integration already runs. The pattern string is ours. The JSON keys are the page's.

```json
{
  "dissect": {
    "field": "message",
    "pattern": "%{vendor}|%{ts}|%{host}|%{app}|%{code}|%{msg}"
  }
}
```

## Collector

Two quoted paths can take a user pattern. This page uses the one that ships in core and contrib.

The filelog receiver tails a file. Its plaintext example pairs `include` with a `regex_parser` operator. That operator is a user regex, not a CEF or syslog codec. The regex below is ours. The keys around it are the page's. `parse_from` on that example reads `attributes.time`, so this block follows that shape.

```yaml
receivers:
  filelog:
    include: [ /simple.log ]
    operators:
      - type: regex_parser
        regex: '^(?P<vendor>[^|]+)\|(?P<ts>[^|]+)\|(?P<host>[^|]+)\|(?P<app>[^|]+)\|(?P<code>[^|]+)\|(?P<msg>.*)$'
```

`/simple.log` is the page's sample path. The page's timestamp layout is `%Y-%m-%d %H:%M:%S`. That layout does not match this line, so the timestamp block is not copied.

Logs Transform can also run `regex_parser`. It is experimental and not in the contrib distribution. Do not use it for this example.

The Transform processor is in core and contrib. It can extract named groups from `log.body` with `ExtractPatterns`. A full processor block that calls that function is not in the quoted excerpt, so it is not assembled here. The call shape, with our pattern, is:

```
ExtractPatterns(log.body, "^(?P<vendor>[^|]+)\\|(?P<ts>[^|]+)\\|(?P<host>[^|]+)\\|(?P<app>[^|]+)\\|(?P<code>[^|]+)\\|(?P<msg>.*)$")
```

Copied OTLP exporter example. `otelcol2:4317` is the page's sample endpoint, not a default.

```yaml
exporters:
  otlp/2:
    endpoint: otelcol2:4317
    tls:
      insecure: true
```
