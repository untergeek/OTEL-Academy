---
measured_utc: 2026-12-08T02:25:23Z
host: hermes-researcher
topic: otel-101-qset-e
doc_type: Finding
---
# Q-set E — OTEL versus Elastic Agent and Beats, pinned to official Elastic primaries

Scope: Q-set E only. This Finding answers Q-set E from current official Elastic documentation on elastic.co for Beats, Elastic Agent, and EDOT or the OpenTelemetry Collector as those pages describe them. It does not answer Q-set C or Q-set D, and it does not re-answer findings-2026-12-08-otel-qset-a-how-it-works, findings-2026-12-08-otel-academy-Qset-B, or findings-2026-12-08-otel-elasticsearch-intake.

## 1. What the official Elastic docs say each part is

### 1a. Beats

Claim: Beats are open source data shippers that you install as agents on your servers to send operational data to Elasticsearch.

Heading: # Beats
URL: https://www.elastic.co/docs/reference/beats
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "Beats are open source data shippers that you install as agents on your servers to send operational data to [Elasticsearch](https://www.elastic.co/products/elasticsearch)."

The same page lists what Elastic provides Beats for capturing: Audit data [Auditbeat]; Log files and journals [Filebeat]; Availability [Heartbeat]; Metrics [Metricbeat]; Network traffic [Packetbeat]; Windows event logs [Winlogbeat].

The same page states: "Beats can send data directly to Elasticsearch or through [Logstash](https://www.elastic.co/products/logstash), where you can further process and enhance the data, before visualizing it in [Kibana](https://www.elastic.co/products/logstash)."

### 1b. Elastic Agent

Claim ( Beats and Elastic Agent capabilities page ): Elastic Agent is a single agent for logs, metrics, security data, and threat prevention, deployable Managed by Fleet or in Standalone mode.

Heading: # Beats and Elastic Agent capabilities
URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted text: "Elastic provides two main ways to send data to Elasticsearch:" followed by "- **Beats** are lightweight data shippers that send operational data to Elasticsearch. Elastic provides separate Beats for different types of data, such as logs, metrics, and uptime. Depending on what data you want to collect, you may need to install multiple shippers on a single host." and "- **Elastic Agent** is a single agent for logs, metrics, security data, and threat prevention. The Elastic Agent can be deployed in two different modes:" with "Managed by Fleet" and "Standalone mode" bullets as listed on the page.

Claim ( Elastic Agent as an OpenTelemetry Collector page ): Starting with version 9.2, Elastic Agent runs an embedded OTel Collector; rather than managing separate Beats sub-processes, the agent collects data through an embedded OpenTelemetry (OTel) Collector process.

Heading: # Elastic Agent as an OpenTelemetry Collector
URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector
Version or date the page states: "Stack9.2+" at the top; page also states 9.2, 9.3, and 9.4 migration steps below.

Quoted text: "Starting with version 9.2, Elastic Agent runs an embedded [OTel Collector](https://www.elastic.co/docs/reference/edot-collector). Rather than managing separate Beats sub-processes, the agent collects data through an embedded OpenTelemetry (OTel) Collector process, leveraging the extensibility and interoperability of the OTel ecosystem. This architecture brings OTel capabilities while maintaining compatibility with existing Beats-based workflows and integrations."

### 1c. EDOT and the OTel Collector as described on the same Elastic pages

Claim ( EDOT vs upstream page ): Elastic OpenTelemetry are a set of OpenTelemetry distributions curated, tested, and supported by Elastic; Elastic Agent is a curated distribution that eliminates the assembly step required to build a production-ready Collector from upstream core and contrib components.

Heading: # Elastic OpenTelemetry compared to upstream
URL: https://www.elastic.co/docs/reference/opentelemetry/compatibility/edot-vs-upstream
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "Elastic OpenTelemetry are a set of OpenTelemetry distributions curated, tested, and supported by Elastic. Each Elastic OpenTelemetry component builds on its upstream counterpart, adding production-ready defaults, Elastic-specific capabilities, and official support backed by Elastic's Support Policy and SLAs."

Under heading ## [Elastic Agent] on that page: "The upstream OpenTelemetry project does not ship a single, recommended Collector distribution for production use. Instead, it offers a core Collector and a contrib Collector whose components have mixed stability levels. Assembling a production-ready Collector from these components requires careful selection, configuration, and testing." and "Elastic Agent is a curated distribution that eliminates this assembly step. It includes specific components and configurations optimized for Elastic Observability, and it ships with Elastic-specific components that are not available in contrib, such as the `elasticsearchexporter` for native ingestion into Elasticsearch and the `elasticapmintakereceiver` for backward-compatible APM intake."

Claim ( EDOT product page ): EDOT includes Elastic Agent (which packages OpenTelemetry Collector capabilities); Elastic Agent is the OpenTelemetry Collector component in EDOT: a curated set of receivers, processors, and exporters optimized for Elastic Observability.

Heading: # What is EDOT (Elastic Distributions of OpenTelemetry)?
URL: https://www.elastic.co/what-is/edot
Version or date the page states: no version or date stated on the fetched page text; page references "Starting with version 9.2" for Elastic Agent.

Quoted text: "EDOT (Elastic Distributions of OpenTelemetry) is Elastic's family of production-ready OpenTelemetry distributions tailored for Elastic Observability. It includes Elastic Agent (which packages OpenTelemetry Collector capabilities), EDOT language SDKs for seven supported languages, and Elastic Cloud Forwarders for serverless cloud environments."

Under heading ### Elastic Agent on that page: "Elastic Agent is the OpenTelemetry Collector component in EDOT: a curated set of receivers, processors, and exporters optimized for Elastic Observability. Starting with version 9.2, it runs on an embedded OpenTelemetry Collector built from the EDOT Collector. Elastic Agent also collects data beyond EDOT, running Elastic integrations through Beat receivers in the same process."

## 2. Explicit comparisons those docs state

2a. Beats versus Elastic Agent ( Beats and Elastic Agent capabilities page, heading ## [Choosing between Elastic Agent and Beats] ).

URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted text: "Elastic Agent is a single binary designed to provide the same functionality that the various Beats provide today. However, some functionality gaps are being addressed as we strive to reach feature parity."

The page states its comparison purpose as: "This article summarizes the features and functionality you need to be aware of before adding new Elastic Agents or replacing your current Beats with Elastic Agents."

No broader claim that the OpenTelemetry Collector replaces Beats is made on this page; the only replacement wording on this page is the one quoted above, about replacing Beats with Elastic Agents.

2b. Elastic Agent versus separate Beats sub-processes ( Elastic Agent as an OpenTelemetry Collector page, heading ## [Architecture overview] ).

URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector
Version or date the page states: Stack9.2+ on the page.

Quoted text: "Previously Elastic Agent acted as a supervisor that launched and managed individual Beats processes to collect telemetry (Filebeat, Metricbeat, and others), each running as a separate sub-process."

Quoted list: "- Elastic Agent embeds an OTel Collector as its runtime, eliminating the overhead associated with managing separate sub-processes." "- Instead of running as individual Beats processes, Beat inputs can run inside the OTel Collector as [Beat receivers]." "- Elastic Agent leverages OTel receivers and pipelines to ingest, process, and export telemetry data in a unified, standard manner within a single OTel Collector process, reducing the agent's footprint." "- Backward compatibility is preserved: existing Beats-based integrations continue to work through Beat receivers without configuration changes or changes to the collected data."

2c. Elastic Agent (Fleet-managed and standalone) versus upstream or third-party OTel Collector ( same page, heading ## [Collector type comparison] ).

URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector
Version or date the page states: Stack9.2+ on the page.

Quoted text: "Depending on your environment, you can use Elastic Agent (as described on this page), standalone Elastic Agent in OTel mode, or a third-party OpenTelemetry Collector to send OTel data to Elastic. The following table highlights the differences between these options in terms of management capabilities and feature support:" The table columns are: Collector | Fleet central monitoring | Fleet central management | Beat receivers | Logstash exporter | Elastic Defend | Cloud Security | Profiler. Rows: Elastic Agent (Fleet-managed); Elastic Agent (standalone); Upstream OTel Collector.

2d. EDOT versus upstream OpenTelemetry ( two pages ).

On https://www.elastic.co/docs/reference/opentelemetry/compatibility/edot-vs-upstream (heading # Elastic OpenTelemetry compared to upstream; no version or date stated on the page): a table compares Elastic OpenTelemetry and Upstream across Aspect rows: Configuration ("Pre-configured defaults for Elastic Observability." vs "Requires manual component selection and configuration."); Support ("Official Elastic support with SLAs." vs "Community support."); Integration; Components; Deployment; Central management; Compatibility; Updates. Quoted intro: "The following table summarizes the key differences:".

On https://www.elastic.co/what-is/edot (heading ## EDOT compared to upstream OpenTelemetry; no version or date stated on the page): Quoted text: "OpenTelemetry is a Cloud Native Computing Foundation (CNCF)-hosted, vendor-neutral framework for collecting, processing, and exporting telemetry as traces, metrics, and logs. EDOT and upstream OpenTelemetry both speak OTLP and can send data to any compatible back end. EDOT removes the component-selection, configuration, and production-testing work that a reliable upstream setup requires." and "Five dimensions separate a production EDOT setup from a hand-assembled upstream configuration: configuration defaults, support, bundled components, central management, and Elastic Stack compatibility."

No primary in this set states in so many words that the OpenTelemetry Collector replaces Beats as a product. The Collector-related replacement language in the primaries is the architecture change inside Elastic Agent (section 2b) and the Beat receiver preservation of Beats-based integrations.

## 3. Analogous parts — only where a primary states the analogy

3a. Primary-stated mapping: Beat input (with its processors) to Beat receiver.

Heading: ## [Beat receivers]
URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector
Version or date the page states: Stack9.2+ on the page.

Quoted definition: "A _Beat receiver_ is a Beat input and its associated processors, wrapped to run as an OTel receiver inside the OTel Collector. Beat receivers produce the exact same data, formatted according to the Elastic Common Schema (ECS), as current Beat inputs. Beat receivers don't output data in the OTLP schema."

This is the only part mapping in the primaries read that uses explicit definitional language for an analogy between a named Beats part and a named Collector part.

3b. Side-by-side part names with UNSTATED mapping.

Beats-side part names stated on https://www.elastic.co/docs/reference/fleet/beats-agent-comparison (Supported configurations table): Modules (Filebeat, Metricbeat); Input setting overrides; General settings; Project paths; External configuration file loading; Live reloading; Outputs; SSL; Index lifecycle management; Elasticsearch index template loading; Kibana endpoint; Kibana dashboard loading; Processors.

OTel Collector-side part names stated on https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector and https://www.elastic.co/what-is/edot: receivers; processors; exporters; service.pipelines. The EDOT page states Elastic Agent is "a curated set of receivers, processors, and exporters". The Elastic Agent as OTel Collector page shows an example `elastic-agent.yml` with `inputs` and `outputs` for Beats-based data collection and `receivers`, `exporters`, and `service.pipelines` for OTel-based data collection, e.g. `service.pipelines.metrics/...: receivers: [httpcheck/...] exporters: [elasticsearch/default]`.

Elastic Agent config part names stated on the same page: `inputs`; `outputs`; `receivers`; `exporters`; `service.pipelines` within a single `elastic-agent.yml`.

Mapping status: UNSTATED for every pairing of a Beats-side part name to a Collector-side part name except the Beat input (with its processors) to Beat receiver mapping in 3a. In particular, the primaries do not state that a Beat output corresponds to or is analogous to a Collector exporter, that a Beat module corresponds to a Collector receiver, or that a Beat processor corresponds to a Collector processor, using the words analogous, corresponds, replaces, or equivalent for those pairings. Both sides are listed above; the mapping for each remaining pairing is UNSTATED.

## 4. Config settings a primary correlates

4a. Beats configuration categories correlated to Elastic Agent support ( Beats and Elastic Agent capabilities page, heading ## [Supported configurations] ).

URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted rows: Modules (Filebeat, Metricbeat) | Supported through integrations. Standalone Elastic Agent also accepts module settings on an input or its streams. | Input setting overrides | Not configurable. Set to default values. | General settings | Many of these global settings are now internal to the agent and should not be modified. | Outputs | Configured through Fleet. | SSL | Supported | Processors | Processors can be defined at the integration level. Global processors, configured at the policy level, are currently under consideration.

This page is the primary that correlates those Beats configuration categories to Elastic Agent treatment, by category, not by individual setting name.

4b. Beat receiver configuration compatibility ( Elastic Agent as an OpenTelemetry Collector page, heading ### [Configuration compatibility] ).

URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector
Version or date the page states: Stack9.2+ on the page; rows for Stack9.2+, Stack9.3+, Stack9.4+ migration steps.

Quoted text: "The introduction of Beat receivers does not require configuration changes. Inputs and outputs remain consistent for integration data." and "When Beat receivers are enabled, Elastic Agent automatically translates the relevant parts of its standalone or Fleet-generated `elastic-agent.yml` file into an OTel Collector configuration." and "Elastic Agent generates the OTel Collector configuration internally."

The page also states Beat receivers can be configured in a standalone Elastic Agent manually as `filebeatreceiver` or `metricbeatreceiver`, with an example showing `receivers.filebeatreceiver.filebeat.inputs` and `receivers.metricbeatreceiver.metricbeat.modules`.

4c. Single-file coexistence of both config styles ( same page, heading ## [Elastic Agent with multiple data collection methods] ).

URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector
Version or date the page states: Stack9.2+ on the page.

Quoted text: "In practice, a single `elastic-agent.yml` can contain both an `inputs` and `outputs` section for Beats-based data collection and `receivers`, `exporters`, and `service.pipelines` sections for OTel-based data collection."

## Gaps

- Page dates: the fetched texts of the five elastic.co pages above carry no Last modified date. Page dates are therefore UNPINNED in this Finding; only the in-page version statements quoted above are pinned.
- Setting-level correlation: no primary in this set provides a setting-by-setting table mapping a named Beats setting to a named OTel Collector setting. The primaries correlate by category (Supported configurations table) and state automatic translation of `elastic-agent.yml` into OTel Collector configuration, but the individual setting mapping is UNPINNED / GAPPED. No correlation table is invented here.
- Analogies beyond section 3a: UNSTATED as recorded in section 3b.
- Whether the OTel Collector is described as replacing Beats as a product: UNSTATED in the primaries read. The replacement wording quoted in section 2a is about Elastic Agents replacing Beats, and section 2b describes an architecture change inside Elastic Agent where Beat inputs run as Beat receivers; no primary read states the Collector replaces Beats in those words.
