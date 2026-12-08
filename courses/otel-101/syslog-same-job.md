# Same job: receive syslog, split the header, ship it

Course: OTEL 101. This page is ours. Every config block below is copied from the page named under it. A missing block means that page did not show the sample. No key was added to fill a gap.

Sources:

- [RFC 5424 and Logstash](https://viewer.untergeek.net/?id=findings-2026-12-08-syslog-rfc-logstash)
- [Beats, Agent, and Collector](https://viewer.untergeek.net/?id=findings-2026-12-08-syslog-beats-agent-collector)

## The job

Receive syslog. Split the header. Ship the event on.

The current message format is RFC 5424. It obsoletes RFC 3164. The header fields are TIMESTAMP, HOSTNAME, APP-NAME, PROCID, MSGID, and MSG. UDP is a separate RFC (5426). TLS is RFC 5425. Plain TCP framing is RFC 6587, and that RFC is Historic.

The four blocks below are the same job only as far as each page goes. Logstash's syslog input page does not name RFC 5424.

## Where the header lands

| RFC 5424 | Logstash syslog input | Beats syslog processor example | Collector syslog parser example |
| --- | --- | --- | --- |
| TIMESTAMP | `timestamp`, and the date must be RFC 3164 style or ISO 8601 | `@timestamp` | `timestamp` |
| HOSTNAME | not listed | `log.syslog.hostname` | `hostname` |
| APP-NAME | not listed | `log.syslog.appname` | `appname` |
| PROCID | not listed | `log.syslog.procid` | `proc_id` |
| MSGID | not listed | `log.syslog.msgid` | `msg_id` |
| MSG | the raw field defaults to `message`; the parsed body name is not listed | `message` | `message` |

## Logstash

Plugin v3.7.1, released 2025-03-04. The page says the input starts listeners on both TCP and UDP. Port default is 514. There is no TCP-or-UDP switch.

The page also says the input only supports RFC 3164 unless you supply a grok pattern, and the date format is still only RFC 3164 style or ISO 8601. No RFC 5424 setting, default, or example is on the page. This block does not split APP-NAME, PROCID, or MSGID.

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

`port => 514` is the documented default, written out so the listener is visible. The output block is the page's basic example.

## Beats

The Filebeat syslog input page shows this RFC 5424 TCP example. The same page says the input is deprecated since 8.14, and points at the syslog processor. The processor parses a field. It does not receive the socket. A full "TCP input plus syslog processor" sample is not on the pages quoted here, so it is not written below.

```yaml
filebeat.inputs:
- type: syslog
  format: rfc5424
  protocol.tcp:
    host: "localhost:9000"
```

Copied Elasticsearch output example. `https://myEShost:9200` is the page's placeholder.

```yaml
output.elasticsearch:
  hosts: ["https://myEShost:9200"]
```

The processor example writes `@timestamp`, `log.syslog.hostname`, `log.syslog.appname`, `log.syslog.procid`, `log.syslog.msgid`, and `message`.

## Elastic Agent

There is no integration named syslog. The current listeners are Custom TCP Logs (integration 2.3.1) and Custom UDP Logs (integration 2.5.1). Both pages say they support RFC 3164 and RFC 5424.

An integration is how this is added. That sentence is ours. The Fleet pages say a policy is one or more integrations, you configure the settings specific to the integration, and enrolled agents receive the update on the next check-in. Neither integration page shows a policy snippet or an `elastic-agent.yml`. That file is not invented here.

You still set, on the TCP page: Listen Address (default `localhost`), Listen Port (default `8080`), and Syslog Parsing when the data is RFC 3164 or RFC 5424. Framing is `delimiter` or `rfc6587`.

You do not hand-write the socket, the data stream, or the parse step. When Syslog Parsing is on, the integration embeds the syslog processor. The Agent ships the events, and the integration's ingest pipelines process them in Elasticsearch.

## Collector

Receiver README at Collector contrib v0.166.0. `protocol` is required. `rfc5424` is one of the options. The receiver parses. A processor is not required to tokenize. The example below is the TCP block from that README. It does not include a pipeline stanza. Configuring the receiver does not enable it. The pipeline listing is not in this example, so it is not added here.

```yaml
receivers:
  syslog:
    tcp:
      listen_address: "0.0.0.0:54526"
    protocol: rfc5424
```

The worked parse of a sample line writes `timestamp`, `hostname`, `appname`, `message`, and `proc_id` and `msg_id` when present.

Copied OTLP exporter example at the same tag. `otelcol2:4317` is the page's sample endpoint, not a default. The page says the exporter requires TLS unless the example turns that off.

```yaml
exporters:
  otlp/2:
    endpoint: otelcol2:4317
    tls:
      insecure: true
```
