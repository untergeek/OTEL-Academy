---
measured_utc: 2026-12-08T15:22:20Z
host: researcher
topic: otel-101-components
component: Receivers
doc_type: Finding
---

# OTEL 101 -- Collector Receivers: how to configure, pinned to current official docs

Scope: Receivers only. This Finding does not answer Processors, Exporters, or Connectors, does not compare to Logstash, Beats, or Elastic Agent, and does not re-answer findings-2026-12-08-otel-qset-a-how-it-works, findings-2026-12-08-otel-academy-Qset-B, or findings-2026-12-08-otel-qset-d. Those already pin component names and that configuring a component does not enable it. This Finding goes deeper into receiver configuration from the pages fetched 2026-12-08 below. No config fragment, default, or order rule is invented: where the docs state no shared block, no limit, or no inventory bound, the Finding says so and Gaps it.

Primaries fetched 2026-12-08 (official docs only, https://opentelemetry.io/docs/collector/):

- Heading: "Configuration" -- https://opentelemetry.io/docs/collector/configuration/ -- page states "Last modified October 23, 2026: Clarify the count connector configuration example (#12116) (123db37a9)". Sample `otelcol components` output on the same page states "version: 0.143.0" as sample build info; that sample version is not presented here as the docs version.
- Heading: "Receivers" -- https://opentelemetry.io/docs/collector/components/receiver/ -- page states "Last modified March 16, 2026: Make collector component docs more translatable (#9402) (3040a67e1)". Per-row links pin the per-receiver README trees at collector v0.166.0.
- Heading: "Architecture" -- https://opentelemetry.io/docs/collector/architecture/ -- page states "Last modified March 14, 2026: fix: correct processor count in pipeline example description (#9403) (714d6cc9c)".
- Heading: "Collector" -- https://opentelemetry.io/docs/collector/ -- page states "Last modified November 25, 2026: Update opentelemetry-collector-releases version to v0.166.0 (#12829) (e3ceee985)".
- Heading: "Components" -- https://opentelemetry.io/docs/collector/components/ -- page states "Last modified November 5, 2025: Add pages for collector components (#8001) (1c2b0563e)".
- Heading: "Collector configuration best practices" -- https://opentelemetry.io/docs/security/config-best-practices/ -- page states "Last modified December 13, 2025: docs: Create new Extend the Collector section and rename child pages (#8599) (6a7f17450)".

## Q1. What the current official docs say a Receiver is, and what they say it does not do

Claim: The Configuration page defines Receivers in one sentence, and the Components registry page defines them in one clause. Neither page states an explicit "does not do" exclusion for receivers; the negative boundary is stated structurally -- receivers collect, processors transform, exporters send -- not as a receiver exclusion list.

- Heading: "Receivers" -- https://opentelemetry.io/docs/collector/configuration/ -- "Receivers collect telemetry from one or more sources. They can be pull or push based, and may support one or more data sources."
- Heading: "Receivers" (registry) -- https://opentelemetry.io/docs/collector/components/receiver/ -- "Receivers collect telemetry data from various sources and formats. For more information on how to configure receivers, see the Collector configuration documentation."
- Heading: "Component Types" -- https://opentelemetry.io/docs/collector/components/ -- "Receivers - Collect telemetry data from various sources and formats" (Processors are listed separately as "Transform, filter, and enrich telemetry data" and Exporters as "Send telemetry data to observability backends").
- Heading: "Receivers" (architecture) -- https://opentelemetry.io/docs/collector/architecture/ -- "Receivers typically listen on a network port and receive telemetry data. They can also actively obtain data, like scrapers."
- Heading: "Collector" (concepts) -- https://opentelemetry.io/docs/concepts/components/ -- "The OpenTelemetry Collector is a vendor-agnostic proxy that can receive, process, and export telemetry data." The Collector page adds the receiving boundary in the other direction: "It supports receiving telemetry data in multiple formats (for example, OTLP, Jaeger, Prometheus, as well as many commercial/proprietary tools) and sending data to one or more backends. It also supports processing and filtering telemetry data before it gets exported."

Negative boundary, as stated. The Configuration page structures the four component classes so that transformation belongs to processors ("Processors take the data collected by receivers and modify or transform it before sending it to the exporters") and sending belongs to exporters ("Exporters send data to one or more backends or destinations"). No sentence on the fetched pages says "a receiver does not transform" or "a receiver does not export" in so many words. This Finding does not add that wording.

## Q2. Where a receiver is configured: top-level key, named instance, exact pipeline reference syntax

Claim: Receivers are declared under the top-level `receivers` key in the Collector config file, keyed by component identifier in `type[/name]` form, and are referenced from a pipeline by listing that identifier string in the pipeline's `receivers` list under `service.pipelines`.

- Heading: "Configuration structure" -- https://opentelemetry.io/docs/collector/configuration/ -- "Note that receivers, processors, exporters and pipelines are defined through component identifiers following the `type[/name]` format, for example `otlp` or `otlp/2`. You can define components of a given type more than once as long as the identifiers are unique."
- Same heading, same URL: "After each pipeline component is configured you must enable it using the pipelines within the service section of the configuration file."
- Heading: "Receivers" -- https://opentelemetry.io/docs/collector/configuration/ -- "Receivers are configured in the `receivers` section. Many receivers come with default settings, so that specifying the name of the receiver is enough to configure it."
- Heading: "Pipelines" -- https://opentelemetry.io/docs/collector/configuration/ -- "A pipeline consists of a set of receivers, processors and exporters. Before including a receiver, processor, or exporter in a pipeline, make sure to define its configuration in the appropriate section."
- Same heading, same URL: "As with components, use the `type[/name]` syntax to create additional pipelines for a given type."

Quoted fragments (verbatim from the Configuration page, shortened only by omitting unrelated blocks; endpoints and brackets are as printed):

Fragment A -- declared instance plus pipeline references (Configuration page, "Configuration structure"):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  otlp/2:
    protocols:
      grpc:
        endpoint: 0.0.0.0:55690

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [otlp_grpc]
    traces/2:
      receivers: [otlp/2]
      exporters: [otlp_grpc/2]
    metrics:
      receivers: [otlp]
      exporters: [otlp_grpc]
    logs:
      receivers: [otlp]
      exporters: [otlp_grpc]
```

Fragment B -- same-instance reuse across two pipelines (Architecture page, "Receivers"):

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: localhost:4317

service:
  pipelines:
    traces: # a pipeline of "traces" type
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [otlp]
    traces/2: # another pipeline of "traces" type
      receivers: [otlp]
      processors: [transform]
      exporters: [otlp]
```

The page's own summary of Fragment B: "In the above example, `otlp` receiver will send the same data to pipeline `traces` and to pipeline `traces/2`." and "The configuration uses composite key names in the form of `type[/name]`."

Fragment C -- server authenticator reference under a named receiver instance (Configuration page, "Authentication"):

```yaml
receivers:
  otlp/auth:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        auth:
          authenticator: oidc
```

The page's steps for that reference: "1. Add the authenticator extension and its configuration under `.extensions`. 2. Add a reference to the authenticator to `.services.extensions`, so that it's loaded by the Collector. 3. Add a reference to the authenticator under `.receivers.<your-receiver>.<http-or-grpc-config>.auth`."

Naming rule that applies to every receiver declaration: the identifier is the key under `receivers:`. A bare type (`otlp`) names the default instance; `otlp/2` names a second instance of the same type with its own settings. Identifiers must be unique per type; the same identifier may be listed in several pipelines' `receivers` lists.

## Q3. Settings shared by every receiver type versus settings specific to one implementation

Claim: The fetched Configuration page states NO shared receiver settings block. It states two type-wide rules instead -- every specified setting overrides the implementation's defaults, and a receiver's data-source support is named per instance in comments/example -- and then defers all per-receiver settings to each receiver's own README. Per-implementation examples are quoted below; no setting is promoted to "shared" on the strength of appearing twice.

- Heading: "Receivers" -- https://opentelemetry.io/docs/collector/configuration/ -- "If you need to configure a receiver or want to change the default configuration, you can do so in this section. Any setting you specify overrides the default values, if present."
- Same heading, same URL: "For detailed receiver configuration, see the receiver README." (linking to https://github.com/open-telemetry/opentelemetry-collector/blob/main/receiver/README.md)
- Heading: "Receivers" (registry) -- https://opentelemetry.io/docs/collector/components/receiver/ -- the page links configuration detail back: "For more information on how to configure receivers, see the Collector configuration documentation." It does not enumerate settings itself; it tabulates Name, Distributions, Traces, Metrics, Logs, and stability per receiver.

So, as the docs stand: there is no page-level list of settings that apply to every receiver instance, and this Finding does not invent one. The sentences above are the entire type-wide configuration contract on the fetched pages.

Per-implementation settings quoted from the same page's receiver example (each belongs only to the receiver named):

```yaml
receivers:
  # Data sources: logs
  fluentforward:
    endpoint: 0.0.0.0:8006

  # Data sources: metrics
  host_metrics:
    scrapers:
      cpu:
      disk:
      filesystem:
      load:
      memory:
      network:
      process:
      processes:
      paging:

  # Data sources: traces
  jaeger:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      thrift_binary:
      thrift_compact:
      thrift_http:

  # Data sources: traces, metrics, logs
  kafka:
    protocol_version: 2.0.0

  # Data sources: traces, metrics
  opencensus:

  # Data sources: traces, metrics, logs
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        tls:
          cert_file: cert.pem
          key_file: cert-key.pem
      http:
        endpoint: 0.0.0.0:4318

  # Data sources: metrics
  prometheus:
    config:
      scrape_configs:
        - job_name: otel-collector
          scrape_interval: 5s
          static_configs:
            - targets: [localhost:8888]

  # Data sources: traces
  zipkin:
```

What differs per implementation, on the face of that example: `fluentforward` takes an `endpoint`; `host_metrics` takes a `scrapers` map (cpu, disk, filesystem, load, memory, network, process, processes, paging); `jaeger` takes `protocols` with `grpc` plus `thrift_binary`/`thrift_compact`/`thrift_http`; `kafka` takes `protocol_version`; `opencensus` and `zipkin` are declared with no settings at all; `otlp` takes `protocols` with `grpc` (endpoint plus `tls.cert_file`/`tls.key_file`) and `http` (endpoint); `prometheus` takes `config.scrape_configs`. The inline comments state each instance's data sources (logs; metrics; traces; traces/metrics/logs; traces/metrics; metrics; traces). None of those keys is stated as applying to any receiver other than the one it is written under.

Two receiver-adjacent settings that are implementation-shaped, not type-wide:

- TLS on the OTLP receiver is written as `tls:` inside the `grpc` protocol block (`cert_file`, `key_file`), not as a top-level receiver key. The Configuration page's TLS section lists the common TLS settings table (`ca_file`, `cert_file`, `key_file`, `client_ca_file`, `insecure`, `insecure_skip_verify`, `min_version`, `max_version`, `reload_interval`) and points to the configtls README at v0.166.0 for detail.
- Authentication on a receiver is written under `.receivers.<your-receiver>.<http-or-grpc-config>.auth` with an `authenticator:` name (see Fragment C), because "Most receivers exposing an HTTP or gRPC port can be protected using the Collector's authentication mechanism" and the mechanism "uses the extensions mechanism". The page states the preconditions: the authenticator must be configured under `extensions:` and listed in `service.extensions` before the receiver reference resolves.

Defaults, as stated: "Many receivers come with default settings, so that specifying the name of the receiver is enough to configure it." No default endpoint, port, or scrape interval is stated at the type level on the fetched pages; per-receiver defaults live in the per-receiver READMEs the page defers to, which this Finding does not quote.

## Q4. How an instance becomes active -- the "configuring does not enable" claim, confirmed verbatim

Claim: CONFIRMED. The Configuration page states it in a callout inside the Receivers section, and the Service section states the general rule behind it.

- Heading: "Receivers" -- https://opentelemetry.io/docs/collector/configuration/ -- "Configuring a receiver does not enable it. Receivers are enabled by adding them to the appropriate pipelines within the service section."
- Heading: "Service section" -- https://opentelemetry.io/docs/collector/configuration/ -- "The `service` section is used to configure what components are enabled in the Collector based on the configuration found in the receivers, processors, exporters, and extensions sections. If a component is configured, but not defined within the `service` section, then it's not enabled."
- Same heading, same URL: "You can use the same receiver, processor, or exporter in more than one pipeline."
- Heading: "Receivers" (architecture) -- https://opentelemetry.io/docs/collector/architecture/ -- "Usually one receiver is configured to send received data to one pipeline. However, it is also possible to configure the same receiver to send the same received data to multiple pipelines. This can be done by listing the same receiver in the `receivers` key of several pipelines."

Minimum enablement set, as the pages state it: (1) a declaration under `receivers:` (which alone may be just the name, for receivers with defaults); (2) the identifier listed in at least one `service.pipelines.<type>.receivers` list. Plus the Collector-level floor: "The Collector requires one or more receivers." A receiver declared under `receivers:` but absent from every pipeline's `receivers` list is configured and not enabled; the Service-section sentence is the rule that produces that outcome.

## Q5. Official limits, ordering rules, retry/queue behavior, dos and don'ts for receivers

Claim: The Configuration and Architecture pages state no receiver limit (no max receivers, no instance cap), no receiver ordering rule, and no receiver retry/queue behavior. The receiver-applicable guidance on the fetched pages is the security guidance below plus two caution sentences. Order-of-processing rules in these docs attach to processors, not receivers. Where the pages are silent, this Finding says so rather than borrowing a processor or exporter rule.

Limits -- none stated for receivers. "The Collector requires one or more receivers." is the only numerical floor on the fetched pages. No upper bound on receiver count or instances is stated.

Ordering -- no receiver ordering rule stated. The ordering sentence on the Configuration page belongs to processors: "The order of the processors in a pipeline determines the order of the processing operations that the Collector applies to the signal." The Architecture page states the receiver-side data path instead: "Pipelines can have one or more receivers. Data from all receivers is pushed to the first processor" and "Each exporter gets a copy of each data element. The last processor uses a `fanoutconsumer` to send the data to multiple exporters." No precedence among receivers themselves is stated.

Retry/queue behavior -- none stated for receivers on the fetched pages. Queue and retry guidance on the fetched pages attaches to exporters: the best-practices page's "Safeguard resource utilization" heading says "You can also configure your components with appropriate timeout and retry limits" and points to the exporterhelper documentation, and "Batching your telemetry and limiting the memory available to your Collector can prevent out-of-memory errors and usage spikes". This Finding does not apply those exporter settings to receivers. GAP: whether an individual receiver implementation has its own internal queue or retry settings is not stated on the fetched pages; it would live in that receiver's README, which was not quoted here.

Pipeline compatibility rule that does constrain receivers -- Heading: "Pipelines" -- https://opentelemetry.io/docs/collector/architecture/ -- "Pipelines can operate on three telemetry data types: traces, metrics, and logs. The data type is a property of the pipeline defined by its configuration. Receivers, processors, and exporters used in a pipeline must support the particular data type, otherwise the `pipeline.ErrSignalNotSupported` exception is reported when the configuration loads."

Fan-out warning on shared receivers -- Heading: "Receivers" -- https://opentelemetry.io/docs/collector/architecture/ -- "When the same receiver is referenced in more than one pipeline, the Collector creates only one receiver instance at runtime that sends the data to a fan-out consumer. The fan-out consumer in turn sends the data to the first processor of each pipeline. The data propagation from receiver to the fan-out consumer and then to processors is completed using a synchronous function call. This means that if one processor blocks the call, the other pipelines attached to this receiver are blocked from receiving the same data, and the receiver itself stops processing and forwarding newly received data."

Dos and don'ts that apply to receivers, quoted from the best-practices page (https://opentelemetry.io/docs/security/config-best-practices/):

- Heading: "Configure with care" -- "Receivers, exporters, and other components should establish network connections over a secure channel, potentially authenticated as well." and "Receivers and exporters might expose buffer, queue, payload, and worker settings using configuration parameters. If these settings are available, you should proceed with caution before modifying the default configuration values. Improperly setting these values might expose the OpenTelemetry Collector to additional attack vectors."
- Heading: "Protect against denial of service attacks" -- "For server-like receivers and extensions, you can protect your Collector from exposure to the public internet or to wider networks than necessary by binding these components' endpoints to addresses that limit connections to authorized users. Try to always use specific interfaces, such as a pod's IP, or `localhost` instead of `0.0.0.0`." and "From Collector v0.110.0, the default host for all servers in Collector components is `localhost`."
- Same heading, the receiver example the page gives: "For example, here's an IPv4 configuration using a gRPC port:" followed by `endpoint: 127.0.0.1:4317` under `receivers: otlp: protocols: grpc:`.
- Heading: "Use encryption and authentication" -- "Your OTel Collector configuration should include encryption and authentication." with pointers to the certificates and authentication sections quoted in Q3.
- Heading: "Minimize the number of components" -- "We recommend limiting the set of components in your Collector configuration to only those you need. Minimizing the number of components you use minimizes the attack surface exposed."
- Heading: "Store your configuration securely" -- sensitive receiver configuration data (authentication tokens, TLS private keys) should be stored "on an encrypted filesystem or secret store" and handled via environment variable expansion.

Do not do -- resource utilization: Heading: "Safeguard resource utilization" -- "Batching your telemetry and limiting the memory available to your Collector can prevent out-of-memory errors and usage spikes." This is stated for the Collector generally (with an exporter sending-queue example), and is recorded here as the closest stated receiver-adjacent resource guidance; the page does not phrase it as a receiver setting.

## Q6. Core receiver names the current docs list, with the doc version

Claim: The fetched registry page lists receivers from three distributions and marks which ship in core. The Collector page (latest modified November 25, 2026) pins the releases version at v0.166.0, and the registry page's per-receiver README links resolve at v0.166.0. This Finding lists only the receivers the registry page marks as included in the core distribution; the full contrib list is not inventoried, per the brief.

- Heading: "Receivers" -- https://opentelemetry.io/docs/collector/components/receiver/ -- "Last modified March 16, 2026". The registry table's Distributions column distinguishes core, contrib, K8s, and otlp. Rows marked "contrib, core" or "contrib, core, K8s" are the core set:

  - No-op Receiver -- "contrib, core" -- beta/beta/beta
  - OTLP Receiver -- "contrib, core, K8s, otlp" -- stable/stable/stable
  - File Log Receiver -- "contrib, core, K8s" -- logs beta
  - Host Metrics Receiver -- "contrib, core, K8s" -- metrics beta, logs development
  - Jaeger Receiver -- "contrib, core, K8s" -- traces beta
  - Kafka Receiver -- "contrib, core" -- beta/beta/beta
  - Prometheus Receiver -- "contrib, core, K8s" -- metrics beta
  - Zipkin Receiver -- "contrib, core, K8s" -- traces beta

Per-row stability markers are the page's Traces/Metrics/Logs columns (alpha/beta/stable/development/unmaintained/-). Per-receiver README links on the page resolve at the v0.166.0 tree of opentelemetry-collector-contrib (or opentelemetry-collector for the No-op and OTLP receivers), matching the releases version v0.166.0 stated on the Collector page.

Separately, the Configuration page's receiver example (quoted in Q3) names eight receivers as configuration examples -- fluentforward, host_metrics, jaeger, kafka, opencensus, otlp, prometheus, zipkin -- with data-source comments. That example list is not the core list: fluentforward and opencensus are marked contrib-only on the registry page, and the example predates the current registry. This Finding records both lists and does not merge them.

Doc version stated for Q6: the registry page's own last-modified date (March 16, 2026) plus the releases version it links against (v0.166.0), and the Collector page's last-modified date (November 25, 2026) which states v0.166.0. No "core is complete/incomplete" statement is made: the Configuration page says only "Many receivers come with default settings" and defers per-receiver detail to READMEs, and the registry page's Note says components marked unmaintained "may not receive regular updates or bug fixes" without naming a core-completeness rule for receivers.

## Gaps

- No shared receiver settings block is stated on the fetched pages. Q3 answers with the two stated type-wide rules and the per-implementation example; per-receiver defaults, endpoints, and settings live in per-receiver READMEs (linked at v0.166.0) that were not quoted. Declared here, not inferred.
- No explicit "a receiver does not ..." exclusion is stated on the fetched pages. Q1 gives the structural boundary (receivers collect; processors transform; exporters send) and does not add exclusion wording.
- No receiver-level limit, receiver ordering rule, or receiver retry/queue behavior is stated on the fetched pages. Q5 Gaps receiver retry/queue internal settings per implementation and does not borrow exporter queue/retry settings for receivers.
- The Configuration page's component-example sample output states "version: 0.143.0" as sample build info; the current releases version pinned by the Collector page is v0.166.0. The discrepancy is recorded, not resolved.
- Collector configuration schema / config version is not stated on the Configuration page (same gap as findings-2026-12-08-otel-academy-Qset-B Q2). Page last modified October 23, 2026.
- The brief's repo pin (git@github.com:untergeek/OTEL-Academy.git main a79c47a14622c6ee4faa438250469e9f855444ce) is not a fact source and was not used as one.
