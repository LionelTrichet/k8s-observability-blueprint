# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Changed

- Update the pinned stack: kind 0.33.0 with a Kubernetes 1.37.0 node image,
  kubectl 1.37.4, Helm 4.3.3, kube-prometheus-stack 96.2.1, OpenTelemetry
  Collector chart 0.184.3 and Tempo chart 3.2.2 (Tempo 3.1.2). Tempo 3
  replaces the compactor with a backend scheduler and worker; the chart
  renders `tempo.retention` into both, so the values file is unchanged.

### Security

- Update the demo's OpenTelemetry modules to v1.48.0, `google.golang.org/grpc`
  to v1.85.1 and `golang.org/x/net` to v0.65.0. govulncheck reported seven
  vulnerabilities reachable from the demo in the previous versions
  (GO-2026-6617, GO-2026-6612, GO-2026-6611, GO-2026-6603, GO-2026-6505,
  GO-2026-6348, GO-2026-6061).
- `make check` and CI run govulncheck v1.10.0 on the demo.
- Build the demo with Go 1.27.5. Go 1.27.1 carries standard library
  vulnerabilities fixed in later 1.27 patch releases.
- Pin the `golang` and distroless base images of the demo by digest.
- Pin `actions/checkout` and `actions/setup-go` by commit SHA, and move
  setup-go to v7.1.0.

## [0.1.0]

### Added

- Reproducible kind-based Kubernetes environment.
- Prometheus and Grafana through kube-prometheus-stack.
- Cross-namespace ServiceMonitor discovery.
- kube-state-metrics restart telemetry.
- Monolithic Tempo trace backend.
- OpenTelemetry Collector trace gateway.
- Instrumented Go demo workload.
- Prometheus application metrics.
- OTLP/gRPC tracing.
- Provisioned Grafana dashboard.
- Baseline telemetry verification.
- HTTP error validation scenario.
- Latency validation scenario.
- Kubernetes container-restart validation scenario.
- GitHub Actions end-to-end validation.
