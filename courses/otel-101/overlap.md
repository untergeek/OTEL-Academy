# Where the stated strengths and limits meet

Course: OTEL 101. This page is ours. No official page compares Logstash, Elastic Agent/Beats, and the Collector in one place. Each row cites the Finding that quoted that side. A blank cell means that side's pages did not state the point.

Sources:

- [Logstash](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-logstash-strengths)
- [Agent and Beats](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-strengths-agent-beats)
- [Collector](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-strengths-collector)
- [Ingest pipelines and elastic_integration](https://viewer.untergeek.net/?id=findings-2026-12-08-beats-agent-processing-logstash-ingest)
- [Logstash queues and conditionals](https://viewer.untergeek.net/?id=findings-2026-12-08-logstash-persistent-queues-conditionals)
- [Collector enrich sources](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-enrich-processor-sources)
- [Logstash lookups](https://viewer.untergeek.net/?id=findings-2026-12-08-logstash-filter-enrichment-lookups)
- [Filter and processor catalogs](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-qset-g-catalog)
- [jdbc_static](https://viewer.untergeek.net/?id=findings-2026-12-08-logstash-jdbc-static)

## Overlapping strengths

| Job | Logstash | Agent / Beats | Collector |
| --- | --- | --- | --- |
| Move data toward a backend | Unifies sources and normalizes into destinations of your choice. | Beats ship to Elasticsearch or Logstash. Agent enrolls many hosts under one policy. | Receives, processes, and exports to one or more backends. |
| One deployable unit | One engine, plugin pipeline. | One Agent binary meant to cover several Beats. | One binary, agent or gateway. |
| Transform in the path | Filters, including grok, mutate, drop, geoip. The `elastic_integration` filter can load an ingest pipeline definition from Elasticsearch and run that pipeline inside Logstash. Only a pipeline wholly made of the supported processor subset. Requires an Elastic Enterprise subscription. | Shipper processors parse at the source. Ingest pipelines parse and enrich after the shipper, before indexing, so the host does not pay that cost. Fleet integrations ship with default ingest pipelines. Shipper processors run before ingest pipelines. | Processors transform, filter, and enrich. A statement can be gated by a condition. That is not a full if/else path. |
| Enrich from an outside source | `translate` replaces a field from a YAML, JSON, or CSV file, or from a hash. `dns` does a forward or reverse lookup. `geoip` adds location from a MaxMind file. Also named: `jdbc_streaming`, `jdbc_static`, `elasticsearch`, `http`, `memcached`, `threats_classifier`, `wurfl_device_detection`. | `add_kubernetes_metadata` annotates the event from the pod. `add_cloud_metadata` adds hosting-provider instance metadata. `dns` runs a DNS query. | Lookup reads a YAML or CSV file, key to value, and can do a DNS lookup. GeoIP appends location from a MaxMind file. Resource Detection appends host and cloud metadata from named detectors, not only Kubernetes and AWS. Kubernetes Attributes adds metadata from the Kubernetes API. |

## Overlapping limits

| Pressure | Logstash | Agent / Beats | Collector |
| --- | --- | --- | --- |
| Load sheds data | Persistent queues are off by default (`queue.type: memory`). When set to `persisted`, the in-flight queue is stored on disk. Inputs without an acknowledgement are not protected. A crash before the checkpoint, or a disk failure, can still lose data. | Beats can spool to local disk. Elastic Agent cannot. | Persistent queue is off unless `storage` is set. When set, there is no in-memory queue. A WAL still loses data if the disk fails. The default path is in-memory, and a crash then loses that queue. |
| Parsing is picky | Grok only converts `int` and `float`. Dissect does not modify the event if a key is missing. Conditionals support `if`, `else if`, and `else`, and can be nested, so a later branch can run on field values. An expression that errors stops processing. The conditionals page does not say an `else` catches a filter failure. | Multiline must be handled in Filebeat before Logstash. `drop_event`, `drop_fields`, and `include_fields` run only when a condition is fulfilled. That is a gate, not an if/else branch. | Logs Transform, which holds `regex_parser`, is experimental and not in the contrib distribution. The word grok is not on that operator list. A Transform statement can be gated by a condition. That is not a full if/else path. |
| Shape of the data is your job | Elasticsearch output cannot reshape events into ECS. | Beat receivers emit ECS, not OTLP. Many dashboards expect ECS. | Attributes processor does not rename spans. OTel-native data skips curated ingest pipelines. |
| Not a full substitute | Java 21 required. OTLP self-monitoring is Preview and off by default. | Feature gaps remain. If the fit check fails, keep Beats. No managed tail-based sampling on the Elastic OpenTelemetry path. | Status is mixed. Not endorsed as a store. Third-party distributions are not validated. |

## What does not overlap

- Logstash alone, as stated: 120 grok patterns, and the explicit grok-versus-dissect rule.
- Agent alone, as stated: Fleet rollout, one policy for many hosts, and the caps and "no" rows in the Beats comparison table.
- Collector alone, as stated: fan-out blocking when one processor stalls, and the rule that configuring a component does not enable it.

Do not read a row as "use X instead of Y." No primary said that for all three.
