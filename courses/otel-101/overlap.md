# Where the stated strengths and limits meet

Course: OTEL 101. This page is ours. No official page compares Logstash, Elastic Agent/Beats, and the Collector in one place. Each row cites the Finding that quoted that side. A blank cell means that side's pages did not state the point.

Sources:

- [Logstash](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-logstash-strengths)
- [Agent and Beats](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-strengths-agent-beats)
- [Collector](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-strengths-collector)
- [Ingest pipelines and elastic_integration](https://viewer.untergeek.net/?id=findings-2026-12-08-beats-agent-processing-logstash-ingest)

## Overlapping strengths

| Job | Logstash | Agent / Beats | Collector |
| --- | --- | --- | --- |
| Move data toward a backend | Unifies sources and normalizes into destinations of your choice. | Beats ship to Elasticsearch or Logstash. Agent enrolls many hosts under one policy. | Receives, processes, and exports to one or more backends. |
| One deployable unit | One engine, plugin pipeline. | One Agent binary meant to cover several Beats. | One binary, agent or gateway. |
| Transform in the path | Filters, including grok, mutate, drop, geoip. The `elastic_integration` filter can load an ingest pipeline definition from Elasticsearch and run that pipeline inside Logstash. Only a pipeline wholly made of the supported processor subset. Requires an Elastic Enterprise subscription. | Shipper processors parse at the source. Ingest pipelines parse and enrich after the shipper, before indexing, so the host does not pay that cost. Fleet integrations ship with default ingest pipelines. Shipper processors run before ingest pipelines. | Processors transform, filter, and enrich. A statement can be gated by a condition. That is not a full if/else path. |

## Overlapping limits

| Pressure | Logstash | Agent / Beats | Collector |
| --- | --- | --- | --- |
| Load sheds data | HTTP input blocks or returns 429 when the queue is busy. Multiline codec can exhaust memory. | No end-user disk queue. Spooling to local disk is under consideration, not shipped. | After the retry window (default 5 minutes) the oldest queued data is dropped. In-memory queue is lost on crash. |
| Parsing is picky | Grok only converts `int` and `float`. Dissect does not modify the event if a key is missing. Multiline on the Beats input prevents startup. | Multiline must be handled in Filebeat before Logstash. | Logs Transform, which holds `regex_parser`, is experimental and not in the contrib distribution. The word grok is not on that operator list. |
| Shape of the data is your job | Elasticsearch output cannot reshape events into ECS. | Beat receivers emit ECS, not OTLP. Many dashboards expect ECS. | Attributes processor does not rename spans. OTel-native data skips curated ingest pipelines. |
| Not a full substitute | Java 21 required. OTLP self-monitoring is Preview and off by default. | Feature gaps remain. If the fit check fails, keep Beats. No managed tail-based sampling on the Elastic OpenTelemetry path. | Status is mixed. Not endorsed as a store. Third-party distributions are not validated. |

## What does not overlap

- Logstash alone, as stated: 120 grok patterns, and the explicit grok-versus-dissect rule.
- Agent alone, as stated: Fleet rollout, one policy for many hosts, and the caps and "no" rows in the Beats comparison table.
- Collector alone, as stated: fan-out blocking when one processor stalls, and the rule that configuring a component does not enable it.

Do not read a row as "use X instead of Y." No primary said that for all three.
