---
measured_utc: 2026-12-08T02:09:02Z
host: researcher
topic: otel-academy
qset: B
---

# OpenTelemetry configuration and stated dos and don'ts - AT CLOSE

Primaries only, fetched 2026-12-08. No prior Atlas specs, fleet APM notes, blog posts, or chat cited. [GAP] Explicit dos-and-donts and pitfall catalog beyond the quoted best-practice headings is not pinned - do not treat the quoted set as exhaustive.

## Numbered questions

### Q1. Official SDK configuration surface - canonical OTEL env list, which required, doc version/date

Claim: The canonical list is the Stable Environment Variable Specification at https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/ plus the linked Common Configuration Specification and OTLP Exporter page. The spec says implementations MAY support env config but are not required to; none of the listed OTEL_* variables is stated as required. Empty value equals unset. [GAP] Spec release version number not stated on the page - status is Stable except where otherwise specified.

General SDK (Stable page):
- OTEL_SDK_DISABLED (bool, default false) - true means no-op SDK for all signals; does not affect propagators set via OTEL_PROPAGATORS.
- OTEL_RESOURCE_ATTRIBUTES (string) - precedence: OTEL_SERVICE_NAME takes precedence over service.name in OTEL_RESOURCE_ATTRIBUTES.
- OTEL_SERVICE_NAME (string) - sets service.name resource attribute.
- OTEL_LOG_LEVEL (enum, default "info") - SDK internal logger level.
- OTEL_PROPAGATORS (enum, default "tracecontext,baggage") - deduplicated; known values include b3, b3multi, jaeger (Deprecated), xray, ottrace (Deprecated), none.
- OTEL_TRACES_SAMPLER (enum, default "parentbased_always_on") and OTEL_TRACES_SAMPLER_ARG (only used if OTEL_TRACES_SAMPLER is set; for traceidratio/parentbased_traceidratio a probability in [0..1], default 1.0 if unset; jaeger_remote form is endpoint,pollingIntervalMs,initialSamplingRate).

Signal processors and limits (same page):
- Batch Span Processor: OTEL_BSP_SCHEDULE_DELAY 5000ms, OTEL_BSP_EXPORT_TIMEOUT 30000ms, OTEL_BSP_MAX_QUEUE_SIZE 2048, OTEL_BSP_MAX_EXPORT_BATCH_SIZE 512 (must be <= max queue size).
- Batch LogRecord Processor: OTEL_BLRP_SCHEDULE_DELAY 1000ms, OTEL_BLRP_EXPORT_TIMEOUT 30000ms, OTEL_BLRP_MAX_QUEUE_SIZE 2048, OTEL_BLRP_MAX_EXPORT_BATCH_SIZE 512.
- Attribute limits: OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT (no limit default), OTEL_ATTRIBUTE_COUNT_LIMIT 128; Span limits OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT (no limit), OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT 128, OTEL_SPAN_EVENT_COUNT_LIMIT 128, OTEL_SPAN_LINK_COUNT_LIMIT 128, OTEL_EVENT_ATTRIBUTE_COUNT_LIMIT 128, OTEL_LINK_ATTRIBUTE_COUNT_LIMIT 128; LogRecord limits OTEL_LOGRECORD_ATTRIBUTE_VALUE_LENGTH_LIMIT (no limit), OTEL_LOGRECORD_ATTRIBUTE_COUNT_LIMIT 128. SHOULD only offer env vars for limit types the SDK implements truncation for.

Exporter selection (same page):
- OTEL_TRACES_EXPORTER, OTEL_METRICS_EXPORTER, OTEL_LOGS_EXPORTER - each default "otlp"; MAY accept comma-separated list; known values otlp, console, none plus zipkin (traces), prometheus (metrics, Development); "logging" is a deprecated value that SHOULD NOT be supported by new implementations. In-development addition: "otlp/stdout".

Metrics (same page):
- OTEL_METRICS_EXEMPLAR_FILTER default "trace_based" (always_on, always_off, trace_based).
- Periodic exporting MetricReader: OTEL_METRIC_EXPORT_INTERVAL 60000ms, OTEL_METRIC_EXPORT_TIMEOUT 30000ms, OTEL_METRIC_EXPORT_MAX_BATCH_SIZE no limit.

Declarative configuration (same page):
- OTEL_CONFIG_FILE (current) and OTEL_EXPERIMENTAL_CONFIG_FILE (Deprecated - use OTEL_CONFIG_FILE instead). If OTEL_CONFIG_FILE is set, the file takes precedence over all other SDK env vars and all other env vars besides those referenced for substitution MUST be ignored.

OTLP Exporter (https://opentelemetry.io/docs/specs/otel/protocol/exporter/ , Status Stable):
- Generic vars OTEL_EXPORTER_OTLP_ENDPOINT, OTEL_EXPORTER_OTLP_TRACES_ENDPOINT, OTEL_EXPORTER_OTLP_METRICS_ENDPOINT, OTEL_EXPORTER_OTLP_LOGS_ENDPOINT - defaults http://localhost:4318 (HTTP) and http://localhost:4317 (gRPC); per-signal endpoint used as-is (root path / if no path), generic endpoint is a base URL with /v1/traces, /v1/metrics, /v1/logs appended.
- OTEL_EXPORTER_OTLP_INSECURE and per-signal variants (default false; gRPC-only when endpoint has no scheme); OTEL_EXPORTER_OTLP_CERTIFICATE, OTEL_EXPORTER_OTLP_CLIENT_KEY, OTEL_EXPORTER_OTLP_CLIENT_CERTIFICATE and per-signal variants; OTEL_EXPORTER_OTLP_HEADERS and per-signal variants (W3C Baggage format key1=value1 list, semicolon metadata not supported); OTEL_EXPORTER_OTLP_COMPRESSION (gzip, default none); OTEL_EXPORTER_OTLP_TIMEOUT and per-signal variants (default 10s, overall export timeout not reset per attempt); OTEL_EXPORTER_OTLP_PROTOCOL (grpc, http/protobuf, http/json; default http/protobuf). Retry must implement exponential back-off with jitter.

Common Configuration (https://opentelemetry.io/docs/specs/otel/configuration/common/ , Status Stable): implementations MAY support any configuration source but are not required to; numeric guidance and invalid-value handling (warn and gracefully ignore; invalid values SHOULD be treated as not set). Parsing rule from the env spec: Boolean true is only case-insensitive "true"; unrecognised env values warn and are ignored.

### Q2. Collector configuration model

Claim: From https://opentelemetry.io/docs/collector/configuration/ - the structure consists of four classes of pipeline components - Receivers, Processors, Exporters, Connectors - enabled via the service.pipelines section; extensions are configured but not pipeline components. Configuring a component does not enable it. [GAP] Collector configuration schema / config version not stated on this page; page last modified October 23, 2026 per page footer; collector version 0.143.0 appears only as sample output of the components command.

Details pinned from that page:
- Default config location /etc/<otel-directory>/config.yaml; --config accepts file, env, yaml, http, https providers; validate with `otelcol validate`.
- Component identifiers follow type[/name], e.g. otlp, otlp/2.
- Receivers collect from one or more sources (pull or push); Processors modify/transform data, order in pipeline determines processing order; Exporters send data to destinations; Connectors let data flow between pipelines as both exporter and receiver.
- Number of components: the page does not give a fixed count.

Security best practices page (https://opentelemetry.io/docs/security/config-best-practices/ , last modified December 13, 2025) adds stated guidance but no schema version.

### Q3. Dos and don'ts official docs explicitly state

A do or don't counts only when an official doc states it. Quoted heading + URL:

Do - "Store your configuration securely" - https://opentelemetry.io/docs/security/config-best-practices/ - store sensitive info (tokens, TLS private keys) on encrypted filesystem or secret store; use environment variable expansion.

Do - "Use encryption and authentication" - same URL - Collector configuration should include encryption and authentication.

Do - "Minimize the number of components" - same URL - limit to only needed components; use ocb to build a distribution that uses only needed components; remove unused components.

Avoid - "Set permissions carefully" / "Avoid running the Collector as a root user" - same URL - follow least privilege.

Avoid - "Configure with care" - same URL - receivers/exporters should establish network connections over a secure channel, potentially authenticated; proceed with caution before modifying default buffer, queue, payload, and worker settings.

Do - "Protect against denial of service attacks" - same URL - bind server-like receiver and extension endpoints to specific interfaces such as pod IP or localhost instead of 0.0.0.0; from Collector v0.110.0 the default host is localhost.

Do - "Scrub sensitive data" - same URL - use redaction processor to obfuscate/scrub sensitive data before exporting.

Do - "Safeguard resource utilization" - same URL - batch telemetry and limit memory; use exporterhelper queue size management; filter unwanted telemetry with filter processor; configure timeout and retry limits; use compression (otlp exporter uses gzip by default).

Do - Concepts pages:
- "Prefer adding attributes at span creation" - https://opentelemetry.io/docs/concepts/signals/traces/ - attributes at span creation to make them available to SDK sampling.
- "Structured logs are preferred in production" - https://opentelemetry.io/docs/concepts/signals/logs/ - stable schema reason; unstructured logs are not preferred for production observability.
- "Checking whether logging is enabled" - same URL - check unnecessary in most cases; Enabled API only when evaluating arguments is itself expensive; do not cache result; only guard side-effect-free expressions.
- "Security best practices / External services / Baggage" - https://opentelemetry.io/docs/concepts/context-propagation/ - be cautious accepting context from external sources; be mindful of what you propagate to external services; avoid putting sensitive information (credentials, API keys, PII) in baggage.
- "Import the OpenTelemetry API and SDK" - https://opentelemetry.io/docs/concepts/instrumentation/code-based/ - libraries depend on API only; runnable binaries depend on API and SDK.

[GAP] No official page titled dos and donts was found; the list above is everything quotable from fetched primaries and is not exhaustive. Do not invent additional pitfalls.

### Q4. Signal-specific knobs and where the default lives

Sampler - https://opentelemetry.io/docs/specs/otel/trace/sdk/ (Status Stable except where otherwise specified) and https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/ :
- Default sampler parentbased_always_on via OTEL_TRACES_SAMPLER; OTEL_TRACES_SAMPLER_ARG probability [0..1] for traceidratio/parentbased_traceidratio, default 1.0 if unset.
- SDK Span creation order: use valid parent trace ID else generate new; query Sampler ShouldSample; generate span ID independently of sampling decision.
- TracerConfig Development section: enabled SHOULD default to true.
- Sampling heading on the trace SDK page ties to ShouldSample and the Recording Sampled reaction table.

Metric temporality - https://opentelemetry.io/docs/concepts/signals/metrics/ (last modified July 2, 2026) and Metrics SDK at https://opentelemetry.io/docs/specs/otel/metrics/sdk/ (Status Mixed):
- Temporality determines aggregation state reset: delta resets state after each cycle; cumulative retains state across cycles - https://opentelemetry.io/docs/concepts/signals/metrics/ heading "Temporality and cardinality limits".
- Cardinality: default cardinality limit 2000 per metric stream, override with a View; overflow data point attribute otel.metric.overflow=true; limit applies only to measurement attributes, not Resource or instrumentation scope attributes - heading "Cardinality limits" on the same URL.
- Views customize aggregation and attributes - https://opentelemetry.io/docs/specs/otel/metrics/sdk/ heading "View".
- OTEL_METRICS_EXEMPLAR_FILTER default "trace_based"; OTEL_METRIC_EXPORT_INTERVAL 60000ms; OTEL_METRIC_EXPORT_TIMEOUT 30000ms - env spec page above.

Log correlation - https://opentelemetry.io/docs/concepts/signals/logs/ , https://opentelemetry.io/docs/concepts/context-propagation/ , https://opentelemetry.io/docs/specs/otel/logs/sdk/ (Status Stable except where otherwise specified):
- SDKs automatically correlate logs with traces and spans, injecting Trace ID and Span ID into log records - concept page "OpenTelemetry logs for applications".
- LoggerConfig Development section: enabled SHOULD default to true; minimum_severity MUST default to 0; trace_based MUST default to false - https://opentelemetry.io/docs/specs/otel/logs/sdk/ heading "LoggerConfig".
- Exemplar note: OTEL_METRICS_EXEMPLAR_FILTER trace_based correlates metrics with traces via exemplars.
- EventName is a LogRecord field in the log record table on the concept page; Logs SDK default exception attributes come from exception semantic conventions, user-provided attributes take precedence.

## Gaps

- Spec release version number not stated on fetched spec pages.
- Collector configuration schema / config version not stated on the Collector configuration page.
- Explicit dos-and-donts catalog not exhaustive; only quoted stated guidance pinned.
- Q-set A facts not in scope.
