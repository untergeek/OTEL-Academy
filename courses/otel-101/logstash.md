# Logstash: stated strengths and stated limits

Course: OTEL 101. Content may move later. Every claim below is quoted from an official Elastic page in [findings-2026-12-08-otel-101-logstash-strengths](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-logstash-strengths). Silence is not a weakness.

## What it is for

Logstash is an open source data collection engine with real-time pipelining. It can unify data from disparate sources and normalize it into destinations of your choice. The docs say its capabilities extend well beyond log collection.

The pipeline is inputs, then filters, then outputs. Codecs encode or decode on the way in or out so you do not need a separate filter for that step.

The How Logstash Works page names grok as the best way in Logstash to parse unstructured log data into something structured. It ships with 120 built-in patterns. Mutate renames, removes, replaces, and modifies fields. Drop removes an event. Clone copies one. GeoIP adds location for an IP address.

## Stated limits

- It requires Java 21. From 9.4.0, JDK 17 is not supported.
- Persistent queues are off by default (`queue.type: memory`). Set `persisted` to store the in-flight queue on disk. Inputs that cannot acknowledge receipt are not protected. A crash before the checkpoint, or a disk failure, can still lose data.
- Conditionals support `if`, `else if`, and `else`, and can be nested. An expression that errors stops event processing. The page does not say an `else` catches a filter failure.
- Exporting Logstash's own runtime metrics over OTLP is Preview since 9.5, and `otel.metrics.enabled` defaults to false.
- The Elasticsearch output cannot reshape events into ECS. You populate ECS fields in the pipeline. If `ilm_enabled` is true, `ilm_rollover_alias` does not support dynamic variable substitution. Mapping errors can lead to data loss.
- Authentication failure halts the pipeline. TLS must be enabled to talk to a secured Elasticsearch cluster.
- Do not use the multiline codec on the Beats input. Logstash fails to start. Handle multiline in Filebeat first. The multiline codec can also mix streams when an input supports multiple hosts, and can run out of memory if boundaries are wrong.
- File input is not thoroughly tested on remote filesystems such as NFS.
- HTTP input blocks or returns 429 when the queue is busy. The page says this behavior is not optimal and will change.
- HTTP output does not yet support codecs, and parallel execution does not guarantee order.
- Syslog input defaults to RFC3164. Time zone names (`z`) cannot be parsed by the date filter.
- Dissect is faster than grok and does not use regular expressions, but every key must be found or the event is not modified. Grok is the better choice when the line shape varies. Grok conversions are only `int` and `float`.
- GeoIP enrichment aborts if a City database has no latitude/longitude pair. If the database is not checked for 30 days after a EULA switch, enrichment stops.
- The deprecated `pipe` output was removed from the default bundle in 9.5.0. Pipelines that still use it fail to start.

## Not stated

No fetched page says Logstash as a product "does not" do a whole class of work beyond the plugin sentences above. Plugin support levels live on the Elastic Support Matrix, which was not read for this page.
