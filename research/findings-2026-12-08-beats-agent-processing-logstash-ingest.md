---
measured_utc: 2026-12-08T16:55:00Z
host: hermes-researcher
topic: beats-agent-processing-location-logstash-ingest-pipelines
doc_type: Finding
---

# Where Beats / Elastic Agent processing happens after the shipper, and whether Logstash can run Elasticsearch ingest pipelines locally

Primaries are elastic.co docs only, fetched directly 2026-12-08. No OpenTelemetry Collector comparison. The cited catalog entry for `elastic_integration` in `findings-2026-12-08-otel-101-qset-g-catalog` was read via Atlas GET and is not relied on here; the plugin page below was read in full.

## Q1. Elasticsearch ingest pipelines as the place Beats or Elastic Agent data is parsed or enriched after it leaves the shipper

### 1a. Ingest pipelines run before indexing, after the shipper sends data

Heading: "Elasticsearch ingest pipelines"
URL: https://www.elastic.co/docs/manage-data/ingest/transform-enrich/ingest-pipelines
Version/date stated on the page: the fetched page states "Serverless / Stack" and states no numeric version and no page date. Fetch date 2026-12-08.

Quote:

> "Elasticsearch ingest pipelines let you perform common transformations on your data before indexing. For example, you can use pipelines to remove fields, extract values from text, and enrich your data."

> "A pipeline consists of a series of configurable tasks called processors. Each processor runs sequentially, making specific changes to incoming documents. After the processors have run, Elasticsearch adds the transformed documents to your data stream or index."

Heading: "Pipelines for Beats"
URL: same page, section anchor #pipelines-for-beats

Quote:

> "To add an ingest pipeline to an Elastic Beat, specify the `pipeline` parameter under `output.elasticsearch` in `<BEAT_NAME>.yml`. For example, for Filebeat, you'd specify `pipeline` in `filebeat.yml`."

Heading: "Pipelines for Fleet and Elastic Agent"
URL: same page, section anchor #pipelines-for-fleet-elastic-agent

Quote:

> "Elastic Agent integrations ship with default ingest pipelines that preprocess and enrich data before indexing. Fleet applies these pipelines using index templates that include pipeline index settings."

### 1b. Processors on the shipper are also a path, stated on the same Elastic docs set

Heading: "Transform and enrich data"
URL: https://www.elastic.co/docs/manage-data/ingest/transform-enrich
Version/date stated on the page: states "Serverless / Stack", no numeric version, no page date. Fetch date 2026-12-08.

Quote (Elastic Agent processors, at the source):

> "You can use Elastic Agent processors to sanitize or enrich raw data at the source. Use Elastic Agent processors if you need to control what data is sent across the wire, or if you need to enrich the raw data with information available on the host."

Quote (ingest pipelines, as the alternative that avoids shipper overhead):

> "You can use Elasticsearch ingest pipelines to enrich incoming data or normalize field data before the data is indexed. Elasticsearch ingest pipelines enable you to manipulate the data as it comes in. This approach helps you avoid adding processing overhead to the hosts from which you're collecting data."

Heading: "Agent processors"
URL: https://www.elastic.co/docs/reference/fleet/agent-processors
Version/date stated on the page: states "Serverless / Stack", no numeric version, no page date. Fetch date 2026-12-08.

Quote:

> "Elastic Agent processors are lightweight processing components that you can use to parse, filter, transform, and enrich data at the source."

Quote (ordering — shipper processors run before ingest pipelines):

> "Elastic Agent processors execute _before_ ingest pipelines, which means that your processor configurations cannot refer to fields that are created by ingest pipelines or Logstash."

Quote (the "what other options" table row, verbatim):

> "Sanitize or enrich raw data at the source | Use an Elastic Agent processor" and in the same table "Convert data to ECS, normalize field data, or enrich incoming data | Use ingest pipelines".

Corrections to premises in the brief: none. The brief did not assert that ingest pipelines are the only post-shipper path; both paths are quoted above.

## Q2. Executing Elasticsearch ingest pipelines inside Logstash, including a plugin that pulls pipelines from Elasticsearch and runs them locally

Yes. The official plugin is `elastic_integration` (Logstash filter plugin; docs also write it as `filter-elastic_integration` / `logstash-filter-elastic_integration`).

### 2a. Plugin page

Heading: "Elastic Integration filter plugin"
URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-elastic_integration
Version/date stated on the page: "Plugin version: v9.6.1" and "Released on: 2026-10-28".

Quote (Description):

> "Use this filter to process Elastic integrations powered by Elasticsearch Ingest Node in Logstash."

Quote (what it pulls and runs locally):

> "When you configure this filter to point to an Elasticsearch cluster, it detects which ingest pipeline (if any) should be executed for each event, using an explicitly-defined `pipeline_name` or auto-detecting the event's data-stream and its default pipeline."

> "It then loads that pipeline's definition from Elasticsearch and run that pipeline inside Logstash without transmitting the event to Elasticsearch."

Quote (what operations it uses to resolve definitions):

> "This plugin communicates with Elasticsearch to identify which ingest pipeline should be run for a given event, and to retrieve the ingest pipeline definitions themselves."

Quote (stated limit — supported subset only):

> "This filter can run Elasticsearch Ingest Node pipelines that are _wholly_ comprised of the supported subset of processors. It has access to the Painless and Mustache scripting engines where applicable:"

The Supported Ingest Processors table on the same page lists, with caveat "none" unless noted: `append`, `bytes`, `community_id`, `convert`, `csv`, `date`, `date_index_name`, `dissect`, `dot_expander`, `drop`, `fail`, `fingerprint`, `foreach`, `grok`, `gsub`, `html_strip`, `join`, `json`, `kv`, `lowercase`, `network_direction`, `pipeline` (resolved pipeline _must_ be wholly-composed of supported processors), `registered_domain`, `remove`, `rename`, `reroute`, `script` (`lang` must be `painless` (default)), `set`, `sort`, `split`, `trim`, `uppercase`, `uri_parts`, `urldecode`, `user_agent` (side-loading a custom regex file is not supported), `redact`, and `geoip` (requires MaxMind GeoIP2 databases). Any pipeline containing an unsupported processor therefore cannot run in Logstash — corroborated on the same page by the "Ingest Pipeline Creation Errors" entry: "unsupported processor ... indicates that the plugin is unable to create an ingest pipeline from the resolved pipeline configuration" (example given: `inference` processor).

Other stated limits on the same page: "Use of this plugin requires an active Elastic Enterprise subscription." and "This plugin requires Java 17 minimum with Logstash 8.x versions and Java 21 minimum with Logstash 9.x versions."

### 2b. How-to page corroborating local execution

Heading: "Using Logstash with Elastic integrations"
URL: https://www.elastic.co/docs/reference/logstash/using-logstash-with-elastic-integrations
Version/date stated on the page: states "Serverless / Stack", no numeric version, no page date. Fetch date 2026-12-08.

Quote:

> "Logstash can run the ingest pipeline component of your Elastic integration when you use the Logstash `filter-elastic_integration` plugin in your Logstash pipeline."

> "Adding the `filter-elastic_integration` plugin as the _first_ filter plugin keeps the pipeline's behavior as close as possible to the behavior you'd expect if the bytes were processed by the integration in Elasticsearch."

## Gaps

- No Beats-specific processor page was fetched; Beats processing is quoted only via the ingest-pipelines page's "Pipelines for Beats" section and the Transform-and-enrich page's Elastic Agent processors. A Beats processor list, if needed, is a separate Finding.
- The ingest-pipelines and Transform-and-enrich pages state no numeric version or page date, so freshness is by fetch date (2026-12-08) only.
- No claim is made here about processors absent from the Supported Ingest Processors table beyond the page's own "wholly comprised of the supported subset" rule and its unsupported-processor error example.
