---
measured_utc: 2026-12-08T16:16:23Z
host: hermes-researcher
topic: otel-101-strengths-agent-beats
doc_type: Finding
---
# Elastic Agent and Beats — stated strengths and stated limits (official Elastic docs only)

Scope: Elastic Agent and Beats only. No Logstash, no Collector, no comparison between tools. This Finding goes deeper than findings-2026-12-08-otel-qset-e-agent-beats on stated limits only; it cites that prior Finding for the identity and comparison framing and does not re-answer it. A strength or weakness counts only when the official page states it, or states a limitation, caveat, experimental status, unsupported case, or "does not." No weakness is invented from silence.

Brief: work-2026-12-08-otel-101-strengths-brief.

## 1. What the current official overview says each tool is for

### 1a. Beats — strengths and purpose

Heading: # Beats
URL: https://www.elastic.co/docs/reference/beats
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "Beats are open source data shippers that you install as agents on your servers to send operational data to [Elasticsearch](https://www.elastic.co/products/elasticsearch)."

The same page lists what Elastic provides Beats for capturing: Audit data [Auditbeat]; Log files and journals [Filebeat]; Availability [Heartbeat]; Metrics [Metricbeat]; Network traffic [Packetbeat]; Windows event logs [Winlogbeat].

The same page states: "Beats can send data directly to Elasticsearch or through [Logstash](https://www.elastic.co/products/logstash), where you can further process and enhance the data, before visualizing it in [Kibana](https://www.elastic.co/products/logstash)."

Strength stated on the product page: Heading: ## Lightweight data shippers
URL: https://www.elastic.co/beats
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "Beats is an open source platform for single-purpose data shippers. They send data from hundreds or thousands of machines and systems to Logstash or Elasticsearch."

Under heading ## Lightweight / ## Ship from the source. Plain and simple., the same page states: "Beats are great for gathering data. They sit on your servers, with your containers, or deploy as functions — and then centralize data in Elasticsearch. Beats ship data that conforms with [Elastic Common Schema (ECS)](https://www.elastic.co/guide/en/ecs/current/index.html), and if you want more processing muscle, they can forward to Logstash for transformation and parsing."

Under heading ## Plug & play / ## Accelerate the data-to-visualize experience with modules, the same page states: "[Filebeat](https://www.elastic.co/beats/filebeat) and [Metricbeat](https://www.elastic.co/beats/metricbeat) include modules that simplify collecting, parsing, and visualizing information from key data sources such as cloud platforms, containers and systems, and network technologies. Run a single command and explore away."

Under heading ## Extensible rogue / ## Missing a Beat? Don't. Build your own & share it., the same page states: "The cornerstone of every open source Beat is libbeat, the common library for forwarding data. Have a specialized protocol you need to monitor? Build it. We provide you the building blocks you need."

Under heading ## Insight into Environments / ## Track data lineage, the same page states: "Beats gather the logs and metrics from your unique environments and document them with essential metadata from hosts, container platforms like Docker and Kubernetes, and cloud providers before shipping them to the Elastic Stack."

### 1b. Elastic Agent — strengths and purpose

Heading: # Fleet and Elastic Agent overview, section ## [Elastic Agent]
URL: https://www.elastic.co/docs/reference/fleet
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "Elastic Agent is a single, unified way to add monitoring for logs, metrics, and other types of data to a host. It can also protect hosts from security threats, query data from operating systems, forward data from remote services or hardware, and more. A single agent makes it easier and faster to deploy monitoring across your infrastructure. Each agent has a single policy you can update to add integrations for new data sources, security protections, and more."

The same page, section ## [Elastic Agent policies], states: "Agent policies specify which integrations you want to run and on which hosts. You can apply an Elastic Agent policy to multiple agents, making it even easier to manage configuration at scale."

The same page states: "Having the policies automatically deployed is more convenient than doing it yourself by using SSH, Ansible playbooks, or some other tool."

The same page, section ## [Central management in Fleet], states: "Fleet provides a web-based UI in Kibana for centrally managing Elastic Agents and their policies." and "You can have any number of agents enrolled into each agent policy, which allows you to scale up to thousands of hosts."

The same page states: "When you make a change to an agent policy, all the agents receive the update during their next check-in. You no longer have to distribute policy updates yourself."

The same page, heading ### [Roll out changes to many Elastic Agents quickly], states: "This capability enables you to apply changes and trigger updates across many Elastic Agents so you can roll out changes quickly across your organization."

Heading: # Beats and Elastic Agent capabilities
URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted text: "**Beats** are lightweight data shippers that send operational data to Elasticsearch. Elastic provides separate Beats for different types of data, such as logs, metrics, and uptime. Depending on what data you want to collect, you may need to install multiple shippers on a single host." and "**Elastic Agent** is a single agent for logs, metrics, security data, and threat prevention. The Elastic Agent can be deployed in two different modes:" with "Managed by Fleet" and "Standalone mode" bullets as listed on the page.

The same page states the Fleet-managed strength: "Managed by Fleet — The Elastic Agent policies and lifecycle are centrally managed by the Fleet app in Kibana. The Integrations app also lets you centrally add integrations with other popular services and systems. This is the recommended option for most users."

The same page states the single-binary purpose: "Elastic Agent is a single binary designed to provide the same functionality that the various Beats provide today."

Heading: # Elastic Agent as an OpenTelemetry Collector
URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector
Version or date the page states: "Stack9.2+" at the top; page also states 9.2, 9.3, and 9.4 migration steps below.

Quoted text: "Starting with version 9.2, Elastic Agent runs an embedded [OTel Collector](https://www.elastic.co/docs/reference/edot-collector). Rather than managing separate Beats sub-processes, the agent collects data through an embedded OpenTelemetry (OTel) Collector process, leveraging the extensibility and interoperability of the OTel ecosystem. This architecture brings OTel capabilities while maintaining compatibility with existing Beats-based workflows and integrations."

Heading: # Elastic Agent (the EDOT Collector page, renamed in 9.5+)
URL: https://www.elastic.co/docs/reference/edot-collector
Version or date the page states: "Stack9.5+" with the note: "In previous versions, the **EDOT Collector** was a standalone product. From this version onwards, this OpenTelemetry collector capability is built into **Elastic Agent**."

Quoted text: "Elastic Agent includes a built-in OpenTelemetry Collector: an open-source distribution of the [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)." and "Built on OpenTelemetry's modular architecture, Elastic Agent offers a curated and fully supported selection of components designed for production-grade reliability."

## 2. Limitations, caveats, experimental status, unsupported cases, and "does not" sentences

All of the following are stated on the current official pages fetched 2026-12-08. Each is quoted with its heading, URL, and stated version or date.

### 2a. Feature-parity gap and the continue-using-Beats fallback (Elastic Agent)

Heading: # Beats and Elastic Agent capabilities, section ## [Choosing between Elastic Agent and Beats]
URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted text: "Elastic Agent is a single binary designed to provide the same functionality that the various Beats provide today. However, some functionality gaps are being addressed as we strive to reach feature parity."

The same section states the suitability test and the fallback: "If you are satisfied with all three steps, then Elastic Agent is suitable for your deployment. However, if any steps fail your assessment, you should continue using Beats, and review future updates or contact us in the [discuss forum](https://discuss.elastic.co/)."

The same page states the capability caveat: "Elastic Agent should support most of the features available on Beats and is updated for each release." — the word "most" is the stated limit.

### 2b. Supported outputs — explicit "no" rows for Elastic Agent (Beats supports them)

Heading: # Beats and Elastic Agent capabilities, section ## [Supported outputs]
URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted rows: Redis | Beats: yes | Fleet-managed Elastic Agent: no | Standalone Elastic Agent: no. File | Beats: yes | Fleet-managed Elastic Agent: no | Standalone Elastic Agent: no. Console | Beats: yes | Fleet-managed Elastic Agent: no | Standalone Elastic Agent: no.

The same section states the matrix caveat: "Note — Elastic Defend and APM Server have a different output matrix."

### 2c. Supported configurations — "Not configurable", "No longer applicable", "does not support", "doesn't need this", "under consideration"

Heading: # Beats and Elastic Agent capabilities, section ## [Supported configurations]
URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted rows: "Input setting overrides | Not configurable. Set to default values."; "General settings | Many of these global settings are now internal to the agent and should not be modified."; "External configuration file loading | Config is distributed through policy."; "Elasticsearch index template loading | No longer applicable"; "Kibana endpoint | New Elastic Agent workflow doesn't need this."; "Kibana dashboard loading | New Elastic Agent workflow doesn't need this."; "Processors | Processors can be defined at the integration level. Global processors, configured at the policy level, are currently under consideration."; "Autodiscover | Autodiscover is facilitated through [dynamic inputs]… Elastic Agent does not support hints-based autodiscovery."; "Internal queues | Fleet-managed Elastic Agent and Standalone Elastic Agent both support configuration of the internal memory queues by an end user. Neither support configuration of the internal disk queues by an end user."

### 2d. Capabilities comparison — explicit "no" rows and roadmap states

Heading: # Beats and Elastic Agent capabilities, section ## [Capabilities comparison]
URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted rows: "Central, remote agent policy management | Beats: no | Fleet-managed Elastic Agent: yes | Standalone Elastic Agent: no" with description "Elastic Agent policies can be centrally managed through Fleet. You have to manage Beats configuration yourself or with a third-party solution."; "Central, remote agent binary upgrades | Beats: no | Fleet-managed Elastic Agent: yes | Standalone Elastic Agent: no" with description "Elastic Agents can be remotely upgraded through Fleet. You have to upgrade Beats yourself or with a third-party solution."; "Secret management | Beats: yes | Fleet-managed Elastic Agent: no | Standalone Elastic Agent: no" with description "Elastic Agent stores credentials in the agent policy. Beats allows users to access credentials in a local [keystore]."; "Multiple configurations per host | Beats: yes | Fleet-managed Elastic Agent: no (uses input conditions instead) | Standalone Elastic Agent: no (uses input conditions instead)" with description "Elastic Agent uses a single Elastic Agent policy for configuration, and uses [variables and input conditions] to adapt on a per-host basis. Beats supports multiple configuration files per host, enabling third party solutions to deploy files hierarchically or in multiple groups, and enabling finer-grained access control to those files."; "Compatible with version control and infrastructure as code solutions | Beats: yes | Fleet-managed Elastic Agent: no (only using API) | Standalone Elastic Agent: yes" with description "Agent policies created in the Fleet UI can't be managed with external version control or infrastructure as code solutions. However, you could develop a solution that [uses the Fleet API or adds a preconfigured policy to Kibana]. Beats and Elastic Agent in standalone mode use a YAML file that is compatible with these solutions."; "Spooling data to local disk | Beats: yes | Fleet-managed Elastic Agent: no | Standalone Elastic Agent: no" with description "This feature is currently being [considered for development](https://github.com/elastic/elastic-agent/issues/3490)." — an explicit roadmap state, not a shipped feature.

### 2e. Elastic Agent install restrictions — single agent per host, writable filesystem, superuser

Heading: # Install Elastic Agents
URL: https://www.elastic.co/docs/reference/fleet/install-elastic-agents
Version or date the page states: no version or date stated on the fetched page text (page carries "StackGA9.3+" FIPS note and "Stack9.1+" journald note below).

Quoted text: "You can install only a single Elastic Agent per host. This restriction does not apply to containerized Elastic Agent, provided each container uses distinct volume mounts for its persisted state. Due to the fact that the Elastic Agent may read data sources that are only accessible by a superuser, Elastic Agent will therefore also need to be executed with superuser permissions."

The same page states the filesystem limit: "Elastic Agent requires a writable file system to operate. It needs to write configuration files, logs, and other runtime data during installation and normal operation. If you're running Elastic Agent in a containerized environment with a read-only root file system, you must provide a writable location for the agent to use."

The same page states the recommendation limit: Install "Fleet-managed Elastic Agent (recommended)" — "We recommend using Fleet management because it makes the management and upgrade of your agents considerably easier." Standalone is "reserved for advanced users only."

### 2f. Serverless restrictions — fleet/agent caps, Fleet Server unavailable, minimum version

Heading: # Fleet and Elastic Agent restrictions for Elastic Cloud Serverless
URL: https://www.elastic.co/docs/reference/fleet/fleet-agent-serverless-restrictions
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "A maximum of 30,000 Fleet-managed Elastic Agents can be connected to an Elastic Cloud Serverless project. This limit does not apply to standalone agents."; "The maximum supported number of Elastic Agent policies is 500."; "The minimum supported version of Elastic Agent supported for use with Elastic Cloud Serverless is 8.11.0."

The same page states the output restriction: "On Serverless, you can configure new Elasticsearch outputs to use a proxy, with the restriction that the output URL is fixed. Any new Elasticsearch outputs must use the default Elasticsearch host URL."

The same page states the upgrade caveat: "Elastic Agents are not automatically upgraded with the upgrade of the Serverless project. You can upgrade standalone or Fleet-managed Elastic Agents at your convenience."

The same page, section ## [Fleet Server], states: "On-premises Fleet Server is not currently available for use in a Serverless environment. We recommend using the hosted Fleet Server that is included and configured automatically in Serverless Observability and Security projects."

The same page states the Fleet Server proxy restriction: "On Serverless, you can configure Fleet Server to use a proxy, with the restriction that the Fleet Server host URL is fixed. Any new Fleet Server hosts must use the default Fleet Server host URL."

Note: the Install Elastic Agents page states a different Serverless agent cap ("The number of Elastic Agents that may be connected to an Elastic Cloud Serverless project is limited to 10 thousand.") than the restrictions page ("A maximum of 30,000 Fleet-managed Elastic Agents"). Both are quoted here as stated; this Finding records the discrepancy and does not reconcile it.

### 2g. Container restrictions — Linux only, no Fleet upgrade in container

Heading: # Run Elastic Agent in a container
URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-container
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "Running Elastic Agent in a container is supported only in Linux environments. For this reason, we don't provide Elastic Agent container images for Windows."

The same page states the upgrade limit: "When Elastic Agent runs inside a container, it cannot be upgraded through Fleet as it expects that the container itself is upgraded."

### 2h. Elastic Agent in OTel mode — support matrix stated on the Agent page (Agent page states a limit about Beats)

Heading: # Elastic Agent as an OpenTelemetry Collector, section ## [Collector type comparison]
URL: https://www.elastic.co/docs/reference/fleet/elastic-agent-as-otel-collector
Version or date the page states: "Stack9.2+" at the top.

The table (columns: Collector | Fleet central monitoring | Fleet central management | Beat receivers | Logstash exporter | Elastic Defend | Cloud Security | Profiler) marks standalone Elastic Agent as "Planned" for Fleet central monitoring and "no" for Fleet central management, Elastic Defend, Cloud Security, and Profiler, with the footnote: "_Planned_ indicates that support is on the roadmap and not yet generally available."

The same page states the OTel-mode Fleet limit: "A standalone Elastic Agent can enroll into Fleet in the field if an in-place upgrade to Fleet-managed is required. Standalone Elastic Agent in OTel mode does not support enrollment into Fleet."

The same page, FAQ, states the automatic-asset limit: "The automatic asset installation from OTel content packages currently works only for data ingested by Elastic Agent. Data ingested with a third-party OpenTelemetry Collector does not trigger automatic asset installation." (This is stated here only because an official Agent page states the limit; the Collector itself is not assessed.)

The same page, FAQ, states the support-matrix caveat: "Will there be a separate operating system support matrix? No, the [Elastic system support matrix] does not change. Where Elastic does not provide Elastic Agent support for a specific operating system, you can deploy a third-party OpenTelemetry Collector supported by that vendor and send data to Elastic."

The same page states the Beat receiver output caveat: "Output support for Beat receivers varies by Elastic Agent version. Refer to [Configuration compatibility] for details." The Configuration compatibility section then gates Beat receiver defaults by version: Stack9.2+ self-monitoring uses Beat receivers by default with the Elasticsearch output; Stack9.3+ some metrics inputs use Beat receivers by default with the Elasticsearch output; Stack9.4+ all metrics inputs use Beat receivers by default, with support for the Elasticsearch, Logstash, and Kafka outputs.

The same page, FAQ, states the Beat receiver schema limit: "Beat receivers don't output data in the OTLP schema." — with the definition: "Beat receivers produce the exact same data, formatted according to the [Elastic Common Schema](https://www.elastic.co/docs/reference/ecs) (ECS), as current Beat inputs."

The same page, FAQ, states the ingest-pipeline difference: "Data collected by an OTel-native receiver follows OpenTelemetry semantic conventions. When this data arrives at the Elastic cluster, it bypasses ingest pipelines and is stored directly in an OTel-specific data stream."

### 2i. Elastic Agent inherits contrib-component limitations

Heading: # Elastic Agent (EDOT Collector page), section ## [Limitations]
URL: https://www.elastic.co/docs/reference/edot-collector
Version or date the page states: "Stack9.5+" with note "In previous versions, the **EDOT Collector** was a standalone product. From this version onwards, this OpenTelemetry collector capability is built into **Elastic Agent**."

Quoted text: "Elastic Agent inherits limitations from the contrib components it includes. Refer to [Limitations](https://www.elastic.co/docs/reference/opentelemetry/compatibility/limitations) for a complete list."

### 2j. Limitations of Elastic OpenTelemetry — stated limits that name the Agent's ingestion path

Heading: # Limitations of Elastic OpenTelemetry
URL: https://www.elastic.co/docs/reference/opentelemetry/compatibility/limitations
Version or date the page states: no version or date stated on the fetched page text.

Quoted intro: "While Elastic OpenTelemetry and OTel-native data collection already covers most of the core Observability use cases, the following limitations apply compared to data collection with classic Elastic data ingestion components."

Section ## [When to use the classic Elastic Stack ingestion components instead of Elastic OpenTelemetry] states the classic-component fallback: "Elastic OpenTelemetry already supports most core observability use cases, but in some scenarios, you may prefer to use classic Elastic ingestion components, such as Elastic Agent (Fleet-managed), APM Agent or APM Server:" followed by the stated cases: Real user monitoring (RUM) — "the Kibana **User Experience** app only shows data from the classic Elastic APM [browser agent]. If you rely on the User Experience app, continue using the classic browser agent."; Universal profiling — "This capability is currently only supported in the classic stack."; Existing integrations and dashboards — "Many prebuilt Elastic integrations and dashboards are designed for ECS-formatted data and may not work as expected with the OpenTelemetry semantic conventions without customization."; Managed processing of logs — "Elastic doesn't provide curated, centralized Elasticsearch ingest pipelines for OTel-native data. Process logs in the Collector instead, or define your own ingest pipeline."; Tail-based sampling — "If you need the full tail-based sampling capabilities of APM Server, use APM Server with an Elasticsearch output. Elastic OpenTelemetry does not provide a managed TBS."

Section ## [Centralized parsing and processing of data] states: "Elastic doesn't provide managed, centralized processing of OTel-native data. OTel-native data streams don't come with curated [Elasticsearch ingest pipelines] that parse and enrich your data for you."

Section ## [Limitations on managed Kubernetes environments] states: "Due to limitations with permissions on managed Kubernetes environments, such as GKE Autopilot or AWS Fargate, the default configurations and onboarding flows for Elastic OpenTelemetry don't fully work in those environments. This might result in decreased collection of data and certain observability views not showing that data."

Section ## [Tail-based sampling (TBS)] states: "If you need the full tail-based sampling capabilities of APM Server, use APM Server with an Elasticsearch output. Elastic OpenTelemetry does not provide a managed TBS service." with self-managed caveats: "Metric accuracy: Counts and rate metrics reflect sampled data, not total volumes."; "Service map coverage: Some edges between services may be missing."; "Impact on SLOs and alerts: SLOs and alerts that depend on request volume can be biased by sampling."; "Operational complexity: You are responsible for reliability, scaling, and tuning."

Section ## [Infrastructure and host metrics] states the hostmetrics gaps in a Limitation / Explanation table, including: "Host network panels do not display data in some Elastic Observability UIs." with explanation "Due to an contrib limitation, `host.network.*` metrics are not available from OpenTelemetry."; "MacOS collectors do not support CPU and disk metrics." with explanation "The `hostmetrics receiver` does not collect these metrics on macOS, leaving related fields empty."

Section ## [Metrics data ingestion] states the temporality limits: "Histograms and exponential histograms with `cumulative` temporality | The data points are dropped." and "Counters with `delta` temporality | Sums with `delta` temporality are stored as gauges." The Exemplars section states: "**Collector Elasticsearch exporter:** Exemplars are discarded when ingesting metrics."

Section ## [Additional information] states: "For backwards compatibility reasons, Kubernetes metrics and host metrics are ingested twice, once in OTel format and once in Elastic Common Schema (ECS) format."

### 2k. Fleet overview — standalone "recommended for advanced users only", Fleet Server Serverless unavailable

Heading: # Fleet and Elastic Agent overview
URL: https://www.elastic.co/docs/reference/fleet
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "Standalone mode requires you to manually configure and manage the agent locally. It is recommended for advanced users only."

The same page, section ## [Fleet Server], states the Serverless limit: "On-premises Fleet Server is not currently available for use in an [Elastic Cloud Serverless] environment. We recommend using the hosted Fleet Server that is included and configured automatically in Serverless Observability and Security projects."

The same page, section ## [Data streams make index management easier], states the index-granularity strength: "The data collected by Elastic Agent is stored in indices that are more granular than you'd get by default with the Beats shippers or APM Server."

### 2l. Beats — stated limits (YAML-only config; manual management; overlapping-path warning)

Heading: # Beats and Elastic Agent capabilities, section ## [Capabilities comparison]
URL: https://www.elastic.co/docs/reference/fleet/beats-agent-comparison
Version or date the page states: "Starting in version 7.14.0, Elastic Agent is generally available (GA)."

Quoted description (Configure from web UI or API row): "Beats can only be configured through YAML files." Quoted description (Central, remote agent policy management row): "You have to manage Beats configuration yourself or with a third-party solution." Quoted description (Central, remote agent binary upgrades row): "You have to upgrade Beats yourself or with a third-party solution." Quoted description (Single agent for all use cases row): "You'd need to install multiple Beats for these use cases."

Heading: # Load external configuration files
URL: https://www.elastic.co/docs/reference/beats/filebeat/filebeat-configuration-reloading
Version or date the page states: no version or date stated on the fetched page text.

Quoted text: "Filebeat can load external configuration files for inputs and modules, allowing you to separate your configuration into multiple smaller configuration files." and the Warning: "It is critical that two running inputs DO NOT have overlapping file paths defined. If more than one input harvests the same file at the same time, it can lead to unexpected behavior."

The same page states the permission caveat: "On systems with POSIX file permissions, all Beats configuration files are subject to ownership and file permission checks. For more information, see [Config File Ownership and Permissions]."

## 3. Enough quoted material for about two pages

Sections 1 and 2 above carry the quoted overview, strength, and limit sentences for Agent and Beats. No plugin inventory is included, per the brief. Classes of limit not stated on the fetched pages are listed under Gaps.

## Gaps

- Page dates: the fetched texts of the elastic.co pages above carry no Last modified date. Page dates are therefore UNPINNED in this Finding; only the in-page version statements quoted above are pinned.
- Serverless agent cap discrepancy: the restrictions page states "A maximum of 30,000 Fleet-managed Elastic Agents can be connected to an Elastic Cloud Serverless project" while the Install Elastic Agents page states "The number of Elastic Agents that may be connected to an Elastic Cloud Serverless project is limited to 10 thousand." Both are quoted as stated in this Finding; reconciliation is UNPINNED / GAPPED.
- Beats performance, resource, and throughput limits: no resource-requirement table for standalone Beats was fetched in this run. The Install Elastic Agents page carries an Elastic Agent resource table (CPU/RSS/size on disk) but no equivalent Beats table was read; Beats capacity limits are GAPPED.
- Experimental / beta status: no page fetched in this run carries an explicit "experimental" or "beta" label for Beats or Elastic Agent as a product. Experimental-status classes beyond the roadmap states quoted in 2d (spooling), 2h (standalone Fleet central monitoring "Planned"), and 2c (global processors "under consideration") are GAPPED.
- The Elastic OpenTelemetry limitations page is quoted in 2j only for limits that name the Elastic Agent ingestion path (classic components, TBS, managed processing, hostmetrics, temporality, exemplars, managed-Kubernetes permissions). The Collector as a product is not assessed in this Finding.
- No comparison between Agent/Beats, Logstash, and the Collector is drawn here, per the brief. The comparison page is Chief's to write.
