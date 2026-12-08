---
measured_utc: 2026-12-08T17:12:18Z
host: researcher
topic: otel-101-enrich-processor-sources
doc_type: Finding
---
# What Collector processors mean by enrich, and which external sources each named processor uses

Scope: current official Collector docs at opentelemetry.io plus the v0.166.0 README.md files already cited in findings-2026-12-08-otel-101-qsetF-processors-full (resource detection, k8sattributes, geoip, lookup), fetched directly 2026-12-08, not via Firecrawl.

## 1. Where current official docs use enrich for processors

Two pages use the word. Both quote the same usage.

A. Heading Processors, URL https://opentelemetry.io/docs/collector/components/processor/ , footer Last modified March 16, 2026: Make collector component docs more translatable (#9402). Sentence: "Processors transform, filter, and enrich telemetry data as it flows through the pipeline." The same page header reads: "List of available OpenTelemetry Collector processors".

B. Heading with the pipeline list, URL https://opentelemetry.io/docs/collector/components/ , line: "Processors - Transform, filter, and enrich telemetry data". No version; current page as fetched 2026-12-08.

In both places enrich sits alongside transform and filter: a processor adds or modifies data as telemetry flows through the pipeline. Neither page defines enrich further, and neither names an external source.

Also checked 2026-12-08, zero occurrences of enrich: https://opentelemetry.io/docs/collector/configuration/ and https://opentelemetry.io/docs/collector/ .

Per-processor README uses of enrich at v0.166.0:
- Lookup: "The lookup processor enriches telemetry signals by performing external lookups to retrieve additional data." (heading Lookup Processor, processor/lookupprocessor/README.md)
- AWS ECS: "The aws_ecs_attributes processor enriches logs, metrics, traces and profiles with AWS ECS metadata for daemonset-style deployments on EC2, where a single collector runs per host and processes telemetry for all containers on that host." (heading AWS ECS Attributes Processor, processor/awsecsattributesprocessor/README.md)
- Kubernetes Attributes: "If data is sent to this processor before the metadata is synced, there will be no metadata to enrich the data with." and "After receiving a pod deletion event, the processor can keep the pod's metadata in its lookup cache for a short period before eviction. This grace window ensures that delayed spans, metrics, or logs that belong to the deleted pod can still be correctly enriched." (processor/k8sattributesprocessor/README.md)

## 2. Source type each named processor documents

Resource Detection, heading Resource Detection Processor, processor/resourcedetectionprocessor/README.md v0.166.0. Purpose sentence: "The Resource Detection processor can be used to detect resource information from the host, in a format that conforms to the OpenTelemetry resource semantic conventions, and append or override the resource value in telemetry data with this information." Source type: the host itself, plus the many named detectors under Supported detectors, each a named external system: Environment Variable, System metadata, Docker metadata, Heroku metadata, GCP Metadata, AWS EC2, Amazon ECS, Amazon EKS, AWS Lambda, Azure, Azure AKS, Consul, Kubeadm Metadata, OCI metadata, K8S API Metadata, OpenShift, Dynatrace, Hetzner, Akamai, Scaleway, Upcloud, Vultr, Digital Ocean, Openstack Nova, Alibaba Cloud ECS, Tencent Cloud CVM, IBM Cloud. That is host plus cloud/host metadata services and APIs. The page does not name one database for all detectors.

Kubernetes Attributes, heading Kubernetes Attributes Processor, processor/k8sattributesprocessor/README.md v0.166.0. Purpose sentence: "The Kubernetes Attributes Processor allows adding k8s metadata to resource attributes for spans, metrics and logs." Source type: Kubernetes. Text: "The processor automatically discovers k8s resources (pods), extracts metadata from them and adds the extracted metadata to the relevant spans, metrics and logs as resource attributes. The processor uses the kubernetes API to discover all pods running in a cluster, keeps a record of their IP addresses, pod UIDs and interesting metadata."

GeoIP, heading GeoIP Processor, processor/geoipprocessor/README.md v0.166.0. Purpose sentence: "The geoIP processor geoipprocessor enhances the attributes of a span, log, or metric by appending information about the geographical location of an IP address." Source type: a GeoIP database. The processor README lists the provider: "Supported providers: maxmind". The linked provider README (processor/geoipprocessor/internal/provider/maxmindprovider/README.md) says: "It leverages the geoip2-golang package to query geographical information associated with IP addresses from MaxMind databases." and "Supports GeoIP2-City and GeoLite2-City database types." and "database_path: local file path to a GeoIP2-City or GeoLite2-City database." So the named source is a MaxMind GeoIP database file on disk.

Lookup, heading Lookup Processor, processor/lookupprocessor/README.md v0.166.0. Purpose sentence quoted in section 1. Source type: external lookups, spelled out under Built-in Sources. Every lookup source the README documents:
1. noop - "No-operation source for testing" (internal/source/noop/README.md: "A no-operation source that always returns not-found. Useful for testing and benchmarking the processor overhead.")
2. yaml - "Key-value mappings from YAML files (optional periodic reload)" (internal/source/yaml/README.md: "Looks up keys from a YAML file loaded at startup. Supports both scalar values (1:1 mapping) and nested maps (1:N mapping)." config path to the YAML file)
3. csv - "Key-value mappings from CSV files, with or without a header (optional periodic reload)" (internal/source/csv/README.md: "Looks up keys from a CSV file.")
4. dns - "DNS lookups with caching" (internal/source/dns/README.md: "Performs DNS lookups supporting forward (A/AAAA) and reverse (PTR) record types." config server is the DNS server, empty uses system resolver)
Plus custom sources: the README documents adding them via WithSources, with an example factory named httplookup ("github.com/example/httplookup"), and a source contract. HTTP is therefore shown as an example custom source, not a built-in. The README states: "Custom lookup sources can be added using WithSources" and the example imports "github.com/example/httplookup".

So lookup sources named: files (YAML file, CSV file), DNS, plus an HTTP custom-source example, plus noop.

## Gaps

- No page in this scope names a database other than the MaxMind GeoIP databases in the geoip provider README. Resource Detection names host and cloud metadata systems and APIs, not a database. Kubernetes Attributes names the Kubernetes API, not a database. Lookup names YAML/CSV files and DNS, not a database. Do not infer a database for any of them.
- Flat files are named only by Lookup (YAML file, CSV file) and by GeoIP as the MaxMind database file path (database_path). Resource Detection and Kubernetes Attributes name no flat file. Do not infer one.
- HTTP is named only as an example custom lookup source in the Lookup README ("github.com/example/httplookup"). No built-in HTTP source is documented, and no other processor in scope names HTTP.
- The two docs pages that use enrich (registry, components index) do not define the word and do not name external sources. The per-processor enrich sentences above are the only processor-level definitions in this scope.
