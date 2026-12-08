---
measured_utc: 2026-12-08T02:12:47Z
host: researcher
---

# Finding: official OpenTelemetry-to-Elasticsearch integration path (Elastic docs)

Scope: current Elastic documentation on elastic.co and, where Elastic cites it, the official OpenTelemetry Collector elasticsearch exporter on opentelemetry.io. No prior Atlas specs, fleet APM notes, blog posts, or chat cited. Sibling context: work-2026-12-08-otel-academy-generals-brief; findings-2026-12-08-otel-academy-Qset-B is not re-answered here.

## 1. What the docs say is the supported way to send OTel signals into Elasticsearch / Elastic Observability

Claim: The landing page calls the Elastic Cloud Managed OTLP Endpoint the recommended path for Serverless and Elastic Cloud Hosted, and Elastic Agent in gateway mode the required path for self-managed. It states: "The Elastic Cloud Managed OTLP Endpoint is GA for Elastic Cloud Serverless Observability and Security projects." and "The Elastic Cloud Managed OTLP Endpoint is not available for self-managed Elastic, ECE, or ECK deployments. You need an Elastic Agent running as a gateway." URL: https://www.elastic.co/docs/solutions/observability/get-started/opentelemetry/start-with-otel Version/date stated on the page: none printed; the page states "EDOT SDKs and Elastic Agent in OTel mode require Elastic Stack 8.16 or later for basic compatibility" and "Elastic Cloud Serverless has no version requirements."

Products the docs still document, each with URL and the version or date the page states:

- EDOT language SDKs (Elastic Distributions of OpenTelemetry) — https://www.elastic.co/docs/reference/opentelemetry/edot-sdks — page states: "Using EDOT SDKs directly with APM Server's OpenTelemetry intake endpoint is not supported." and "EDOT SDKs are meant to be used in combination with the Elastic Agent or the Elastic Cloud Managed OTLP Endpoint to ingest data into Elastic solutions from the EDOT SDKs. Other ingestion paths are not officially supported by Elastic." No page version or last-modified date printed.
- Elastic Agent as gateway — https://www.elastic.co/docs/reference/edot-collector/modes — cited by the landing page as the gateway reference. Version stated on the landing page: "Elastic Agent 9.2+" for the elasticapm processor path and "Elastic Agent 9.0-9.1" for the elastictrace path; "Elastic Agent 9.0-9.5: The gateway writes every signal to Elasticsearch through the elasticsearch exporter."
- Elastic Cloud Managed OTLP Endpoint (mOTLP) — https://www.elastic.co/docs/reference/managed-inputs/managed-otlp-endpoint — page states it "allows you to send OpenTelemetry data directly to Elastic Cloud using the OTLP protocol." No page version or last-modified date printed.
- Native Elasticsearch OTLP/HTTP endpoint — https://www.elastic.co/docs/manage-data/ingest/otlp-endpoint — page labels itself "Self-managed 9.2+" and "ECK / ECE". It states it "accepts OpenTelemetry Protocol (OTLP) requests on the same host and port as the other Elasticsearch APIs, under the `/_otlp` path" and "The intended client for this endpoint is a gateway Collector, not an application."
- elasticsearch exporter (Collector component) — Elastic reference page https://www.elastic.co/docs/reference/edot-collector/components/elasticsearchexporter returned "Page not found" on 2026-12-08; the landing page still documents its use: "It sends traces and logs using the `elasticsearch` exporter in the `otel` mapping mode." and "The `elasticsearch` exporter is only recommended for the gateway itself, not for edge collectors." Upstream opentelemetry.io page: not fetched, because the Elastic page that links it was unreachable; see Gaps.
- APM Server OTLP intake (.apm endpoint) — documented as legacy/not supported for EDOT. Quote from the mOTLP quickstart: "The APM Server or managed inputs OTLP intake (the `.apm` endpoint) is a legacy path that translates OTLP telemetry to ECS, whereas Elastic Cloud Managed OTLP Endpoint natively ingests OTLP data." and "This path is not recommended for new users, and EDOT SDKs are not supported here." URL: https://www.elastic.co/docs/solutions/observability/get-started/quickstart-elastic-cloud-otel-endpoint No page version or last-modified date printed.

## 2. Signals the current path accepts, and what the same page says it does not accept

Claim: For the Elastic Cloud Managed OTLP Endpoint path, the mOTLP reference page states: "The endpoint only writes to data streams with `logs-`, `metrics-`, or `traces-` prefixes." and under Limitations: "Universal Profiling is not available." and "Tail-based sampling (TBS) is not available." URL: https://www.elastic.co/docs/reference/managed-inputs/managed-otlp-endpoint No page version or last-modified date printed.

The landing page states the same limitations for that path: "Tail-based sampling (TBS) is not available. Configure head-based sampling at the edge before sending data." and "Universal Profiling is not available." URL: https://www.elastic.co/docs/solutions/observability/get-started/opentelemetry/start-with-otel

For the native Elasticsearch endpoint, the page states: "Profiles are not supported. To ingest profiles, use a distribution of the OpenTelemetry Collector that includes the Elasticsearch exporter, such as Elastic Agent." URL: https://www.elastic.co/docs/manage-data/ingest/otlp-endpoint Page labels: "Self-managed 9.2+", "ECK", "ECE". The same page also states the endpoint "does not run the `elasticapm` processor or `elasticapm` connector: traces are not enriched, no aggregated APM metrics are produced" — a stated non-support, quoted here as the page's limitation, not as a signal refusal.

## 3. Endpoint URL shape and authentication the page requires

Claim (Managed OTLP Endpoint, the path the landing page calls current for Cloud): the mOTLP reference page states: "To configure OpenTelemetry SDKs to send data directly to the Elastic Cloud Managed OTLP Endpoint, set the `OTEL_EXPORTER_OTLP_ENDPOINT` and `OTEL_EXPORTER_OTLP_HEADERS` environment variables." with example: `export OTEL_EXPORTER_OTLP_ENDPOINT="https://<motlp-endpoint>"` and `export OTEL_EXPORTER_OTLP_HEADERS="Authorization=ApiKey <key>"`. URL: https://www.elastic.co/docs/reference/managed-inputs/managed-otlp-endpoint No page version or last-modified date printed.

Claim (gateway/self-managed native endpoint): the Elasticsearch OTLP endpoint page states the path shape as `/_otlp` on the Elasticsearch host and port, with signal paths `/_otlp/v1/metrics`, `/_otlp/v1/logs`, `/_otlp/v1/traces`, and Collector config `endpoint: <es_endpoint>/_otlp` with header `Authorization: "ApiKey <api_key>"`. It states: "Elasticsearch only supports OTLP/HTTP, not OTLP/gRPC." URL: https://www.elastic.co/docs/manage-data/ingest/otlp-endpoint Page labels: Stack 9.2+ for metrics, Stack Preview 9.5+ for logs and traces.

No token value, API key value, or cluster address is reproduced here; the pages require the reader to copy the endpoint from the Elastic Cloud Console ("Application endpoints" > "OpenTelemetry" for Serverless, "Managed OTLP" for ECH) and to generate an API key.

## 4. Dos, don'ts, and migration notes the same documentation explicitly states

Quoted verbatim, each with heading and URL. A note counts only when the page states it.

- Heading "Your Elastic deployment", landing page (https://www.elastic.co/docs/solutions/observability/get-started/opentelemetry/start-with-otel): "Regardless of your deployment, do not point EDOT SDKs directly at the APM Server OpenTelemetry intake endpoint, as this configuration is not supported. EDOT SDKs work only when sending data through Elastic Agent or the Elastic Cloud Managed OTLP Endpoint."
- Heading "Instrument your applications", same landing page: "Avoid running an EDOT SDK alongside any other APM agent in the same application process. Running multiple agents can cause conflicting instrumentation, duplicate telemetry, or other unexpected behavior."
- Heading "Use the OTLP exporter at the edge", same landing page: "Don't point edge collectors or SDKs at the Elasticsearch `/_otlp` endpoint instead. It's a native Elasticsearch ingest API, so it stores traces without `elasticapm` enrichment and produces no pre-aggregated APM metrics, and many direct clients open many connections to Elasticsearch and send small batches."
- Heading "When to use the Elasticsearch OTLP endpoint", https://www.elastic.co/docs/manage-data/ingest/otlp-endpoint: "Don't send telemetry from applications or pods directly to `/_otlp`."
- Heading "Differences from the Elastic APM endpoint", https://www.elastic.co/docs/solutions/observability/get-started/quickstart-elastic-cloud-otel-endpoint: "The APM Server or managed inputs OTLP intake (the `.apm` endpoint) is a legacy path that translates OTLP data to ECS format before storage. Custom attributes land in `labels.*` with dots replaced by underscores. This path is not recommended for new users, and EDOT SDKs are not supported here."
- Migration note, heading "Before you begin" / intro of the landing page (https://www.elastic.co/docs/solutions/observability/get-started/opentelemetry/start-with-otel): "If you already use classic Elastic APM agents, Beats, or Elastic Agent and want to move to OpenTelemetry, refer to Switch to OpenTelemetry instead." (link target https://www.elastic.co/docs/solutions/observability/get-started/opentelemetry/switch-to-otel, not fetched in this run.)
- Heading "Support for EDOT SDKs", https://www.elastic.co/docs/reference/opentelemetry/edot-sdks: "Other ingestion paths are not officially supported by Elastic." and "Avoid using EDOT SDKs alongside any other APM agent, including Elastic APM agents."

## Gaps

- Elastic docs pages fetched on 2026-12-08 print no page version or "last modified" date in the extracted text; version pins above are the version labels printed on the pages (Stack 8.16/9.x, Agent 9.0-9.5/9.2+, Stack 9.2+/9.5+, 9.5.3). If a last-modified date is required, it is not pinned by these fetches.
- The Elastic elasticsearch exporter reference page https://www.elastic.co/docs/reference/edot-collector/components/elasticsearchexporter returned HTTP 404 on 2026-12-08, so the official opentelemetry.io elasticsearch exporter page was not reached through it and is not cited. The exporter is still named and scoped by the landing page and the /_otlp page, quoted above.
- The Switch to OpenTelemetry page (https://www.elastic.co/docs/solutions/observability/get-started/opentelemetry/switch-to-otel) was linked but not fetched; migration detail beyond the one quoted sentence is unpinned.
- mOTLP availability label: pages state GA for Serverless Observability/Security and ECH; no date for GA is printed on the fetched pages, so no GA date is pinned.
- Findings for Q-set A/B are not re-answered here.
