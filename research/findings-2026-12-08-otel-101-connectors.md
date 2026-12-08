---
measured_utc: 2026-12-08T15:26:10Z
host: researcher
topic: otel-101-connectors
doc_type: Finding
---

# OTEL 101 -- Collector Connectors: how to configure, pinned to current official docs

Scope: Connectors only, per work-2026-12-08-otel-101-components-brief. No Receivers, Processors, or Exporters are answered here (those are separate tickets); where this Finding quotes a pipeline fragment that necessarily names a receiver or exporter, those names are quoted as part of the connector wiring, not answered as receiver/exporter configuration. No Logstash, Beats, or Elastic Agent comparison. No contrib inventory except where a primary lists core names. Deeper than findings-2026-12-08-otel-qset-a-how-it-works, findings-2026-12-08-otel-academy-Qset-B, and findings-2026-12-08-otel-qset-d (those are not re-answered; only the activation sentence is confirmed in Q4).

Primaries fetched 2026-12-08 (official docs only, https://opentelemetry.io/docs/collector/):

- Heading: "Configuration" -- https://opentelemetry.io/docs/collector/configuration/ -- page states "Last modified October 23, 2026: Clarify the count connector configuration example (#12116) (123db37a9)". Sample `otelcol components` output on the same page states "version: 0.143.0" as sample build info; that sample version is not presented here as the docs version.
- Heading: "Connectors" -- https://opentelemetry.io/docs/collector/components/connector/ -- page states "Last modified March 16, 2026: Make collector component docs more translatable (#9402) (3040a67e1)". Per-row links pin the per-connector README trees at collector v0.166.0.
- Heading: "Architecture" -- https://opentelemetry.io/docs/collector/architecture/ -- page states "Last modified March 14, 2026: fix: correct processor count in pipeline example description (#9403) (714d6cc9c)". Note: this page's fetched text contains no Connectors section; see Gaps.
- Heading: "Collector" -- https://opentelemetry.io/docs/collector/ -- page states "Last modified November 25, 2026: Update opentelemetry-collector-releases version to v0.166.0 (#12829) (e3ceee985)".
- Heading: "Components" -- https://opentelemetry.io/docs/collector/components/ -- page states "Last modified November 5, 2025: Add pages for collector components (#8001) (1c2b0563e)".
- Heading: "Collector configuration best practices" -- https://opentelemetry.io/docs/security/config-best-practices/ -- page states "Last modified December 13, 2025: docs: Create new Extend the Collector section and rename child pages (#8599) (6a7f17450)".
- Heading: "Connectors" (core repo README) -- https://github.com/open-telemetry/opentelemetry-collector/blob/main/connector/README.md -- file at main as fetched 2026-12-08; GitHub shows latest commit on that file 9fd84668bb02d15e0b055516b7eaefc988e0b33a ("fix replace words in doc", Aug 16, 2024). No tag pin was taken for that file; the pin is the main-branch blob as fetched.

## Q1. What the current official docs say a connector is, and what they say it does not do

Claim: The Configuration page defines a connector only by its position between two pipelines; the core-repo README states the same definition and adds the two things a connector may do to the data (summarize, or simply replicate/route). No fetched page states a "does not" exclusion for connectors in so many words; the negative boundary is structural -- a connector consumes as an exporter and emits as a receiver, it does not replace a receiver, processor, or exporter as a standalone class.

- Heading: "Connectors" -- https://opentelemetry.io/docs/collector/configuration/ -- "Connectors join two pipelines, acting as both exporter and receiver. A connector consumes data as an exporter at the end of one pipeline and emits data as a receiver at the beginning of another pipeline. The data consumed and emitted may be of the same type or of different data types. You can use connectors to summarize consumed data, replicate it, or route it."
- Heading: "Connectors" (registry) -- https://opentelemetry.io/docs/collector/components/connector/ -- "Connectors connect two pipelines, acting as both exporter and receiver. For more information on how to configure connectors, see the Collector configuration documentation."
- Heading: "Component Types" -- https://opentelemetry.io/docs/collector/components/ -- "Connectors - Connect two pipelines, acting as both exporter and receiver" (listed alongside Receivers "Collect telemetry data from various sources and formats", Processors "Transform, filter, and enrich telemetry data", Exporters "Send telemetry data to observability backends", Extensions "Provide additional capabilities like health checks").
- Heading: "Connectors" (core repo README) -- https://github.com/open-telemetry/opentelemetry-collector/blob/main/connector/README.md -- "A connector is both an exporter and receiver. As the name suggests a Connector connects two pipelines: it emits data as an exporter at the end of one pipeline and consumes data as a receiver at the start of another pipeline. It may consume and emit data of the same data type, or of different data types. A connector may generate and emit data to summarize the consumed data, or it may simply replicate or route data."
- Heading: "Connectors" (Configuration page, prose example) -- same Configuration URL -- "For example, you might want a metric that counts particular span events in your traces. A processor can modify or filter data within a pipeline, but it cannot export traces from that pipeline as metrics in another pipeline. A connector can consume the traces and produce metrics for a separate metrics pipeline." This sentence is the docs' own boundary between what a processor does within a pipeline and what only a connector does between pipelines.

Negative boundary, as stated. The Configuration page structures the four component classes so that collection belongs to receivers ("Receivers collect telemetry from one or more sources"), transformation within a pipeline belongs to processors ("Processors take the data collected by receivers and modify or transform it before sending it to the exporters"), sending to a backend belongs to exporters ("Exporters send data to one or more backends or destinations"), and joining two pipelines belongs to connectors (quoted above). No sentence on the fetched pages says "a connector does not ..." in so many words. This Finding does not add that wording.

## Q2. Where a connector is configured: top-level key, named instance, exact pipeline reference syntax

Claim: Connectors are declared under the top-level `connectors` key in the Collector config file, keyed by component identifier in `type[/name]` form, and are referenced twice across two pipelines -- once in the `exporters` list of the upstream pipeline and once in the `receivers` list of the downstream pipeline -- using the same identifier string in both places. The Configuration page's own wiring example is the `count` connector joining a `traces` pipeline to a `metrics` pipeline.

- Heading: "Configuration structure" -- https://opentelemetry.io/docs/collector/configuration/ -- "Note that receivers, processors, exporters and pipelines are defined through component identifiers following the `type[/name]` format, for example `otlp` or `otlp/2`. You can define components of a given type more than once as long as the identifiers are unique." (This sentence names receivers, processors, exporters, and pipelines; connectors use the same identifier rule as every component -- see Declaration fragment below, which shows `count` with no settings.)
- Heading: "Connectors" -- same URL -- "You can configure one or more connectors using the `connectors` section of the Collector configuration file. By default, no connectors are configured."
- Heading: "Pipelines" -- same URL -- "A pipeline consists of a set of receivers, processors and exporters. Before including a receiver, processor, or exporter in a pipeline, make sure to define its configuration in the appropriate section." (The pipeline-membership rule as printed names receivers, processors, exporters; the Connectors section then states the connector membership rule separately: "Connectors are enabled through pipelines within the service section.")
- Heading: "Connectors" (Configuration page, prose example) -- same URL -- "In the `pipelines` section, `count` acts as an exporter for traces and as a receiver for metrics. The traces pipeline sends its data to `count`, and the metrics pipeline sends the resulting counts to `bar`."

Quoted fragments (verbatim from the docs, shortened only by omitting unrelated blocks; spacing as printed):

Fragment A -- declared instance plus both pipeline references (Configuration page, "Connectors"):

```yaml
receivers:
  foo:

exporters:
  bar:

connectors:
  count:
    spanevents:
      my.prod.event.count:
        description: The number of span events matching either condition.
        conditions:
          - 'attributes["env"] == "prod"'
          - 'name == "prodevent"'

service:
  pipelines:
    traces:
      receivers: [foo]
      exporters: [count]
    metrics:
      receivers: [count]
      exporters: [bar]
```

The page's own explanation of Fragment A: "The following example uses the `count` connector to produce a metric named `my.prod.event.count`. It counts span events whose `env` attribute is `prod` **or** whose name is `prodevent`. The conditions are ORed: an event only needs to match one condition to be counted. These conditions select events to count, rather than filtering the traces for a tracing backend." And: "This example does not export the original traces to a tracing backend. To keep them as well, add a trace exporter to the traces pipeline's `exporters` list."

Fragment B -- declaration with default settings (core repo README, "Declaration"): "Connectors are defined within a dedicated `connectors` section at the top level of the collector config. The count connector may be used with default settings."

```yaml
receivers:
  foo:
exporters:
  bar:
connectors:
  count:
  router:
```

Fragment C -- the MUST-both usage rule (core repo README, "Usage"): "Recall that a connector _is_ an exporter _and_ a receiver and that each connector MUST be used as both, in separate pipelines."

```yaml
receivers:
  foo:
exporters:
  bar:
connectors:
  count:
service:
  pipelines:
    traces:
      receivers: [foo]
      exporters: [count]
    metrics:
      receivers: [count]
      exporters: [bar]
```

Additional usage shapes the README states (each a quoted fragment on that page): a connector alongside traditional exporters (traces pipeline `exporters: [bar/traces_backend, count]`), alongside traditional receivers (metrics pipeline `receivers: [foo/metrics, count]`), as an exporter in multiple pipelines (traces, metrics, and logs all export to one `count`), as a receiver in multiple pipelines (one `count` feeding `metrics` and `metrics/2`), and multiple connectors in sequence (`count/the_counts` joining `metrics` to `metrics/count_the_counts`). The README also gives the invalid-pair example, quoted in Q5.

Naming rule that applies to every connector declaration: the identifier is the key under `connectors:`. A bare type (`count`) names the default instance; `count/the_counts` names a second instance of the same type with its own settings. Identifiers must be unique per type; the same identifier is listed once in an upstream pipeline's `exporters` list and once in a downstream pipeline's `receivers` list.

A connector is never placed in a pipeline's `processors` list on any fetched page. Its two pipeline positions are `exporters` (upstream) and `receivers` (downstream). That is the whole of the connector's pipeline syntax.

## Q3. Settings shared by every connector type versus settings specific to one implementation

Claim: The fetched Configuration page states NO shared connector settings block. It states two type-wide rules instead -- by default no connectors are configured, and each connector type is designed for one or more pairs of data types and may only connect pipelines accordingly -- and then defers all per-connector settings to each connector's own README. The only settings shown in the connector example (`spanevents` / metric name / `description` / `conditions`) belong to the `count` connector, not to connectors generally.

- Heading: "Connectors" -- https://opentelemetry.io/docs/collector/configuration/ -- "You can configure one or more connectors using the `connectors` section of the Collector configuration file. By default, no connectors are configured. Each type of connector is designed to work with one or more pairs of data types and may only be used to connect pipelines accordingly."
- Same heading, same URL: "For detailed connector configuration, see the connector README." (linking to https://github.com/open-telemetry/opentelemetry-collector/blob/main/connector/README.md)
- Heading: "Connectors" (registry) -- https://opentelemetry.io/docs/collector/components/connector/ -- the page links configuration detail back: "For more information on how to configure connectors, see the Collector configuration documentation." It does not enumerate settings itself; it tabulates Name and Distributions per connector, with stability columns on the per-component pages.
- Heading: "Supported Data Types" -- https://github.com/open-telemetry/opentelemetry-collector/blob/main/connector/README.md -- "Each type of connector is designed to work with one or more _pairs_ of data types and may only be used to connect pipelines accordingly. (Recall that every pipeline is associated with a single data type, either traces, metrics, or logs.)"

Per-implementation settings quoted from the same page's connector example (these belong only to the `count` connector named there):

```yaml
connectors:
  count:
    spanevents:
      my.prod.event.count:
        description: The number of span events matching either condition.
        conditions:
          - 'attributes["env"] == "prod"'
          - 'name == "prodevent"'
```

What is implementation-specific, on the face of the README's Supported Data Types table: the `count` connector "counts traces, metrics, and logs, and reports the counts as a metric" and "may be used to connect" traces to metrics, metrics to metrics, and logs to metrics. The `router` connector "does not alter the data it consumes in any ways, nor does it produce any additional data" and "may be used to connect" traces to traces, metrics to metrics, and logs to logs. Those pair tables, and those behaviors (generating summarized data versus purely routing), are stated per connector type. None of the keys above (`spanevents`, `description`, `conditions`) is stated as applying to any connector other than `count`, and no key is stated as applying to every connector instance.

Defaults, as stated: "By default, no connectors are configured." And from the README Declaration fragment: "The count connector may be used with default settings." No default connector settings block, default metric name, or default condition set is stated at the type level on the fetched pages; per-connector defaults live in the per-connector READMEs (linked at v0.166.0) that this Finding does not quote.

## Q4. How an instance becomes active -- the "configuring does not enable" claim, confirmed verbatim

Claim: CONFIRMED. The Configuration page states it in a callout inside the Connectors section, and the README states the sharper form: a connector MUST be used as both exporter and receiver, in separate pipelines.

- Heading: "Connectors" -- https://opentelemetry.io/docs/collector/configuration/ -- "Configuring a connector doesn't enable it. Connectors are enabled through pipelines within the [service](https://opentelemetry.io/docs/collector/configuration/#service) section."
- Heading: "Service section" -- same URL -- "The `service` section is used to configure what components are enabled in the Collector based on the configuration found in the receivers, processors, exporters, and extensions sections. If a component is configured, but not defined within the `service` section, then it's not enabled."
- Same heading, same URL: "After each pipeline component is configured you must enable it using the pipelines within the service section of the configuration file."
- Heading: "Usage" (core repo README) -- https://github.com/open-telemetry/opentelemetry-collector/blob/main/connector/README.md -- "Recall that a connector _is_ an exporter _and_ a receiver and that each connector MUST be used as both, in separate pipelines."

Minimum enablement set, as the pages state it: (1) a declaration under `connectors:` (which alone may be just the name, for connectors with defaults, e.g. `count:`); (2) the identifier listed in at least one upstream pipeline's `exporters` list AND at least one downstream pipeline's `receivers` list, in separate pipelines (the MUST-both rule). A connector declared under `connectors:` but listed only as an exporter, or only as a receiver, does not satisfy the README's usage rule; a connector declared but listed in no pipeline is configured and not enabled (the Service-section sentence above).

## Q5. Official limits, ordering rules, retry/queue behavior, dos and don'ts for connectors

Claim: The fetched pages state no connector limit (no maximum connector count, no instance cap), no ordering rule among connectors, and no connector retry/queue behavior. The one hard pairing rule (which pipeline-type pairs a connector may join) is a limit of a different shape, and it is quoted below. Security guidance on the best-practices page is stated for the Collector generally, and is recorded here as the closest connector-applicable guidance; the README's sequence example is recorded as the only stated connector-ordering fact, and it is not a rule.

Limits -- none stated for connector count or instances. The only numerical-looking default is "By default, no connectors are configured." No upper bound on connector count or instances is stated.

Pairing limit -- Heading: "Connectors" -- https://opentelemetry.io/docs/collector/configuration/ -- "Each type of connector is designed to work with one or more pairs of data types and may only be used to connect pipelines accordingly." Heading: "Supported Data Types" -- README -- "Each type of connector is designed to work with one or more _pairs_ of data types and may only be used to connect pipelines accordingly." The README's invalid-pair example makes the rule concrete (quoted verbatim):

```yaml
receivers:
  foo:
exporters:
  bar:
connectors:
  count:
service:
  pipelines:
    traces:
      receivers: [foo]
      exporters: [count]
    logs:
      receivers: [count] # Invalid. The count connector does not support traces -> logs.
      exporters: [bar]
```

And the README's closing condition on that rule: "A connector can only be used in a pair of pipelines when it supports the combination of [Exporter Pipeline Type] and [Receiver Pipeline Type]." The README defines those two headings: "The type of pipeline in which a connector is used as an exporter." / "The type of pipeline in which the connector is used as a receiver."

Pipeline-compatibility rule that does constrain connectors -- Heading: "Pipelines" -- https://opentelemetry.io/docs/collector/architecture/ -- "Pipelines can operate on three telemetry data types: traces, metrics, and logs. The data type is a property of the pipeline defined by its configuration. Receivers, processors, and exporters used in a pipeline must support the particular data type, otherwise the `pipeline.ErrSignalNotSupported` exception is reported when the configuration loads." (The Architecture page lists receivers, processors, exporters in that sentence; connectors are bound by the same single-data-type pipeline property and by their own stated pair rule, quoted above.)

Ordering -- no rule stated among connectors or among pipelines. The only ordering sentence on the Configuration page belongs to processors: "The order of the processors in a pipeline determines the order of the processing operations that the Collector applies to the signal." The README states that multiple connectors can be used in sequence (quoted in Q2: `count` feeding `metrics`, then `count/the_counts` feeding `metrics/count_the_counts`) without stating any precedence rule. No precedence among connectors themselves is stated.

Retry/queue behavior -- none stated for connectors on the fetched pages. Queue and retry guidance on the fetched pages attaches to exporters: the best-practices page's "Safeguard resource utilization" heading says "You can also configure your components with appropriate timeout and retry limits" and points to the exporterhelper documentation, and "Batching your telemetry and limiting the memory available to your Collector can prevent out-of-memory errors and usage spikes". This Finding does not apply those exporter settings to connectors. GAP: whether an individual connector implementation has its own internal queue or retry settings is not stated on the fetched pages; it would live in that connector's README, which was not quoted here.

Dos and don'ts that apply to connectors, quoted from the best-practices page (https://opentelemetry.io/docs/security/config-best-practices/):

- Heading: "Minimize the number of components" -- "We recommend limiting the set of components in your Collector configuration to only those you need. Minimizing the number of components you use minimizes the attack surface exposed." Connectors are components in the Collector configuration; this is the closest stated component-count guidance, and it is not phrased as a connector rule.
- Heading: "Configure with care" -- "Receivers, exporters, and other components should establish network connections over a secure channel, potentially authenticated as well." and "Receivers and exporters might expose buffer, queue, payload, and worker settings using configuration parameters. If these settings are available, you should proceed with caution before modifying the default configuration values. Improperly setting these values might expose the OpenTelemetry Collector to additional attack vectors." Connectors are not named in that sentence; it is recorded here as the closest stated caution and not reworded into a connector setting.
- Heading: "Use encryption and authentication" -- "Your OTel Collector configuration should include encryption and authentication."
- Heading: "Store your configuration securely" -- sensitive connector configuration data should be stored "on an encrypted filesystem or secret store" and handled via environment variable expansion.

Do not do -- resource utilization: Heading: "Safeguard resource utilization" -- "Batching your telemetry and limiting the memory available to your Collector can prevent out-of-memory errors and usage spikes." Stated for the Collector generally (with an exporter sending-queue example); the page does not phrase it as a connector setting.

## Q6. Core connector names the current docs list, with the doc version

Claim: The fetched registry page lists connectors from three distributions and marks which ship in core. Only one connector is marked core. The Collector page (latest modified November 25, 2026) pins the releases version at v0.166.0, and the registry page's per-connector README links resolve at v0.166.0. This Finding lists only the connectors the registry page marks as included in the core distribution; the full contrib list is not inventoried, per the brief.

- Heading: "Connectors" -- https://opentelemetry.io/docs/collector/components/connector/ -- "Last modified March 16, 2026". The registry table's Distributions column distinguishes core, contrib, K8s, and otlp. Exactly one row carries "core":

  - Forward Connector -- "contrib, core, K8s" -- README link at opentelemetry-collector v0.166.0 tree.

Every other row on that page is marked "contrib" only, or "contrib, K8s" -- Count, Datadog, Exceptions, Failover, Grafana Cloud, Metrics as Logs, OTLP JSON, Round-Robin, Routing, Service Graph, Signal to Metrics, Slow SQL, Span Metrics, Sum. Those names are recorded here only to show that the page's other rows are not core; they are not inventoried further, per the brief.

Corroborated by the core-repo connector README (https://github.com/open-telemetry/opentelemetry-collector/blob/main/connector/README.md, main commit 9fd84668bb02d15e0b055516b7eaefc988e0b33a, Aug 16, 2024): it states no "supported connectors" list and no core-completeness rule; it links detailed configuration outward and gives the count/router examples (both contrib-only on the registry page). The Configuration page likewise says "By default, no connectors are configured" without naming a core set.

Doc version stated for Q6: the registry page's own last-modified date (March 16, 2026) plus the releases version it links against (v0.166.0), and the Collector page's last-modified date (November 25, 2026) which states v0.166.0. No "core is complete/incomplete" statement is made: the Configuration page says only "By default, no connectors are configured" and defers per-connector detail to READMEs, and the registry page's footnote says the Distributions column "Shows which distributions (core, contrib, K8s, etc.) include this component" without naming a core-completeness rule for connectors.

## Gaps

- No shared/exchangeable settings block for all connectors is stated on the fetched primaries (Q3) -- per-connector defaults live in each connector's own README, not fetched for every connector.
- No explicit "a connector does not ..." exclusion is stated on the fetched pages. Q1 gives the structural boundary (connectors join two pipelines as exporter and receiver; processors transform within a pipeline; exporters send to a backend) and does not add exclusion wording.
- No connector-level limit (count cap, instance cap), ordering rule, or retry/queue behavior is stated on the fetched pages. Q5 Gaps per-implementation retry/queue settings and does not borrow exporter queue/retry settings for connectors. The pairing rule (which pipeline-type pairs a connector may join) is the only stated constraint, quoted in Q5.
- The Architecture page (https://opentelemetry.io/docs/collector/architecture/, Last modified March 14, 2026) contains no Connectors section in the fetched text; connector architecture detail comes from the Configuration page and the core-repo connector README instead.
- The core-repo connector README is pinned by main-branch commit 9fd84668bb02d15e0b055516b7eaefc988e0b33a (Aug 16, 2024) as displayed by GitHub on fetch date 2026-12-08; no tag pin was taken for that file.
- Page "version" for the Components/Connectors list is pinned only by Last modified March 16, 2026 + v0.166.0 link trees; no explicit version line on that page.
- Collector configuration schema / config version is not stated on the Configuration page (same gap as findings-2026-12-08-otel-academy-Qset-B Q2). Page last modified October 23, 2026.
- The brief's repo pin (git@github.com:untergeek/OTEL-Academy.git main a79c47a14622c6ee4faa438250469e9f855444ce) is not a fact source and was not used as one.
