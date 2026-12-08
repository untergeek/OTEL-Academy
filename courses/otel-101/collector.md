# OpenTelemetry Collector: stated strengths and stated limits

Course: OTEL 101. Content may move later. Quotes are from [findings-2026-12-08-otel-101-strengths-collector](https://viewer.untergeek.net/?id=findings-2026-12-08-otel-101-strengths-collector). Silence is not a weakness. Releases pin on the overview is v0.166.0, last modified 2026-11-25.

## What it is for

The Collector is a vendor-agnostic way to receive, process, and export telemetry. The introduction says it removes the need to run, operate, and maintain multiple agents or collectors, and that it supports open source formats such as Jaeger, Prometheus, and Fluent Bit sending to one or more backends.

Stated objectives: usable defaults, performance under varying loads, observability of itself, extensibility without touching core code, and one codebase deployable as an agent or a collector for traces, metrics, and logs.

The docs recommend running a collector alongside the service so the service can offload quickly and the collector can retry, batch, encrypt, or filter sensitive data. Sending straight to a backend is fine for getting started, and for development or small scale.

It is one binary. Receivers collect, processors transform, exporters send, connectors join pipelines, extensions add things like health checks.

## Stated limits

- Status is mixed. Core components have mixed stability. Each component's README is the maturity record.
- Configuring a receiver, processor, or exporter does not enable it. You must list it in a pipeline. The Collector requires at least one receiver and one exporter.
- Example configs bind `0.0.0.0`. The default host since v0.110.0 is localhost.
- `--set` cannot set a key that contains `.` or `=`. `print-config` is experimental. JSON format is unstable.
- One receiver shared by two pipelines is one instance. If a processor blocks, the other pipelines on that receiver stop receiving.
- Do not add collectors when the backend is already saturated or failed. That can make the overload worse.
- If the endpoint stays down longer than the retry window, the oldest queued data is dropped. Default maximum retry duration is 5 minutes. A crash with only an in-memory queue loses that data. A full disk can still lose data even with a WAL.
- The attributes processor works on span tags, not the span name. Trace processors other than tail sampling work on individual spans.
- Do not run the Collector as root. Some components increase risk. Observers such as the Kubernetes observer need extra RBAC.
- OpenTelemetry does not validate or endorse third-party distributions.
- Internal telemetry schema may break in a future release.
- Lower CPU or memory is not a win if less telemetry is exported than intended. Processor configuration can hit performance hard.

## Not stated

No fetched Collector page says, in those words, that the Collector does not store or visualize telemetry. No fetched page states a maximum throughput or a supported-platform list.
