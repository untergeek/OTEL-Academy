---
measured_utc: 2026-12-08T15:22:37Z
host: researcher
topic: otel-101-processors
doc_type: Finding
---
# OTEL 101 — Collector Processors: configuration (primaries only)

Scope: Processors only, per work-2026-12-08-otel-101-components-brief. No Receivers, Exporters, Connectors. No Logstash/Beats/Elastic Agent comparison. No contrib inventory except where a primary lists core names. Deeper than findings-2026-12-08-otel-qset-a-how-it-works, findings-2026-12-08-otel-academy-Qset-B, findings-2026-12-08-otel-qset-d (those not re-answered; only the activation sentence is confirmed/corrected in Q4).

## Q1 — What the docs say a processor is, and what it does not do

Primary: Heading "Processors", URL https://opentelemetry.io/docs/collector/configuration/ , page footer "Last modified October 23, 2026: Clarify the count connector configuration example (#12116)". Claim: "Processors take the data collected by receivers and modify or transform it before sending it to the exporters. Data processing happens according to rules or settings defined for each processor, which might include filtering, dropping, renaming, or recalculating telemetry, among other operations. The order of the processors in a pipeline determines the order of the processing operations that the Collector applies to the signal." Also: "Processors are optional, although some are recommended."

Primary: Heading "Processors", URL https://opentelemetry.io/docs/collector/architecture/ , page footer "Last modified March 14, 2026: fix: correct processor count in pipeline example description (#9403)". Claim: "A pipeline can contain sequentially connected processors. The first processor gets the data from one or more receivers that are configured for the pipeline, and the last processor sends the data to one or more exporters that are configured for the pipeline." Claim: "Processors can transform the data before forwarding it, such as adding or removing attributes from spans. They can also drop the data by deciding not to forward it (for example, the probabilisticsampler processor). Or they can generate new data."

Primary: Heading "Processors", URL https://opentelemetry.io/docs/collector/components/processor/ , page footer "Last modified March 16, 2026: Make collector component docs more translatable (#9402)". Claim: "Processors transform, filter, and enrich telemetry data as it flows through the pipeline."

What it does not do (quoted scope limits): The Configuration page does NOT state a "does not" sentence for processors beyond optionality. The Architecture page states processors sit between receivers and exporters in a pipeline; it does not state that a processor receives data directly from a source or exports data directly to a backend. No broader negative ("does not replace X") is stated on these pages — any such claim is a Gap, not an inference.

## Q2 — Where configured: top-level key, named instance, pipeline reference

Primary: Heading "Configuration structure" then "Processors", URL https://opentelemetry.io/docs/collector/configuration/ (Last modified October 23, 2026). Claim: "You can configure processors using the `processors` section of the Collector configuration file. Any setting you specify overrides the default values, if present." Claim on identifiers: "Note that receivers, processors, exporters and pipelines are defined through component identifiers following the `type[/name]` format, for example `otlp` or `otlp/2`. You can define components of a given type more than once as long as the identifiers are unique."

Quoted fragment from the docs (Processors section, shortened; not invented — verbatim YAML as rendered):
```yaml
processors:
  # Data sources: traces
  attributes:
    actions:
      - key: environment
        value: production
        action: insert
      - key: db.statement
        action: delete
      - key: email
        action: hash

  # Data sources: traces, metrics, logs
  filter:
    error_mode: ignore
    traces:
      span:
        - 'attributes["container.name"] == "app_container_1"'
```

Exact pipeline reference syntax: a bare identifier list under service.pipelines.<signal>.processors. Quoted from the Pipelines subsection of the same page (https://opentelemetry.io/docs/collector/configuration/#pipelines):
```yaml
service:
  pipelines:
    traces:
      receivers: [opencensus, jaeger]
      processors: [memory_limiter]
      exporters: [opencensus, zipkin]
```
And: "Note that the order of processors dictates the order in which data is processed." Named-instance form in a pipeline is the same identifier: e.g. processors: [attributes/example] is shown in the Environment variables subsection as a configured key `attributes/example:` under `processors:` — the docs example is:
```yaml
processors:
  attributes/example:
    actions:
      - key: ${env:DB_KEY}
        action: ${env:OPERATION}
```
(typed `type/name` identifier; pipeline list entries use that same identifier string).

## Q3 — Shared (every-instance) settings vs implementation-only settings

Primary: https://opentelemetry.io/docs/collector/configuration/ (Last modified October 23, 2026), Processors section. The page states NO shared settings block for processors. What it states is only the generic override rule: "Any setting you specify overrides the default values, if present." And per-processor data-source comments and per-processor keys in the example (attributes: actions/key/value/action; filter: error_mode/traces.span/metrics/logs; memory_limiter: check_interval/limit_mib/spike_limit_mib; resource: attributes/key/value/action/from_attribute; probabilistic_sampler: hash_seed/sampling_percentage; span: name.to_attributes.rules/from_attributes/separator). These are implementation-specific keys shown for those named processors; the page does not list any key as applying to every processor instance.

Primary: Heading "General Information", URL https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/README.md , file at main as fetched 2026-12-08 (latest commit on that file shown as 5de1a42, Nov 30, 2026). Claim: "Processors are used at various stages of a pipeline. Generally, a processor pre-processes data before it is exported (e.g. modify attributes or sample)." Supported processors listed there (core repo only): "Batch Processor" and "Memory Limiter Processor", with link text "The contrib repository has more processors that can be added to a custom build of the Collector." No shared settings block is stated there either; per-processor configuration is deferred: "For detailed processor configuration, see the processor README" (Configuration page, Processors section).

Therefore: if the docs do not state a shared settings block, the answer is that — no shared block is stated on the fetched Configuration or processor-README pages. Settings shown belong to the specific implementations named in the example. Do not treat attributes/filter/memory_limiter/resource keys as universal.

## Q4 — How an instance becomes active (confirm/correct prior claim)

CONFIRMED. The prior claim (configuring does not enable) is stated verbatim on the Configuration page.

Primary: Heading "Processors", URL https://opentelemetry.io/docs/collector/configuration/ (Last modified October 23, 2026). Quoted sentence: "Configuring a processor does not enable it. Processors are enabled by adding them to the appropriate pipelines within the service section."

Corroborating general statement, same page, Configuration structure: "After each pipeline component is configured you must enable it using the pipelines within the service section of the configuration file." And Service section header: "The `service` section is used to configure what components are enabled in the Collector based on the configuration found in the receivers, processors, exporters, and extensions sections. If a component is configured, but not defined within the `service` section, then it's not enabled."

Per-pipeline instantiation (Architecture page, https://opentelemetry.io/docs/collector/architecture/ , Last modified March 14, 2026): "The same name of the processor can be referenced in the `processors` key of multiple pipelines. In this case, the same configuration is used for each of these processors, but each pipeline always gets its own instance of the processor. Each of these processors has its own state, and the processors are never shared between pipelines."

## Q5 — Limits, ordering rules, retry/queue behavior, dos and don'ts

Ordering (stated on primaries — this is in scope because a primary states it):

Primary: https://opentelemetry.io/docs/collector/configuration/ (Last modified October 23, 2026), Processors section: "The order of the processors in a pipeline determines the order of the processing operations that the Collector applies to the signal." Pipelines subsection: "Note that the order of processors dictates the order in which data is processed."

Primary: https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/README.md (main, commit 5de1a42 Nov 30, 2026), headings "Recommended Processors" and "Ordering Processors". Quoted: "By default, no processors are enabled. Depending on the data source, it may be recommended that multiple processors be enabled. Processors must be enabled for every data source and not all processors support all data sources." Quoted best-practice order: "1. memory_limiter — must be first so it can shed load before downstream processors accumulate data that cannot be flushed 2. Any sampling or filtering processors that drop data — drop unwanted data early to avoid processing it further 3. Any processor relying on sending source from Context (e.g. k8sattributes) — must run before batching because batching clears the request context 4. Any processors that transform or enrich telemetry data (e.g. attributes, transform) — enrich only the data that will actually be exported 5. batch — batching after filtering and transformation ensures you are not batching data that will be discarded or mutated further; prefer using the exporter's batching capabilities when available" And: "The order processors are specified in a pipeline is important as this is the order in which each processor is applied." And: "Processors that drop, transform, or enrich telemetry should run before batching. This avoids batching telemetry that may later be discarded. Processors that rely on request context, such as k8sattributes, should also run before batching so they can access the context they need."

Limit (stated on primary): Architecture page, https://opentelemetry.io/docs/collector/architecture/ (Last modified March 14, 2026), Processors: "The same name of the processor must not be referenced multiple times in the `processors` key of a single pipeline." Also: "Receivers, processors, and exporters used in a pipeline must support the particular data type, otherwise the `pipeline.ErrSignalNotSupported` exception is reported when the configuration loads." (Pipelines subsection, same page.)

Signal support per implementation (stated on primary): Processors list page, https://opentelemetry.io/docs/collector/components/processor/ (Last modified March 16, 2026) — table columns Traces/Metrics/Logs with stability values per processor (e.g. Batch: beta/beta/beta; Memory Limiter: beta/beta/beta; Attributes: beta/beta/beta; Transform: beta/beta/beta). This is per-implementation, not a universal processor rule.

Retry/queue behavior: NO processor-wide retry or queue rule is stated on the fetched Configuration, Architecture, or processor-README pages. Queue/batching behavior named there is specific: batch processor ordering (above) and exporter batching preference. Any processor queue/retry default is a Gap — not invented.

Dos and don'ts: beyond the recommended order and the single-pipeline duplicate-name rule above, no additional processor dos/don'ts are stated on the fetched pages. The Configuration page's only processor-adjacent cautions are the generic ones (config file location, validate command) — not processor-specific.

## Q6 — Core component names listed for processors, with doc version

Primary: Heading "Processors", URL https://opentelemetry.io/docs/collector/components/processor/ , page footer "Last modified March 16, 2026". The page says: "List of available OpenTelemetry Collector processors" and "For more information on how to configure processors, see the Collector configuration documentation." Its table lists ALL processors across distributions (core, contrib, K8s) with links pinned to v0.166.0 trees, and footnotes: "1. Shows which distributions (core, contrib, K8s, etc.) include this component. 2. For details about component stability levels, see the OpenTelemetry Collector component stability definitions."

Core-distribution processors (Distributions column contains "core") as listed on that page, v0.166.0 links:
- Attributes Processor — contrib, core, K8s
- Batch Processor — contrib, core, K8s
- Filter Processor — contrib, core, K8s
- Memory Limiter Processor — contrib, core, K8s
- Probabilistic Sampling Processor — contrib, core, K8s
- Queue Batch Processor — core
- Resource Detection Processor — contrib, core, K8s
- Resource Processor — contrib, core, K8s
- Span Processor — contrib, core
- Transform Processor — contrib, core, K8s

Corroborated by the core-repo processor README (https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/README.md, main commit 5de1a42 Nov 30, 2026) which lists only "Batch Processor" and "Memory Limiter Processor" under "Supported processors (sorted alphabetically)" and states "The contrib repository has more processors that can be added to a custom build."

Version/date pin: component list page states no explicit "version" line; the pin is Last modified March 16, 2026 plus v0.166.0 in every component link on the page. Configuration page footer: Last modified October 23, 2026. Architecture page footer: Last modified March 14, 2026. No contrib inventory beyond the core column is included here per brief boundary.

## Gaps

- No shared/exchangeable settings block for all processors is stated on the fetched primaries (Q3) — per-processor defaults live in each processor's own README, not fetched for every processor.
- No processor-wide retry/queue defaults stated on the fetched primaries (Q5) — batch/queuebatch processor READMEs were not fetched; exporter sending_queue is out of scope (Exporters).
- Page "version" for the Components/Processors list is pinned only by Last modified March 16, 2026 + v0.166.0 link trees; no explicit version line on that page.
- Processor README (core repo) is pinned by main-branch commit 5de1a42 (Nov 30, 2026) as displayed by GitHub on fetch date 2026-12-08; no tag pin was taken for that file.
- "What a processor does not do" beyond optionality and pipeline position is not stated on the fetched primaries; no negative was invented.
