# Same job: receive syslog, split the header, ship it

Course: OTEL 101. This page is ours. Every config block below is copied from the page named under it. A missing block means that page did not show the sample. No key was added to fill a gap.

This page uses RFC 3164. That is the format the Logstash syslog input parses by default, and the format the Beats and Collector examples below select. RFC 5424 is newer. It is not the format on this page.

Sources:

- [Logstash syslog input](https://viewer.untergeek.net/?id=findings-2026-12-08-syslog-rfc-logstash)
- [Beats, Agent, and Collector](https://viewer.untergeek.net/?id=findings-2026-12-08-syslog-beats-agent-collector)
- [Logstash source host](https://viewer.untergeek.net/?id=findings-2026-12-08-logstash-syslog-source-host)
- [Logstash program field](https://viewer.untergeek.net/?id=findings-2026-12-08-logstash-syslog-program)

## The job

Receive RFC 3164 syslog. Split the header. Ship the event on.

Logstash listens on both TCP and UDP. The Beats and Collector samples below are the UDP examples those pages show for `rfc3164`.

## Where the header lands

The RFC 3164 text itself is not quoted here, so this table is only the field names the tool pages write.

| Field the pages name | Logstash syslog input | Beats syslog processor example | Collector parser example |
| --- | --- | --- | --- |
| timestamp | `timestamp`. The date must be RFC 3164 style or ISO 8601. | `@timestamp` | `timestamp` |
| host | Peer IP in `host` when ECS is off, or `[host][ip]` when ECS is on. Not a resolved name. Not named on the syslog plugin page. | `log.syslog.hostname` | `hostname` |
| application | `program` when ECS is off, or `[process][name]` when ECS is on. Not a field named application. | `log.syslog.appname` | `appname` |
| message | the raw field defaults to `message` | `message` | `message` |
| priority | `priority`, or `[log][syslog][priority]` when ECS compatibility is on | `log.syslog.priority` | `priority` |

The Collector worked example is a BSD-style line, `<34>Jan 12 06:30:00 1.2.3.4 apache_server: test message`. On that line, `proc_id` and `msg_id` are null.

## Logstash

Plugin v3.7.1, released 2025-03-04. The page says the input starts listeners on both TCP and UDP. Port default is 514. There is no TCP-or-UDP switch.

The default grok pattern is `<%{POSINT:priority}>%{SYSLOGLINE}`. The page says that default should parse lines that are fully compliant with RFC 3164. It must produce a `timestamp` field. `SYSLOGLINE` expands to a pattern that captures the program token as `program` when ECS is off, or `[process][name]` when ECS is on. An optional pid is `pid` or `[process][pid]`. No capture on that path is named application.

The source host is not on that page. Plugin v3.7.1 sets it from the socket peer address, and turns reverse lookup off. ECS off writes `host`. ECS on writes `[host][ip]`. The value is the peer IP. The plugin does not use the TCP input, so that input's source-name field does not apply.

Copied from the Elasticsearch output page (plugin v12.1.6, released 2026-07-06). `hostname` is the page's placeholder, not a host we chose. The page's basic example shows no user, password, or API key.

```
input {
  syslog {
    port => 514
  }
}

output {
  elasticsearch {
    hosts => "hostname"
    data_stream => "true"
  }
}
```

`port => 514` is the documented default, written out so the listener is visible. The output block is the page's basic example. Omitting `grok_pattern` keeps the RFC 3164 default.

## Beats

The Filebeat syslog input page shows this RFC 3164 UDP example. The same page says the input is deprecated since 8.14, and points at the syslog processor. The processor parses a field. It does not receive the socket. A full "UDP input plus syslog processor" sample is not on the pages quoted here, so it is not written below.

```yaml
filebeat.inputs:
- type: syslog
  format: rfc3164
  protocol.udp:
    host: "localhost:9000"
```

Copied Elasticsearch output example. `https://myEShost:9200` is the page's placeholder.

```yaml
output.elasticsearch:
  hosts: ["https://myEShost:9200"]
```

The processor example writes `@timestamp`, `log.syslog.hostname`, `log.syslog.appname`, `log.syslog.priority`, and `message`.

## Elastic Agent

There is no integration named syslog. The current listeners are Custom TCP Logs (integration 2.3.1) and Custom UDP Logs (integration 2.5.1). Both pages say they support RFC 3164 and RFC 5424. For this page, turn Syslog Parsing on for RFC 3164.

An integration is how this is added. That sentence is ours. The Fleet pages say a policy is one or more integrations, you configure the settings specific to the integration, and enrolled agents receive the update on the next check-in. Neither integration page shows a policy snippet or an `elastic-agent.yml`. That file is not invented here.

You still set, on the TCP page: Listen Address (default `localhost`), Listen Port (default `8080`), and Syslog Parsing. The UDP page adds a Syslog Options block for format and timezone. That block is named, not shown, so it is not copied here.

You do not hand-write the socket, the data stream, or the parse step. When Syslog Parsing is on, the integration embeds the syslog processor. The Agent ships the events, and the integration's ingest pipelines process them in Elasticsearch.

## Collector

Receiver README at Collector contrib v0.166.0. `protocol` is required. The example below is the UDP block from that README, with `protocol: rfc3164`. The receiver parses. A processor is not required to tokenize. The example does not include a pipeline stanza. Configuring the receiver does not enable it. The pipeline listing is not in this example, so it is not added here.

```yaml
receivers:
  syslog:
    udp:
      listen_address: "0.0.0.0:54526"
    protocol: rfc3164
    location: UTC
```

Copied OTLP exporter example at the same tag. `otelcol2:4317` is the page's sample endpoint, not a default. The page says the exporter requires TLS unless the example turns that off.

```yaml
exporters:
  otlp/2:
    endpoint: otelcol2:4317
    tls:
      insecure: true
```
