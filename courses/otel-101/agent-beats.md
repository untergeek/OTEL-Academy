# Elastic Agent and Beats: stated strengths and stated limits

Course: OTEL 101. Content may move later. Quotes are from [findings-2026-12-08-otel-101-strengths-agent-beats](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-strengths-agent-beats). Silence is not a weakness.

## What they are for

Beats are open source data shippers. You install them on servers to send operational data to Elasticsearch, or through Logstash first. Separate Beats cover audit data, logs, availability, metrics, network traffic, and Windows event logs. The product page calls them lightweight, single-purpose shippers that can sit on servers, in containers, or as functions, and that emit Elastic Common Schema. If you need more processing, the Beats page says forward to Logstash. That is not the only post-shipper path. Official docs also say Elasticsearch ingest pipelines parse and enrich after the shipper, and Fleet integrations ship with default ingest pipelines. Shipper processors run before those pipelines.

Elastic Agent is one agent for logs, metrics, security data, and threat prevention. One policy can apply to many hosts. Fleet manages that policy from Kibana. The comparison page says a single binary is meant to provide the same functionality the various Beats provide today. From 9.2 the Agent runs an embedded OpenTelemetry Collector instead of separate Beats processes. From 9.5 that collector capability is built into Elastic Agent, with a curated set of components.

## Stated limits

- Some functionality gaps remain. The page says if the fit check fails, keep using Beats.
- Agent cannot send to Redis, File, or Console. Beats can.
- Input setting overrides are not configurable. Many general settings are internal and should not be modified. Agent does not support hints-based autodiscovery. Neither Fleet-managed nor standalone Agent lets an end user configure the internal disk queue. Global processors at policy level are under consideration.
- No secret keystore. Credentials sit in the agent policy. Beats can use a local keystore.
- One Agent per host, except distinct container volume mounts. It needs a writable filesystem and superuser permissions.
- Containers are Linux-only. An Agent in a container cannot be upgraded through Fleet.
- Standalone Agent in OTel mode cannot enroll into Fleet. Beat receivers emit ECS, not OTLP.
- Serverless: the restrictions page says 30,000 Fleet-managed Agents and 500 policies. The install page says 10 thousand Agents. Both sentences are quoted. They are not reconciled.
- Elastic OpenTelemetry has no managed tail-based sampling. Host network metrics are missing because of a contrib limit. Cumulative histograms are dropped. Delta sums are stored as gauges. The Elasticsearch exporter discards exemplars.
- Beats are configured only through YAML. You manage and upgrade them yourself. Two Filebeat inputs must not harvest the same path.

## Not stated

No fetched page labels Beats or Elastic Agent as experimental or beta products. Beats CPU and memory ceilings were not on the pages read.
