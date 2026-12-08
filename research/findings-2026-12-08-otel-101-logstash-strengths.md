---
measured_utc: 2026-12-08T16:14:58Z
host: researcher
topic: otel-101-logstash-strengths
doc_type: Finding
---

# OTEL 101 — Logstash stated strengths and stated limits (Logstash only)

Scope: Logstash only. No Agent/Beats, no Collector, no comparison between tools. This goes deeper than findings-2026-12-08-otel-qset-d on stated limits; it does not re-answer that finding. Primaries are current official Elastic Logstash docs, fetched 2026-12-08. Each quote names the page heading, the URL, and the version/date the page states. A strength or limit appears only when the page states it, or states a limitation, caveat, experimental/preview status, or does-not. Silence is never quoted as a weakness.

## Q1 — What the current official overview says Logstash is for, and stated strengths

### Page: Logstash
- Heading: `Logstash`
- URL: https://www.elastic.co/docs/reference/logstash
- Version/date the page states: frontmatter `applies_to:` `Elastic Cloud Serverless: Generally available` and `Elastic Stack: Generally available` (no numeric Logstash version or last-modified date on the page). Release-notes pin for the same period: https://www.elastic.co/docs/release-notes/logstash lists `9.6.0` with `9.5.7` (security release) before it; fetched 2026-12-08.
- Stated purpose sentences:
  - `Logstash is an open source data collection engine with real-time pipelining capabilities.`
  - `Logstash can dynamically unify data from disparate sources and normalize the data into destinations of your choice.`
  - `Cleanse and democratize all your data for diverse advanced downstream analytics and visualization use cases.`
  - `While Logstash originally drove innovation in log collection, its capabilities extend well beyond that use case.`
  - `Any type of event can be enriched and transformed with a broad array of input, filter, and output plugins, with many native codecs further simplifying the ingestion process.`
  - `Logstash accelerates your insights by harnessing a greater volume and variety of data.`

### Page: How Logstash Works
- Heading: `How Logstash Works`
- URL: https://www.elastic.co/docs/reference/logstash/how-logstash-works
- Version/date the page states: `applies_to:` `Elastic Cloud Serverless: Generally available` and `Elastic Stack: Generally available` (no numeric version; plugin pages linked from it carry their own `Plugin version:` / `Released on:` lines, quoted under Q2 and Q3).
- Stated pipeline shape:
  - `The Logstash event processing pipeline has three stages: inputs → filters → outputs. Inputs generate events, filters modify them, and outputs ship them elsewhere. Inputs and outputs support codecs that enable you to encode or decode the data as it enters or exits the pipeline without having to use a separate filter.`
- Stated filter strengths:
  - `grok`: `parse and structure arbitrary text. Grok is currently the best way in Logstash to parse unstructured log data into something structured and queryable. With 120 patterns built-in to Logstash, it’s more than likely you’ll find one that meets your needs!`
  - `mutate`: `perform general transformations on event fields. You can rename, remove, replace, and modify fields in your events.`
  - `drop`: `drop an event completely, for example, _debug_ events.`
  - `clone`: `make a copy of an event, possibly adding or removing fields.`
  - `geoip`: `add information about geographical location of IP addresses (also displays amazing charts in Kibana!)`

### Page: Logstash Plugins
- Heading: `Logstash Plugins`
- URL: https://www.elastic.co/docs/reference/logstash/plugins
- Version/date the page states: `applies_to:` `Elastic Stack: Generally available` (no numeric version).
- Stated plugin roles:
  - `Logstash has a rich collection of input, filter, codec, and output plugins.`
  - Input plugins: `enable a specific source of events to be read by Logstash.`
  - Filter plugins: `perform intermediary processing on an event. Filters are often applied conditionally depending on the characteristics of the event.`
  - Codec plugins: `change the data representation of an event. Codecs are essentially stream filters that can operate as part of an input or output.`
  - Output plugins: `send event data to a particular destination. Outputs are the final stage in the Logstash event pipeline.`
  - Support pointer (stated on the page): `Check out the [Elastic Support Matrix] to see which plugins are supported at various levels.` (link target https://www.elastic.co/support/matrix#matrix_logstash_plugins)

### Page: Plugin index tables (each table row gives a one-line stated purpose; only the functions named in Q1/Q2 are listed here)
- `Input plugins` — https://www.elastic.co/docs/reference/logstash/plugins/input-plugins (`applies_to:` `Elastic Stack: Generally available`)
- `Filter plugins` — https://www.elastic.co/docs/reference/logstash/plugins/filter-plugins (`applies_to:` `Elastic Stack: Generally available`)
- `Output plugins` — https://www.elastic.co/docs/reference/logstash/plugins/output-plugins (`applies_to:` `Elastic Stack: Generally available`)
- `Codec plugins` — https://www.elastic.co/docs/reference/logstash/plugins/codec-plugins (`applies_to:` `Elastic Stack: Generally available`)
- Index-table purpose rows quoted under Q3 are the Descriptions below; the index description cells agree with each plugin page's `## Description` opening sentence.

## Q2 — Stated limitations, caveats, experimental status, unsupported cases, and does-not sentences

### Runtime requirement (stated)
- Heading: `Getting started with Logstash` → `Java (JVM) version`
- URL: https://www.elastic.co/docs/reference/logstash/getting-started-with-logstash
- Version/date the page states: `applies_to:` `Elastic Cloud Serverless: Generally available`, `Elastic Stack: Generally available`.
- Quote: `Logstash requires Java 21.`
- Corroborating stated limit (breaking-changes page, heading `Logstash breaking changes`, URL https://www.elastic.co/docs/release-notes/logstash/breaking-changes, no numeric version on the page frontmatter; fetched 2026-12-08): under `9.4.0` → `JDK17 not supported`: `JDK 21 is now the minimum version of the JDK required to run Logstash. This release upgrades JRuby from 9.x to 10.x, which requires JDK 21 or later.`

### OpenTelemetry monitoring export is Preview (stated)
- Heading: `Monitoring Logstash with OpenTelemetry`
- URL: https://www.elastic.co/docs/reference/logstash/monitoring-with-opentelemetry
- Version/date the page states (frontmatter): `applies_to:` `Elastic Cloud Serverless: Preview`, `Elastic Stack: Preview since 9.5`.
- Quote: `Logstash can export metrics to any OpenTelemetry Protocol (OTLP) compatible backend, like Elastic, Prometheus, and others.`
- Quote (overview): `The OpenTelemetry metrics exporter sends Logstash runtime metrics directly using the OpenTelemetry Protocol (OTLP). This provides a standardized way to collect and export metrics without requiring an intermediate collector, though you can also route metrics through an OpenTelemetry Collector if needed.`
- Setting floor (same page): default `otel.metrics.enabled` = `false`; an operator must set it to `true` to use the feature.

### Elasticsearch output plugin: stated cannot / must / known-issue
- Heading: `Elasticsearch output plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-elasticsearch
- Version/date the page states: `- Plugin version: v12.1.6` `- Released on: 2026-07-06` (`Stack`).
- Cannot sentence (quoted verbatim): `This plugin will persist events to Elasticsearch in the shape produced by your pipeline, and _cannot_ be used to re-shape the event structure into a shape that complies with ECS. To produce events that fully comply with ECS, you will need to populate ECS-defined fields throughout your pipeline definition.`
- Gate sentence (quoted verbatim): `[ECS compatibility] must be enabled (set to `v1` or `v8`) for data streams to work properly.`
- Known issue (quoted verbatim): `The logstash-output-elasticsearch hosts setting on Serverless defaults the port to 9200 when omitted. Set the value to port :443 instead.` (heading `Known issue for Logstash to Elasticsearch Serverless`).
- Serverless differences (stated on the same page, includes failure sentence): `Use **API keys** to access Elastic Cloud Serverless from Logstash. Any user-based security settings in your [Elasticsearch output plugin] configuration are ignored and may cause errors.` and `- The Index lifecycle management (ILM) feature does not apply for Elasticsearch Serverless. Any ILM settings in your plugin configuration are ignored and may cause errors.`
- Encoding caveat (quoted verbatim): `This plugin transmits events to Elasticsearch using a JSON API, and therefore requires that all string values in events to be valid UTF-8. When a string value on an event contains one or more byte sequences that are not valid in UTF-8, each offending byte sequence is replaced with the UTF-8 replacement character (`\uFFFD`).`
- Dynamic-variable-substitution limit (quoted verbatim): `You cannot use dynamic variable substitution when `ilm_enabled` is `true` and when using `ilm_rollover_alias`.` and `ilm_rollover_alias` does NOT support dynamic variable substitution as `index` does.`
- Data-loss caveat (quoted verbatim): `Mapping (404) errors from Elasticsearch can lead to data loss. Unfortunately mapping errors cannot be handled without human intervention and without looking at the field that caused the mapping mismatch.`
- ILM floor (quoted verbatim): `- The ILM feature requires plugin version `9.3.1` or higher.` and `- This feature requires an Elasticsearch instance of 6.6.0 or higher with at least a Basic license`.

### Secure connection page: stated musts (failure behavior announced in advance)
- Heading: `Secure your connection to Elasticsearch`
- URL: https://www.elastic.co/docs/reference/logstash/secure-connection
- Version/date the page states: `applies_to:` `Elastic Cloud Serverless: Generally available`, `Elastic Stack: Generally available`.
- Quotes:
  - `Elasticsearch clusters are secured by default (starting in 8.0). You need to configure authentication credentials for Logstash in order to establish communication. Logstash throws an exception and the processing pipeline is halted if authentication fails.`
  - `Security is enabled by default on the Elasticsearch cluster (starting in 8.0). You must enable TLS/SSL in the Elasticsearch output section of the Logstash configuration in order to allow Logstash to communicate with the Elasticsearch cluster.`
  - Serverless caveat (quoted verbatim): `as it does not support native user authentication.`

### Beats input plugin: stated multiline prohibition (startup failure)
- Heading: `Beats input plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-beats
- Version/date the page states: `- Plugin version: v7.0.16` `- Released on: 2026-12-07`.
- Quote: `If you are shipping events that span multiple lines, you need to use the [configuration options available in Filebeat] to handle multiline events before sending the event data to Logstash. You cannot use the [Multiline codec plugin] to handle multiline events. Doing so will result in the failure to start Logstash.`
- Related stated risk (quoted verbatim): `Be sure that heap and direct memory combined does not exceed the total memory available on the server to avoid an OutOfDirectMemoryError`.
- Succession note on the same page (stated, not a limit): `The input-elastic_agent plugin is the next generation of the input-beats plugin. They currently share code and a [common codebase].` (This answers Beats only as a Logstash input; it is not compared to anything.)

### Multiline codec: stated do-not-use case
- Heading: `Multiline codec plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-codecs-multiline
- Version/date the page states: `- Plugin version: v3.1.2` `- Released on: 2024-04-25`.
- Quote: `If you are using a Logstash input plugin that supports multiple hosts, such as the [beats input plugin], you should not use the multiline codec to handle multiline events. Doing so may result in the mixing of streams and corrupted event data. In this situation, you need to handle multiline events before sending the event data to Logstash.`
- Out-of-memory caveat on the settings (quoted verbatim): `The accumulation of events can make logstash exit with an out of memory error if event boundaries are not correctly defined.` (stated for both `max_bytes`, default `"10 MiB"`, and `max_lines`, default `500`).

### File input plugin: stated untested territory
- Heading: `File input plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-file
- Version/date the page states: `- Plugin version: v4.4.8` `- Released on: 2026-11-25`.
- Quote (heading `Reading from remote network volumes`): `The file input is not thoroughly tested on remote filesystems such as NFS, Samba, s3fs-fuse, etc, however NFS is occasionally tested.` and `Read mode might not be suitable for remote filesystems as the file size at discovery on the client side may not be the same as the file size on the remote side due to latency in the remote to client copy process.`

### Elasticsearch input plugin: stated Technical Preview
- Heading: `Elasticsearch input plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-elasticsearch
- Version/date the page states: `- Plugin version: v5.3.2` `- Released on: 2026-07-03`.
- Quote (heading `Tracking a field’s value across runs`): `**Technical Preview: Tracking a field’s value**` and `The feature that allows tracking a field’s value across runs is in _Technical Preview_. Configuration options and implementation details are subject to change in minor releases without being preceded by deprecation warnings.`

### HTTP input plugin: stated sub-optimal blocking behavior
- Heading: `Http input plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-http
- Version/date the page states: `- Plugin version: v4.3.1` `- Released on: 2026-12-07`.
- Quote (heading `Blocking Behavior`): `This plugin will block if the Logstash queue is blocked and there are available HTTP input threads. This will cause most HTTP clients to time out. Sent events will still be processed in this case. This behavior is not optimal and will be changed in a future release. In the future, this plugin will always return a 429 if the queue is busy, and will not time out in the event of a busy queue.`
- Backpressure sentence on the same page: `The HTTP protocol doesn’t deal well with long running requests. This plugin will either return a 429 (busy) error when Logstash is backlogged, or it will time out the request.`

### HTTP output plugin: stated no-codec and ordering caveats
- Heading: `Http output plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-http
- Version/date the page states: `- Plugin version: v6.0.1` `- Released on: 2026-03-12`.
- Quotes: `Additionally, note that when parallel execution is used strict ordering of events is not guaranteed!` and `Beware, this gem does not yet support codecs. Please use the _format_ option for now.`

### Syslog input plugin: stated standards-only default
- Heading: `Syslog input plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-syslog
- Version/date the page states: `- Plugin version: v3.7.1` `- Released on: 2025-03-04`.
- Quote: `By default, this input only supports RFC3164 syslog with some small modifications. However, some non-standard syslog formats can be read and parsed if a functional grok_pattern is provided. The date format is still only allowed to be RFC3164 style or ISO8601.`

### Grok vs Dissect: stated selection rule (stated on both pages, quoted once here)
- Headings: `Grok filter plugin` (URL https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-grok, `- Plugin version: v4.4.4`, `- Released on: 2026-02-11`) and `Dissect filter plugin` (URL https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-dissect, `- Plugin version: v1.3.0`, `- Released on: 2026-03-26`).
- Quote (both pages state the same sentences): `Dissect differs from Grok in that it does not use regular expressions and is faster. Dissect works well when data is reliably repeated. Grok is a better choice when the structure of your text varies from line to line.`
- Dissect failure sentence: `All keys must be found and extracted for tokenization to be successful. If one or more keys cannot be found, an error occurs and the original event is not modified.` (Dissect page, `## Description`)
- Grok data-type limit (quoted verbatim, Grok page `## Grok Basics`): `Currently the only supported conversions are `int` and `float`.`

### Date filter plugin: stated defaults and unparsable formats
- Heading: `Date filter plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-date
- Version/date the page states: `- Plugin version: v3.2.1` `- Released on: 2026-05-07`.
- Quotes: `The date filter is used for parsing dates from fields, and then using that date or timestamp as the logstash timestamp for the event. Timestamp is stored with millisecond precision. Set `precision => "ns"` to preserve nanoseconds.` and `By default, the custom formats use the deprecated [joda-time] library for parsing and timestamp is stored with millisecond precision.`
- Unparsable-format sentence (quoted verbatim): `z`: time zone names. **Time zone names (`z`) cannot be parsed.**`

### GeoIP filter plugin: stated enrichment abort and staleness behavior
- Heading: `Geoip filter plugin`
- URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-geoip
- Version/date the page states: `- Plugin version: v8.0.0` `- Released on: 2026-02-13`.
- Quote (heading `Details`): `When using a City database, the enrichment is aborted if no latitude/longitude pair is available.`
- License-driven staleness behavior (quoted verbatim): `After Logstash has switched to a EULA licensed database, the geoip filter will stop enriching events in order to maintain compliance if Logstash fails to check for database updates for 30 days. Events will be tagged with `_geoip_expired_database` tag to facilitate the handling of this situation.`

### Breaking changes (stated removed / no-longer-supported)
- Heading: `Logstash breaking changes`
- URL: https://www.elastic.co/docs/release-notes/logstash/breaking-changes
- Version/date the page states: on-page section headings `9.5.0`, `9.4.0`, `9.0.0` (covered against Logstash 9.6.0 release notes fetched 2026-12-08; see Q1 version pin).
- Quotes:
  - `9.5.0`: `The deprecated concurrency :legacy output mode has been removed. This mode was superseded by concurrency :single and concurrency :shared in Logstash 6.x.`
  - `9.5.0`: `The logstash-output-pipe plugin is no longer included in the default Logstash plugin bundle. Pipelines that use output { pipe { ... } } will fail to start after upgrading.`
  - `9.5.0` Kafka: `The partitioner options default and uniform_sticky have been removed.`
  - `9.0.0`: `We’ve removed deprecated SSL settings in some Logstash plugins, and have replaced them with updated settings. If your plugin configuration contains any of these obsolete options, the plugin may fail to start.`

## Q3 — Quoted material sufficient for about two pages (functions named, no full plugin inventory)

The plugins named below are exactly the functions needed for the two-page brief: the pipeline stages named in `How Logstash Works` (inputs, filters, outputs, codecs), plus the Beats input because the Beats page as a Logstash input carries the multiline prohibition, and the Elasticsearch output because the stated cannot/must sentences live there. Each entry gives the page heading, URL, the plugin `Plugin version:` and `Released on:` lines, and the stated purpose sentence (the `## Description` first sentence, kept verbatim).

### Inputs (each: heading + URL + plugin version + stated description)
- `File input plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-file — `Plugin version: v4.4.8`, `Released on: 2026-11-25` — `Stream events from files, normally by tailing them in a manner similar to tail -0F but optionally reading them from the beginning.`
- `Syslog input plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-syslog — `Plugin version: v3.7.1`, `Released on: 2025-03-04` — `Read syslog messages as events over the network.`
- `Redis input plugin` (index row verified; per-plugin page not fetched this run — GAP: purpose taken from the index table only) — https://www.elastic.co/docs/reference/logstash/plugins/input-plugins — `Reads events from a Redis instance`.
- `Beats input plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-beats — `Plugin version: v7.0.16`, `Released on: 2026-12-07` — `This input plugin enables Logstash to receive events from the Beats framework.`
- `Tcp input plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-tcp — `Plugin version: v7.0.15`, `Released on: 2026-09-15` — `Read events over a TCP socket.`
- `Elasticsearch input plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-elasticsearch — `Plugin version: v5.3.2`, `Released on: 2026-07-03` — `Read from an Elasticsearch cluster, based on search query results.`
- `Http input plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-http — `Plugin version: v4.3.1`, `Released on: 2026-12-07` — `Using this input you can receive single or multiline events over http(s).`
- `Stdin input plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-stdin — `Plugin version: v3.4.0`, `Released on: 2021-08-04` — `Read events from standard input.`

### Filters
- `Grok filter plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-grok — `Plugin version: v4.4.4`, `Released on: 2026-02-11` — `Parse arbitrary text and structure it.`
- `Dissect filter plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-dissect — `Plugin version: v1.3.0`, `Released on: 2026-03-26` — `The Dissect filter plugin tokenizes incoming strings using defined patterns. It extracts unstructured event data into fields using delimiters.`
- `Mutate filter plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-mutate — `Plugin version: v3.6.0`, `Released on: 2026-03-26` — `The mutate filter allows you to perform general mutations on fields. You can rename, replace, and modify fields in your events.`
- `Date filter plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-date — `Plugin version: v3.2.1`, `Released on: 2026-05-07` — `The date filter is used for parsing dates from fields, and then using that date or timestamp as the logstash timestamp for the event.`
- `Geoip filter plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-geoip — `Plugin version: v8.0.0`, `Released on: 2026-02-13` — `The GeoIP filter adds information about the geographical location of IP addresses, based on data from the MaxMind GeoLite2 databases.`
- `Clone filter plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-clone — `Plugin version: v4.2.0`, `Released on: 2021-11-10` — `The clone filter is for duplicating events.`
- `Drop filter plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-drop — `Plugin version: v3.0.5`, `Released on: 2017-11-07` — `Drops everything that gets to this filter.`

### Outputs
- `Elasticsearch output plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-elasticsearch — `Plugin version: v12.1.6`, `Released on: 2026-07-06` — `The Elasticsearch output plugin can store both time series datasets (such as logs, events, and metrics) and non-time series data in Elasticsearch.` (preceded by: `Elasticsearch provides near real-time search and analytics for all types of data.`)
- `File output plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-file — `Plugin version: v4.3.0`, `Released on: 2020-04-27` — `This output writes events to files on disk.`
- `Http output plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-http — `Plugin version: v6.0.1`, `Released on: 2026-03-12` — `This output lets you send events to a generic HTTP(S) endpoint.`
- `Redis output plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-redis — `Plugin version: v5.2.0`, `Released on: 2024-06-04` — `This output will send events to a Redis queue using RPUSH.`

### Codecs
- `Json codec plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-codecs-json — `Plugin version: v3.1.1`, `Released on: 2022-10-03` — `This codec may be used to decode (via inputs) and encode (via outputs) full JSON messages.` (plus: `If you are streaming JSON messages delimited by \n then see the json_lines codec.`)
- `Multiline codec plugin` — https://www.elastic.co/docs/reference/logstash/plugins/plugins-codecs-multiline — `Plugin version: v3.1.2`, `Released on: 2024-04-25` — `The multiline codec will collapse multiline messages and merge them into a single event.` (plus the stated original goal: `The original goal of this codec was to allow joining of multiline messages from files into a single event.`)
- Codec-role sentence from the Plugins index (stated above under Q1): `change the data representation of an event. Codecs are essentially stream filters that can operate as part of an input or output.`

## Gaps

- No general `Logstash does not ...` sentence about the pipeline itself was found on the overview page or `How Logstash Works`; every does-not/cannot/must located in this session is quoted above next to its owning plugin. In particular, no primary fetched states a dependency-on-JVM beyond `Logstash requires Java 21`, and no primary fetched states a plaintext/unsecured-connection limitation outside the `must enable TLS/SSL` sentence quoted under Secure your connection to Elasticsearch.
- No primary fetched states a limit on the number of plugins or a statement that any whole plugin class is unsupported. Support level per plugin is defined only by pointer on the Plugins page: `Check out the [Elastic Support Matrix] to see which plugins are supported at various levels.` (https://www.elastic.co/support/matrix#matrix_logstash_plugins). The matrix itself was not read this session (no claim drawn from it beyond the pointer).
- Redis input/plugin page was verified via the input-plugins index table only; its per-plugin page was not fetched. Gaps-covered per record rule.
- No Unversioned-page numeric version: overview, how-it-works, and plugins pages state `applies_to:` availability only (`Generally available`); the numeric Logstash version shown in this finding comes from the release-notes page (`9.6.0`), not from those pages.
- `findings-2026-12-08-otel-qset-d` is not re-answered; any sentence already quoted there (overview sentences, pipeline sentence, OTLP metrics-export sentences) is repeated here only because this finding's brief requires a standalone Logstash-only strengths/limits page per rule, not as a re-answer.
