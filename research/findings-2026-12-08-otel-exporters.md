---
measured_utc: 2026-12-08T15:26:16Z
host: hermes-researcher
topic: otel-101-exporters
doc_type: Finding
---
# OTEL 101 — Configuring a Collector exporter (official docs, pinned)

Scope is Exporters only. Sources measured 2026-12-08 from
https://opentelemetry.io/docs/collector/ and the official repo
https://github.com/open-telemetry/opentelemetry-collector (exporter/README.md,
exporterhelper/README.md, otlpexporter/README.md, otlphttpexporter/README.md at main
as fetched 2026-12-08). Page footer dates and headings are quoted as printed.
No Logstash/Beats/Elastic Agent comparison. No contrib inventory.

## Q1 — What the docs say an exporter is, and what it does not do

- Heading `Exporters` (https://opentelemetry.io/docs/collector/configuration/ ,
  page footer `Last modified October 23, 2026`): `Exporters send data to one or
  more backends or destinations. Exporters can be pull or push based, and may
  support one or more data sources.` Claim: an exporter is defined here by
  destination sending, pull/push form, and data-source support.
- Heading `Exporters` (https://opentelemetry.io/docs/collector/architecture/ ,
  footer `Last modified March 14, 2026`): `Exporters typically forward the data
  they get to a destination on a network, but they can also send the data
  elsewhere. For example, debug exporter writes the telemetry data to the
  logging destination.` Claim: the network destination is typical, not required.
- Heading `General Information`
  (https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/main/exporter/README.md ):
  `An exporter defines how the pipeline data leaves the collector.` Claim: the
  exporter owns the exit point from the pipeline.
- What it does not do, per those pages: process or transform pipeline data
  before export. The architecture page assigns transform to processors:
  `A set of exporters which get the data from processors and send it outside
  the Collector.` (https://opentelemetry.io/docs/collector/architecture/ )
  No page states a shared capability list beyond pull/push + data sources.

## Q2 — Where it is configured: top-level key, instances, pipeline syntax

- Heading `Exporters` (same configuration page, 2026-10-23): `Each key within the
  exporters section defines an exporter instance, The key follows the type/name
  format, where type specifies the exporter type (e.g., otlp, kafka,
  prometheus), and name (optional) can be appended to provide a unique name for
  multiple instance of the same type.` Top-level key: `exporters:`.
- Heading `Configuring Exporters` (exporter README): `Exporters are configured
  via YAML under the top-level exporters tag.` and `An exporter instance is
  referenced by its full name in other parts of the config, such as in
  pipelines. A full name consists of the exporter type, '/' and the name appended
  to the exporter type in the configuration. All exporter full names must be unique.`
  Verbatim fragment (from the docs, not invented):
  ```yaml
  exporters:
    exampleexporter:
      endpoint: 1.2.3.4:8080
    exampleexporter/settings:
      endpoint: 0.0.0.0:9211
  ```
- Pipeline reference (exporter README): `Exporters are enabled upon being added
  to a pipeline.` Verbatim fragment:
  ```yaml
  service:
    pipelines:
      traces:
        receivers: [examplereceiver]
        processors: []
        exporters: [exampleexporter, exampleexporter/settings]
  ```
- Architecture page confirms the same-type-multi-instance rule:
  `The configuration allows for multiple exporters of the same type, even in the
  same pipeline.` with `otlp/1` and `otlp/2` examples, and that one exporter can
  serve several pipelines (`exporters: [otlp]` in both `traces` and `traces/2`).

## Q3 — Shared settings vs implementation-only settings

- The configuration page states NO shared exporter settings block. It states:
  `Most exporters require configuration to specify at least the destination, as
  well as security settings, like authentication tokens or TLS certificates. Any
  setting you specify overrides the default values, if present.`
  (https://opentelemetry.io/docs/collector/configuration/ , heading `Exporters`).
- The built-in OTLP exporters list their own settings. gRPC
  (`exporter/otlpexporter/README.md`): `By default, this exporter requires TLS
  and offers queued retry capabilities.`; required `endpoint` and `tls`;
  optional `retry_on_failure`, `sending_queue`, `timeout (default = 5s)`;
  `By default, gzip compression is enabled.` HTTP
  (`exporter/otlphttpexporter/README.md`): required `endpoint` with signal paths
  appended (`/v1/traces`, `/v1/metrics`, `/v1/logs`); optional per-signal
  `traces_endpoint`/`metrics_endpoint`/`logs_endpoint`; `timeout (default = 30s)`;
  `encoding (default = proto)`; `retry_on_failure` and `sending_queue` pointers.
  These per-exporter differences (5s vs 30s timeout, signal endpoints) show the
  absence of one shared settings table on those pages.
- Shared mechanics exist, but live in exporterhelper, not in a `settings everyone
  has` table on the configuration page: heading `Exporter Helper`
  (`exporter/exporterhelper/README.md`): `This package provides reusable
  implementations of common capabilities for exporters. Currently, this includes
  queuing, batching, timeouts, and retries.` Whether a given exporter wires
  exporterhelper is implementation-specific and not stated on the configuration
  page — see Gaps.

## Q4 — How an instance becomes active

- Heading `Exporters` (https://opentelemetry.io/docs/collector/configuration/ ):
  `Configuring an exporter does not enable it. Exporters are enabled by adding
  them to the appropriate pipelines within the service section.`
  The prior claim (configuring does not enable) is CONFIRMED by this sentence.
  The same page adds: `The Collector requires one or more exporters.`
- Service section (same page): `The service section is used to configure what
  components are enabled in the Collector based on the configuration found in the
  receivers, processors, exporters, and extensions sections. If a component is
  configured, but not defined within the service section, then it's not enabled.`
- Exporter README: `Exporters are enabled upon being added to a pipeline.`
- Architecture page: `The pipeline is constructed during Collector startup based
  on pipeline definition in the configuration.`

## Q5 — Limits, ordering, retry/queue, dos and don'ts (quoted)

Retry and sending queue are in scope here because exporterhelper names them as
the shared exporter machinery.

- Retry: `retry_on_failure, enabled (default = true), initial_interval
  (default = 5s), max_interval (default = 30s), max_elapsed_time (default =
  300s, 0 = never stopped), multiplier (default = 1.5)` — all four interval
  fields ignored when `enabled` is false
  (`exporter/exporterhelper/README.md`, heading `Retry on Failure`).
- Queue: `sending_queue, enabled (default = true), num_consumers (default = 10),
  wait_for_result (default = false), block_on_overflow (default = false),
  sizer (default = requests), queue_size (default = 1000)` and **Failure
  behavior**: `If data cannot be added to the sending queue, it is typically
  dropped.`; with `block_on_overflow` the caller may wait, and rejected data
  `does not reach the exporter retry logic` (same README, headings `Sending
  Queue` / `Failure behavior`).
- Queue batching: `Batching is disabled, by default. To enable default batch
  settings, use batch: {}` with `flush_timeout (default = 200 ms),
  min_size (default = 8192), max_size (default = 0)`. The page warns:
  `At startup, the Collector warns when the same pipeline contains both a
  batch processor and an exporter exposing exporterhelper's sending queue
  batching capability with batching enabled.` (same README).
- Persistent queue: `storage (default = none): When set, enables persistence
  and uses the component specified as a storage extension for the persistent
  queue. There is no in-memory queue when set.` and `A graceful shutdown does
  not drain the persistent queue.` (same README, heading `Persistent Queue`).
- Order rule: processor order governs processing, and there is no stated
  exporter send-ordering rule on the configuration or architecture pages. The
  one stated exporter ordering fact is data ownership:
  `When multiple exporters are configured to send the same data... exporters
  not configured to mutate the data will have shared access to the data;
  exporters with the Capabilities to mutate the data will receive a copy of the
  data.` (exporter README, heading `Data Ownership`).
- Proxy don't-invent note, quoted: `If set at Collector start time, exporters,
  regardless of the protocol, proxy traffic or bypass proxy traffic as defined
  by these environment variables.` (`HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`; both
  the configuration page heading `Proxy support` and exporter README heading
  `Proxy Support`).

## Q6 — Core component names the current docs list (no contrib inventory)

- Heading `Exporters` (https://opentelemetry.io/docs/collector/components/exporter/ ,
  footer `Last modified March 16, 2026`): `List of available OpenTelemetry
  Collector exporters` and `Exporters send telemetry data to observability
  backends and destinations.` The page's table lists, per signal and stability,
  exporters with a Distributions column. README version pointer on that
  page: component trees are linked at `v0.166.0`.
- Heading `General Information` (exporter README): `This repository hosts the
  following exporters available in traces, metrics and logs pipelines (sorted
  alphabetically): Debug, OTLP gRPC, OTLP HTTP.` — the core-repo three.
  `The contrib repository has more exporters available in its builds.` — not
  inventoried per the brief.
- Stability + distribution pins from the components table (v0.166.0 trees):
  OTLP gRPC Exporter `stable | stable | stable`, distributions
  `contrib, core, K8s, otlp`; OTLP HTTP Exporter same; Debug Exporter
  `alpha | alpha | alpha`, `contrib, core, K8s`; File Exporter
  `alpha | alpha | alpha`, `contrib, core, K8s`; No-op Exporter
  `beta | beta | beta`, `contrib, core, K8s`.
  The configuration page calls the first three of those trees out as the
  `core` reference: `links to ... opentelemetry-collector tree ... exporter/README.md`
  and the README's three-name list above.

## Gaps

- Exact stability/global status of the Debug exporter outside the v0.166.0
  component-table rows: the page gives `alpha | alpha | alpha`; no higher claim.
- Whether every core exporter wires exporterhelper is not stated on the
  configuration page; only OTLP gRPC/HTTP READMEs name retry/queue. Not generalised.
- Sampling/dedup or send-ordering rules for a single exporter across retries are
  not stated on the fetched exporter/config pages. Not invented.
- Page version beyond footer/date: the configuration page footer date is
  2026-10-23; no in-page schema version is stated (consistent with prior Q-set B
  gap, not re-answered here).
