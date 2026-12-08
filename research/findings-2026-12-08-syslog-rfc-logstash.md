---
measured_utc: 2026-12-08T19:05:50Z
host: researcher
topic: syslog-rfc-logstash
doc_type: Finding
---

# RFC 5424 syslog format and Logstash syslog input + Elasticsearch output settings

Scope: Q1 RFC format + transport, Q2 Logstash syslog input page, Q3 Logstash Elasticsearch output page. Direct fetch only (no Firecrawl). RFC text from rfc-editor.org; Elastic docs from elastic.co. Quotes are verbatim from those primaries. No config key is invented and no sample is written that is not on the page.

## Q1 — Current IETF RFC for the syslog message format that superseded RFC 3164

- RFC: **RFC 5424, The Syslog Protocol** (March 2009), https://www.rfc-editor.org/rfc/rfc5424.txt
- Supersession (RFC 5424 header): `Obsoletes: 3164` and `This document obsoletes RFC 3164.`
- Top-level message grammar (RFC 5424 §6): `SYSLOG-MSG      = HEADER SP STRUCTURED-DATA [SP MSG]`

### HEADER field names (RFC 5424 §6, ABNF quoted verbatim)

`HEADER          = PRI VERSION SP TIMESTAMP SP HOSTNAME SP APP-NAME SP PROCID SP MSGID`

Expanded ABNF lines on the same page (§6):

- `PRI             = "<" PRIVAL ">"`
- `PRIVAL          = 1*3DIGIT ; range 0 .. 191`
- `VERSION         = NONZERO-DIGIT 0*2DIGIT`
- `HOSTNAME        = NILVALUE / 1*255PRINTUSASCII`
- `APP-NAME        = NILVALUE / 1*48PRINTUSASCII`
- `PROCID          = NILVALUE / 1*128PRINTUSASCII`
- `MSGID           = NILVALUE / 1*32PRINTUSASCII`
- `TIMESTAMP       = NILVALUE / FULL-DATE "T" FULL-TIME`
- `MSG             = MSG-ANY / MSG-UTF8` (with `MSG-UTF8 = BOM UTF-8-STRING` and `BOM = %xEF.BB.BF`)

Per-field names as the RFC labels them (subsection headings):

- §6.2.1 PRI, §6.2.2 VERSION, §6.2.3 TIMESTAMP, §6.2.4 HOSTNAME, §6.2.5 APP-NAME, §6.2.6 PROCID, §6.2.7 MSGID
- §6.2.2 VERSION: `This document uses a VERSION value of "1".`
- §6.2.3 TIMESTAMP: `The TIMESTAMP field is a formalized timestamp derived from [RFC3339].`
- §6.2.4 HOSTNAME: `The HOSTNAME field identifies the machine that originally sent the syslog message.`
- §6.2.5 APP-NAME: `The APP-NAME field SHOULD identify the device or application that originated the message.`
- §6.2.6 PROCID: `PROCID is a value that is included in the message, having no interoperable meaning, except that a change in the value indicates there has been a discontinuity in syslog reporting.`
- §6.2.7 MSGID: `The MSGID SHOULD identify the type of message.`

URL for this section: https://www.rfc-editor.org/rfc/rfc5424.txt (§6 pp.8-9 in the .txt, §6.2.1-6.2.7).

### TCP / UDP in RFC 5424 or in a separate transport RFC?

RFC 5424 §5 states the transport is NOT defined in the format RFC:

> `This document does not specify any transport layer protocol. Instead, it describes the format of a syslog message in a transport layer independent way. Syslog transports are defined in other documents. One such transport is defined in [RFC5426] and is consistent with the traditional UDP transport.`

RFC 5424 §5.1 Minimum Required Transport Mapping (quoted):

> `All implementations of this specification MUST support a TLS-based transport as described in [RFC5425].`
> `All implementations of this specification SHOULD also support a UDP-based transport as described in [RFC5426].`
> `It is RECOMMENDED that deployments of this specification use the TLS-based transport.`

Therefore plain TCP framing is not in RFC 5424 (and not a MUST/SHOULD mapping there). The separate transport RFCs are:

- **RFC 5426 — Transmission of Syslog Messages over UDP** (Standards Track, March 2009), https://www.rfc-editor.org/rfc/rfc5426.txt
- **RFC 5425 — Transport Layer Security (TLS) Transport Mapping for Syslog** (Standards Track, March 2009), https://www.rfc-editor.org/rfc/rfc5425.txt
- **RFC 6587 — Transmission of Syslog Messages over TCP** (Historic, April 2012), https://www.rfc-editor.org/rfc/rfc6587.txt — its status memo says: `This document is not an Internet Standards Track specification; it is published for the historical record.` and its IESG Note says: `The IESG does not recommend implementing or deploying syslog over plain tcp, which is described in this document, because it lacks the ability to enable strong security [RFC3365].` and `Implementation of the TLS transport [RFC5425] is recommended`

So: format = RFC 5424; UDP transport = RFC 5426; TLS transport = RFC 5425; plain-TCP framing = RFC 6587 (Historic).

## Q2 — Official Logstash syslog input page

- Heading: `Syslog input plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-syslog (fetched via the page's `.md` sibling https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-syslog.md)
- Plugin version and date quoted from the page: `- Plugin version: v3.7.1` `- Released on: 2025-03-04`
- `applies_to:` `Elastic Stack: Generally available`

Description sentences (quoted):

- `Read syslog messages as events over the network.`
- `By default, this input only supports RFC3164 syslog with some small modifications. However, some non-standard syslog formats can be read and parsed if a functional grok_pattern is provided. The date format is still only allowed to be RFC3164 style or ISO8601.`
- `Note: This input will start listeners on both TCP and UDP.`

Every setting on that page that selects TCP, UDP, port, RFC 5424, or a grok pattern — quoted with its page heading, value type, default, and description:

Because the description states both TCP and UDP listeners are started, and the settings table lists no separate `tcp`/`udp` boolean setting, the TCP/UDP selection on this page is the sentence above; there is no TCP/UDP boolean setting to quote. The settings that do exist:

- `host` — Value type is string — Default value is `0.0.0.0` — `The address to listen on.`
- `port` — Value type is number — Default value is `514` — `The port to listen on. Remember that ports less than 1024 (privileged ports) may require root to use.` (The page's `syslog_field` example uses `port => 12345`.)
- `grok_pattern` — Value type is string — Default value is `"<%{POSINT:priority}>%{SYSLOGLINE}"`. ECS-enabled default is `"<%{POSINT:[log][syslog][priority]:int}>%{SYSLOGLINE}"`. — `The default value should read and properly parse syslog lines which are fully compliant with RFC3164.` `You can override this value to parse non-standard lines with a valid grok pattern which will parse the received lines. If the line is unable to be parsed, the _grokparsefailure_sysloginput tag will be added.` `The grok pattern must provide a timestamp field. If the timestamp field is omitted, or is unable to be parsed as RFC3164 style or ISO8601, a _dateparsefailure tag will be added.`
- `syslog_field` — Value type is string — Default value is `"message"` — `Codecs process the data before the rest of the data is parsed. Some codecs, like CEF, put the syslog data into another field after pre-processing the data. Use this option in conjunction with the grok_pattern configuration to allow the syslog input plugin to fully parse the syslog data in this case.` Page example: `syslog_field => "syslog"` with `grok_pattern => "<%{POSINT:priority}>%{SYSLOGTIMESTAMP:timestamp} CUSTOM GROK HERE"`.
- `ecs_compatibility` — Supported values are `disabled`, `v1`, `v8` (the `v1`/`v8` sentence: `uses fields that are compatible with Elastic Common Schema (for example, [log][syslog][priority])`).
- `facility_labels` — Default value is `["kernel", "user-level", "mail", "system", "security/authorization", "syslogd", "line printer", "network news", "UUCP", "clock", "security/authorization", "FTP", "NTP", "log audit", "log alert", "clock", "local0", "local1", "local2", "local3", "local4", "local5", "local6", "local7"]` — `Labels for facility levels defined in RFC3164.`
- `severity_labels` — Default value is `["Emergency", "Alert", "Critical", "Error", "Warning", "Notice", "Informational", "Debug"]` — `Labels for severity levels defined in RFC3164.`
- `locale`, `timezone`, `proxy_protocol` (`Proxy protocol support, only v1 is supported at this time`), `use_labels` (`Use label parsing for severity and facility levels.`).

RFC 5424 on this page: **absent**. The page names only `RFC3164` (in `facility_labels`, `severity_labels`, `grok_pattern`, the description, and the link `For more information see the RFC3164 page`). No setting selects RFC 5424, and the page states no RFC 5424 default. Per the brief's rule: the setting names are quoted above and the RFC 5424 example is absent — no RFC 5424 sample is written here.

One sentence on which fields the input writes onto the event:

The page does not list a fixed event-field set in prose. The only field-writing sentences on the page are: `grok_pattern` The grok pattern must provide a `timestamp` field … a `_dateparsefailure` tag will be added; and Common options `add_field` Add a field to an event and `type` Add a `type` field to all events handled by this input. The named parsed field in the default pattern is `priority` (or `[log][syslog][priority]` when ECS compatibility is enabled), and `timestamp` is required of a custom pattern.

## Q3 — Official Logstash Elasticsearch output page

- Heading: `Elasticsearch output plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-elasticsearch (fetched via https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-elasticsearch.md)
- Plugin version and date quoted from the page: `- Plugin version: v12.1.6` `- Released on: 2026-07-06`
- `applies_to:` `Elastic Stack: Generally available`

Description sentence (quoted): `The Elasticsearch output plugin can store both time series datasets (such as logs, events, and metrics) and non-time series data in Elasticsearch.`

Authentication sentence (quoted verbatim): `Authentication to a secure Elasticsearch cluster is possible using one of the user/password, cloud_auth or api_key options.`

What the examples on the page actually show (quoted, no credentials invented):

Example: Basic default configuration (Data streams Examples):

```
output {
    elasticsearch {
        hosts => "hostname"
        data_stream => "true"
    }
}
```

Example: Customize data stream name (same section) adds `data_stream_type => "metrics"`, `data_stream_dataset => "foo"`, `data_stream_namespace => "bar"` (all with `hosts => "hostname"`).

Retry-policy example (quoted):

```
output {
  elasticsearch {
    hosts => ["localhost:9200"]
    dlq_custom_codes => [413] 
  }
}
```

Setting rows quoted for the minimum (hosts and auth/api-key settings the page shows):

- `hosts` — Value type is uri — Default value is `[//127.0.0.1]` — `Sets the host(s) of the remote instance. If given an array it will load balance requests across the hosts specified in the hosts parameter.` Page examples for the setting: `"127.0.0.1"`, `["127.0.0.1:9200","127.0.0.2:9200"]`, `["http://127.0.0.1"]`, `["https://127.0.0.1:9200"]`, `["https://127.0.0.1:9200/mypath"]` (If using a proxy on a subpath).
- `api_key` — Value type is password — There is no default value for this setting. — `Authenticate using Elasticsearch API key. Note that this option also requires SSL/TLS, which can be enabled by supplying a cloud_id, a list of HTTPS hosts, or by setting ssl_enabled => true.` `The format is id:api_key, where id and api_key are as returned by the Elasticsearch Create API key API. The base64-encoded form of that pair is also accepted, as is an Elastic Cloud API key (prefixed with essu_), which is used as-is.`
- `user` — Value type is string — There is no default value for this setting. — `Username to authenticate to a secure Elasticsearch cluster`
- `password` — Value type is password — There is no default value for this setting. — `Password to authenticate to a secure Elasticsearch cluster`
- `cloud_auth` — Value type is password — There is no default value for this setting. — `Cloud authentication string ("<username>:<password>" format) is an alternative for the user/password pair.`
- `cloud_id` — Value type is string — There is no default value for this setting. — `Cloud ID, from the Elastic Cloud web console. If set hosts should not be used.`
- `ssl_enabled` — Value type is boolean — There is no default value for this setting. — `Enable SSL/TLS secured communication to Elasticsearch cluster. Leaving this unspecified will use whatever scheme is specified in the URLs listed in hosts or extracted from the cloud_id. If no explicit protocol is specified plain HTTP will be used.`
- `index` — ECS Compatibility disabled: `"logstash-%{+yyyy.MM.dd}"`, ECS Compatibility enabled: `"ecs-logstash-%{+yyyy.MM.dd}"`.

Minimum-settings statements the page itself makes (quoted verbatim, so no setting is invented):

- `hosts => "hostname"` is the only setting in the page's `Example: Basic default configuration`.
- `Authentication to a secure Elasticsearch cluster is possible using one of the user/password, cloud_auth or api_key options.` (no single one is shown in that example)
- Serverless note on the same page: `Use API keys to access Elastic Cloud Serverless from Logstash. Any user-based security settings in your Elasticsearch output plugin configuration are ignored and may cause errors.`

No `user`, `password`, `cloud_auth`, or `api_key` value is shown in any example on the page, and none is invented here.

## Gaps

- RFC 5424/5425/5426/6587 are pinned by the fetched rfc-editor.org `.txt` headers (titles, dates, category/source lines); their IETF datatracker status pages were not fetched this session.
- The syslog input page carries no RFC 5424 name, default, or example (quoted above as absent-by-full-page-read); any RFC 5424 support claim beyond that would be inference and is not made.
- The Elasticsearch output page has no `## Examples` section; the quoted examples are the Data streams `Basic default configuration`, `Customize data stream name`, Retry-policy, and best-practices blocks named above.
- `findings-2026-12-08-otel-101-logstash-strengths` already quotes the syslog input's RFC3164-only sentence and the Elasticsearch output's plugin version (v12.1.6, 2026-07-06); those quotes are consistent here and not re-litigated.
