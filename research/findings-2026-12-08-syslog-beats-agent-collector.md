---
measured_utc: 2026-12-08T19:06:41Z
host: hermes-researcher
---

# Syslog receiving and shipping: Filebeat, Elastic Agent, OpenTelemetry Collector (quoted official settings)

Scope: quote only what the official pages show. No invented keys, no invented endpoints, no sample that is not on the page. Fetched directly with curl (no Firecrawl) on 2026-12-08.

## Q1. Filebeat syslog input (TCP and UDP), RFC 5424 selector, written fields, version, minimum Elasticsearch output

Primary: https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-syslog (fetched as `.md`; page `applies_to` says `Elastic Stack: Deprecated since 8.14`; HTML meta `product_version` is `9.0+`; page banner: `Deprecated in 8.14.0`). Also https://www.elastic.co/docs/reference/beats/filebeat/syslog (processor, for the field names the input page itself does not enumerate) and https://www.elastic.co/docs/reference/beats/filebeat/elasticsearch-output (the current output page; the guessed slug `filebeat-output-elasticsearch` 404s — do not cite it).

TCP and UDP receiving — the page says:

> The `syslog` input reads Syslog events as specified by RFC 3164 and RFC 5424, over TCP, UDP, or a Unix stream socket.

Example configurations shown on the page (verbatim):

```yaml
filebeat.inputs:
- type: syslog
  format: rfc3164
  protocol.udp:
    host: "localhost:9000"
```

```yaml
filebeat.inputs:
- type: syslog
  format: rfc5424
  protocol.tcp:
    host: "localhost:9000"
```

Deprecation banner on the same page:

> The syslog input is deprecated. Please use the [`syslog`](https://www.elastic.co/docs/reference/beats/filebeat/syslog) processor for processing syslog messages.

RFC 5424 selector — the `format` setting:

> The syslog variant to use, `rfc3164` or `rfc5424`. To automatically detect the format from the log entries, set this option to `auto`. The default is `rfc3164`.

Field names written — correction to the premise in the brief: the input page does NOT enumerate output field names (no `timestamp`/`hostname`/`app-name`/`program` list). The field names are stated on the linked `syslog` processor page (https://www.elastic.co/docs/reference/beats/filebeat/syslog), which the deprecation banner points to. That page says:

> The syslog processor parses RFC 3164 and/or RFC 5424 formatted syslog messages that are stored in a field. The processor itself does not handle receiving syslog messages from external sources. This is done through an input, such as the TCP input.

and its example output is:

```json
{
  "@timestamp": "2022-01-11T22:14:15.003Z",
  "log": {
    "syslog": {
      "priority": 165,
      "facility": {"code": 20, "name": "local4"},
      "severity": {"code": 5, "name": "Notice"},
      "hostname": "mymachine.example.com",
      "appname": "eventslog",
      "procid": "1024",
      "msgid": "ID47",
      "version": 1,
      "structured_data": {...}
    }
  },
  "message": "this is the message"
}
```

So the names are `@timestamp` for timestamp, `log.syslog.hostname` for hostname, `log.syslog.appname` for app name (not `app-name`, not `program`), and `message` for the message body, plus `log.syslog.priority`, `log.syslog.facility`, `log.syslog.severity`, `log.syslog.procid`, `log.syslog.msgid`, `log.syslog.version`, `log.syslog.structured_data`. The Fleet/Agent copy of the same processor (https://www.elastic.co/docs/reference/fleet/syslog-processor) shows the identical output shape and adds: `Certain integrations, when enabled through configuration, will embed the syslog processor to process syslog messages, such as Custom TCP Logs and Custom UDP Logs.`

Version/date pin: page frontmatter `applies_to: Elastic Stack: Deprecated since 8.14`; HTML meta `product_version` `9.0+`; processor page frontmatter says `Elastic Stack: Generally available` with no version number shown. Quote the deprecation as the version statement; do not quote a "current Filebeat version" that the page does not print.

Minimum Elasticsearch output settings the output page example actually shows (https://www.elastic.co/docs/reference/beats/filebeat/elasticsearch-output):

> The Elasticsearch output sends events directly to Elasticsearch using the Elasticsearch HTTP API.
> Example configuration:
> ```yaml
> output.elasticsearch:
>   hosts: ["https://myEShost:9200"]
> ```

That single `hosts` line is the whole minimum example. The next examples add only credentials on secured clusters (`username`/`password`, `api_key`, or `ssl.certificate`/`ssl.key`). Do not invent any other minimum setting.

## Q2. Elastic Agent: which current official integration receives syslog; integration as the default way; user vs integration settings; policy snippet

There is no integration literally named "syslog" in the current catalogue. The current official integrations that receive syslog are the two protocol listeners; both pages state RFC 3164 and RFC 5424 support.

Custom TCP Logs — https://www.elastic.co/docs/reference/integrations/tcp (Version 2.3.1, `Elastic Stack: Generally available since 9.4`):

> The Custom TCP Logs integration for Elastic enables you to collect raw TCP data from any source that can establish a TCP connection and transmit text-based data.
> Syslog standards: Supports devices compliant with `RFC 3164` (BSD syslog) and `RFC 5424` (The Syslog Protocol).
> This integration collects data by having an Elastic Agent listen on a specified TCP port. You'll configure the agent to act as a receiver for incoming TCP traffic.
> This integration includes the following data stream: `tcp.generic` ... If you enable Syslog parsing, additional ECS fields are populated from the syslog header.

Custom UDP Logs — https://www.elastic.co/docs/reference/integrations/udp (Version 2.5.1, `Elastic Stack: Generally available since 9.4`):

> The Custom UDP Logs integration for Elastic enables you to collect raw UDP data by listening on a specified UDP port using an Elastic Agent.
> Standard protocols: Support for RFC 3164 (BSD Syslog) and RFC 5424 (IETF Syslog) message formats.
> You use Elastic Agent to stream data from the syslog or log file receiver and ship the data to Elastic, where the system processes the events through the integration's ingest pipelines.

Integration as the default/configuration path — the pages do not contain the literal sentence "an integration is the default way to configure this", and the Fleet overview does not say it either. What the official pages do say, verbatim:

- Fleet overview (https://www.elastic.co/docs/reference/fleet): `Each agent has a single policy you can update to add integrations for new data sources` and `When you add an integration, you configure inputs for logs and metrics ... When you're done, you save the integration to an Elastic Agent policy. The next time enrolled agents check in, they receive the update.`
- Agent policies (https://www.elastic.co/docs/reference/fleet/agent-policy): `An Elastic Agent policy consists of one or more integrations that are applied to the agents enrolled in that policy.` and `Under **Configure integration**, configure the settings specific to the integration.`
- Integrations index (https://www.elastic.co/docs/reference/integrations): `An Elastic integration is a collection of assets that defines how to observe a specific product or service with the Elastic Stack.`

So: quote those lines; do not quote a "default way" sentence that is absent from these pages.

Settings the user still sets (TCP page, "Set up steps in Kibana", verbatim bullets):

- **Listen Address**: default `localhost` (use `0.0.0.0` for remote senders)
- **Listen Port**: default `8080`
- **Dataset Name**: default `tcp.generic`
- **Framing**: `delimiter` (default) or `rfc6587`; **Line Delimiter** default `\n`
- **Max Message Size**: default `20MiB`
- **Syslog Parsing**: enable when data is RFC3164/5424
- SSL **Certificate** / **Key** paths when using SSL, optional **Custom Ingest Pipeline** name
- UDP adds: **Read Buffer Size**, **Preserve Original Event** (`event.original`), **Timeout**, **Keep Null Values**, **Use the "logs" data stream**, **Syslog Options** (format/timezone YAML), **Custom configurations**, plus **Processors** at the Agent level

What the integration supplies (same pages, verbatim): the listening socket/input on the Agent, the `tcp.generic` / `udp.generic` data stream, automatically appended source metadata (`source.ip` and `source.port`), the embedded syslog processor when Syslog Parsing is enabled (Fleet processor page: `Certain integrations ... will embed the syslog processor`), and the integration's ingest pipelines used to process events server-side (`Elastic Agent is required to stream data from the TCP receiver and ship the data to Elastic, where the events will then be processed using the integration's ingest pipelines.`). User prerequisite they must supply outside Kibana: a running Elastic Agent enrolled in a Fleet policy, firewall rules allowing inbound traffic on the port, and the source device pointed at the Agent IP:port.

Policy snippet / standalone elastic-agent.yml: ABSENT. Neither the TCP nor the UDP integration page shows a policy snippet or a standalone `elastic-agent.yml` (grep for `elastic-agent.yml`, `inputs:`, `outputs:`, `fleet:` returns nothing on either page; the only `elastic-agent` occurrence is prose about the Agent). The configuration flow shown is Kibana: `Navigate to Management > Integrations in Kibana`, search, `Add Custom TCP Logs` / `Add Custom UDP Logs`, set the fields above, `Click Save and Continue` / select the **Agent Policy** and `Save and deploy changes`. Per the Fleet overview, standalone mode exists but `Standalone mode requires you to manually configure and manage the agent locally. It is recommended for advanced users only.` — no example file is shown on these pages. Say the example is absent; do not invent one.

## Q3. OpenTelemetry Collector syslog receiver (v0.166.0 README is the current pin), attributes, tokenization, minimum OTLP exporter

Version pin: `v0.166.0` is the latest `open-telemetry/opentelemetry-collector-contrib` release (`api.github.com/.../releases/latest` returned `v0.166.0`, published 2026-11-24). Sources below are the raw README at tag `v0.166.0` (official repo GitHub raw, not a mirror): `receiver/syslogreceiver/README.md` and its operator doc `pkg/stanza/docs/operators/syslog_parser.md`, plus the OTLP exporter README at the same tag in the core `open-telemetry/opentelemetry-collector` repo (`exporter/otlpexporter/README.md`).

Protocol and RFC — README opening line:

> Parses Syslogs received over TCP or UDP.

> `protocol` (required): The protocol to parse the syslog messages as. Options are `rfc3164`, `rfc5424`, and experimental `none`.

Unix-socket note: the README configures exactly two transports, `tcp` and `udp` (each with `listen_address` required); no unix-socket stanza is shown.

Attribute and field names — the receiver README itself defines the attributes on the entry; the worked example is in the `syslog_parser` operator doc at the same tag. Input `"body": "<34>Jan 12 06:30:00 1.2.3.4 apache_server: test message"` produces:

```json
{"timestamp": "2020-01-12T06:30:00Z", "body": {"appname": "apache_server", "facility": 4, "facility_text": "auth", "hostname": "1.2.3.4", "message": "test message", "msg_id": null, "priority": 34, "proc_id": null, "severity": 2}}
```

So: timestamp is the log record `timestamp` field (set by the parser; operator doc: `Timestamp parsing is handled automatically by this operator.`), hostname is the `hostname` attribute, app name is `appname`, message is the `message` field, plus `facility`, `facility_text`, `priority`, `severity`, `msg_id`, `proc_id` when present. README also states: `The SeverityNumber and SeverityText fields as well as the priority and facility attributes will not be set on the log record` when PRI is absent and `allow_skip_pri_header: true`.

Processor required to tokenize? No — the receiver itself parses. The `protocol` field is required and the syslog parser runs inside the receiver; no separate processor is required to tokenize. The README's `operators` field is optional (`[]`, "An array of operators") for follow-up operations. Separately, the UDP/TCP `one_log_per_packet` field says: `Skip log tokenization, set to true if logs contain one log per record and multiline is not used.` — i.e. tokenization is a receiver behaviour you can skip, not a processor you must add. Quote that line; do not claim a processor is required.

Example configurations shown on the README (verbatim):

TCP:
```yaml
receivers:
  syslog:
    tcp:
      listen_address: "0.0.0.0:54526"
    protocol: rfc5424
```

UDP:
```yaml
receivers:
  syslog:
    udp:
      listen_address: "0.0.0.0:54526"
    protocol: rfc3164
    location: UTC
```

Minimum OTLP exporter settings to a generic backend — OTLP gRPC exporter README at v0.166.0:

> The following settings are required: `endpoint` (no default): host:port to which the exporter is going to send OTLP trace data, using the gRPC protocol.

Example shown on the page (verbatim):

```yaml
exporters:
  otlp_grpc:
    endpoint: otelcol2:4317
    tls:
      cert_file: file.cert
      key_file: file.key
  otlp/2:
    endpoint: otelcol2:4317
    tls:
      insecure: true
```

Minimum is `endpoint` alone (the exporter `requires TLS` by default per the page: `By default, this exporter requires TLS` — the example shows the `tls` block with it, plus `timeout` default 5s). The endpoint in the example is `otelcol2:4317`; quote it as the example value — do not invent a different endpoint, and do not present `otelcol2:4317` as a generic default.

## Gaps

- Q1: the Filebeat syslog INPUT page does not list output field names; field names above are quoted from the linked syslog processor page the input page's deprecation banner names. No other field list was found on the input page (checked the `.md` source and the 8.19 guide page).
- Q2: no official page fetched contains the literal sentence "an integration is the default way to configure this" for Elastic Agent; the closest official statements are quoted. If the brief requires that exact sentence, record it as not found on the pages checked (Fleet overview, agent-policy, integrations index, TCP/UDP integration pages).
- Q2: no policy snippet and no standalone `elastic-agent.yml` example on the TCP/UDP integration pages — stated as absent, not invented.
- No Atlas recall doc was cited by the brief; none was reused.
