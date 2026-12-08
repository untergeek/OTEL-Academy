---
measured_utc: 2026-12-08T02:11:26Z
host: hermes-researcher
topic: otel-academy
doc_type: Finding
---
# How OpenTelemetry works — Q-set A (primaries only)

Sources measured 2026-12-08: https://opentelemetry.io/docs/ and the spec repo
https://github.com/open-telemetry/opentelemetry-specification (tag v1.63.0 =
7390341e59b765ab6ecc5f2604e54611d405866d, released 2026-11-23T17:19:34Z per
GitHub release page), plus the semantic-conventions and otlp tags those docs
cite (semconv tag v1.45.0, otlp spec 1.12.0). No prior Atlas specs, fleet APM

notes, or chat cited.

## Q1. Current stable spec versions and dates

- Overall OpenTelemetry Specification: 1.63.0. Docs page title
  "OpenTelemetry Specification 1.63.0" (https://opentelemetry.io/docs/specs/otel/)
  and Specifications index (https://opentelemetry.io/docs/specs/) list
  "OpenTelemetry Specification 1.63.0". Spec repo tag v1.63.0, commit
  7390341e59b765ab6ecc5f2604e54611d405866d, release "2 weeks ago 23 Nov 17:25",
  asset date 2026-11-23T17:19:34Z.
- Traces signal: API stable, SDK stable, Protocol stable. Status page
  (https://opentelemetry.io/docs/specs/status/): "The tracing specification is
  now completely stable, and covered by long term support." Version is the
  overall 1.63.0 above; there is no separate traces version number.
- Metrics signal: API stable, SDK mixed, Protocol stable
  (https://opentelemetry.io/docs/specs/status/): "The data model is stable and
  released as part of the OTLP protocol." Version is overall 1.63.0.
- Logs signal: Bridge API stable, SDK stable, Protocol stable
  (https://opentelemetry.io/docs/specs/status/): "The logs data model is
  released as part of the OpenTelemetry Protocol." Version is overall 1.63.0.
- Semantic conventions: 1.45.0. Page title "OpenTelemetry semantic
  conventions 1.45.0" (https://opentelemetry.io/docs/specs/semconv/), also
  listed on https://opentelemetry.io/docs/specs/. Tag v1.45.0 exists in
  open-telemetry/semantic-conventions (ls-remote fb30ca17193b551473b1f43c315482918ab6987c).
  No release date stated on the docs page itself (Gap below).
- OTLP: 1.12.0. Page title "OTLP Specification 1.12.0"
  (https://opentelemetry.io/docs/specs/otlp/), "Stable for the trace, metric
  and log signals. Development for the profiles signal." Tag v1.12.0 exists in
  open-telemetry/opentelemetry-proto (ecc4a208ffff407fe3d29740ae7cc7f998e4a9d0).
  No release date stated on the docs page itself (Gap below).
- Profiles signal (for Q3 context): Protocol status "development"
  (https://opentelemetry.io/docs/specs/status/); concept page "Status: Alpha"
  (https://opentelemetry.io/docs/concepts/signals/profiles/).

## Q2. Components (one sourced sentence each)

One source per claim; "does" and "does not" both sourced.

- API: "API packages consist of the cross-cutting public interfaces used for
  instrumentation. Any portion of an OpenTelemetry client which is imported
  into third-party libraries and application code is considered part of the
  API." (https://opentelemetry.io/docs/specs/otel/overview/#api). What it does
  NOT do: "Instrumentation authors MUST NOT directly reference any SDK package
  of any kind, only the API." (https://opentelemetry.io/docs/specs/otel/overview/#sdk).
- SDK: "The SDK is the implementation of the API provided by the
  OpenTelemetry project... Application owners use the SDK constructors;
  plugin authors use the SDK plugin interfaces."
  (https://opentelemetry.io/docs/specs/otel/overview/#sdk). It does not define
  the cross-cutting interface; the API does (same section).
- Collector: "The OpenTelemetry Collector is a vendor-agnostic proxy that can
  receive, process, and export telemetry data. It supports receiving telemetry
  data in multiple formats (for example, OTLP, Jaeger, Prometheus...)"
  (https://opentelemetry.io/docs/concepts/components/#collector). It does NOT
  instrument applications: "The backend (storage) and the frontend
  (visualization) of telemetry data are intentionally left to other tools."
  (https://opentelemetry.io/docs/what-is-opentelemetry/) and the Collector page
  states sending directly to a backend is acceptable at small scale, i.e. the
  Collector is optional (https://opentelemetry.io/docs/collector/#when-to-use-a-collector).
- Semantic conventions: "OpenTelemetry defines Semantic Conventions...
  that specify common names for different kinds of operations and data."
  (https://opentelemetry.io/docs/concepts/semantic-conventions/). They do NOT
  generate telemetry; they standardise naming so data can be correlated
  (https://opentelemetry.io/docs/specs/semconv/): "The benefit to using
  Semantic Conventions is in following a common naming scheme that can be
  standardized across a codebase, libraries, and platforms."
- OTLP: "The OpenTelemetry Protocol (OTLP) specification describes the
  encoding, transport, and delivery mechanism of telemetry data between
  telemetry sources, intermediate nodes such as collectors and telemetry
  backends." (https://opentelemetry.io/docs/specs/otlp/). It does NOT provide
  end-to-end delivery across multi-hop paths: "End-to-end delivery guarantees
  in such systems is outside of the scope of OTLP."
  (https://opentelemetry.io/docs/specs/otlp/#otlpgrpc).

## Q3. Signals and their data models

Supported signals per https://opentelemetry.io/docs/concepts/signals/:
Traces, Metrics, Logs, Baggage; under development/proposal: Events (a type of
log) and Profiles.

- Traces: "Traces in OpenTelemetry are defined implicitly by their Spans. In
  particular, a Trace can be thought of as a directed acyclic graph (DAG) of
  Spans, where the edges between Spans are defined as parent/child
  relationship." (https://opentelemetry.io/docs/specs/otel/overview/#traces).
  A Span carries "An operation name; A start and finish timestamp;
  Attributes; A set of zero or more Events; Parent's Span identifier; Links to
  zero or more causally-related Spans; SpanContext information."
  (https://opentelemetry.io/docs/specs/otel/overview/#spans). Spec data-model
  page "Traces Data Model" at v1.63.0 is Release Candidate status in the repo.
- Metrics: "A metric is a measurement of a service captured at runtime... the
  moment of capturing a measurement is known as a metric event"
  (https://opentelemetry.io/docs/concepts/signals/metrics/). Instruments are
  Counter, Asynchronous Counter, UpDownCounter, Asynchronous UpDownCounter,
  Gauge, Asynchronous Gauge, Histogram; aggregation combines "a large number
  of measurements... into either exact or estimated statistics about metric
  events that took place during a time window. The OTLP protocol transports
  such aggregated metrics." (https://opentelemetry.io/docs/concepts/signals/metrics/#aggregation).
  Spec data-model at v1.63.0 is Mixed status in the repo.
- Logs: "A log record represents the recording of an event. In OpenTelemetry
  a log record contains two kinds of fields: Named top-level fields of
  specific type and meaning; Resource and attributes fields of arbitrary value
  and type." Top-level fields include Timestamp, ObservedTimestamp, TraceId,
  SpanId, TraceFlags, SeverityText, SeverityNumber, Body, Resource,
  InstrumentationScope, Attributes, EventName
  (https://opentelemetry.io/docs/concepts/signals/logs/#log-record). Spec
  data-model at v1.63.0 is Stable status in the repo.
- Events: "events are a special type of logs. Not all logs are events, but all
  events are logs." (https://opentelemetry.io/docs/concepts/signals/logs/).
- Baggage (supporting mechanism): "Contextual information that is passed
  between signals." (https://opentelemetry.io/docs/concepts/signals/).
- Profiles: "A profile is a collection of samples and associated metadata that
  shows where applications consume resources during execution. A sample records
  values encountered in some program context (typically a stack trace)...
  Status: Alpha" (https://opentelemetry.io/docs/concepts/signals/profiles/).
  Spec mappings page at v1.63.0 is Alpha status in the repo. Data is
  "serialized into OpenTelemetry's common profile data model and exported via
  OTLP." (https://opentelemetry.io/docs/concepts/signals/profiles/#how-profiling-works).

## Q4. Standard path, instrumented process to backend

Per https://opentelemetry.io/docs/concepts/components/ and
https://opentelemetry.io/docs/collector/: instrumented code uses the API/SDK
(or zero-code instrumentation: "a language specific implementation... provides
a way to instrument your application without touching your source code",
https://opentelemetry.io/docs/concepts/components/#zero-code-instrumentation);
exporters send telemetry "to the OpenTelemetry Collector to make sure it's
exported correctly. Using the Collector in production environments is a best
practice. To visualize your telemetry, export it to a backend such as Jaeger,
Zipkin, Prometheus, or a vendor-specific backend."
(https://opentelemetry.io/docs/concepts/components/#exporters). The Collector
then receives in multiple formats and sends data "to one or more backends"
(https://opentelemetry.io/docs/concepts/components/#collector). OTLP exporters
emit "OTel data without any loss of information"
(https://opentelemetry.io/docs/concepts/components/#exporters). The docs home
page diagram (https://opentelemetry.io/docs/) shows this as the reference
architecture; no further path detail was quoted beyond these pages.

## Gaps

- No release date stated on the semconv 1.45.0 or OTLP 1.12.0 docs pages
  (versions pinned by page title + tag existence only).
- No per-signal version numbers exist; traces/metrics/logs track the overall
  1.63.0. No separate spec-signal version was invented.
- Collector distribution versions (Collector v0.166.0 noted on the Collector
  page, 2026-11-25) not pinned; out of Q-set A scope.
- An archived collector architecture diagram URL (otel-diagram.svg) was not
  transcribed; the textual path above is the claimed standard path.
