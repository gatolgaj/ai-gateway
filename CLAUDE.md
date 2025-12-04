# CLAUDE.md - Envoy AI Gateway Development Guide

## Project Overview

Envoy AI Gateway is an open-source project for routing traffic from application clients to Generative AI services using [Envoy Gateway](https://github.com/envoyproxy/gateway). It implements a two-tier gateway pattern:

- **Tier 1 Gateway**: Centralized entry point for authentication, top-level routing, and global rate limiting
- **Tier 2 Gateway**: Fine-grained control for self-hosted model serving with endpoint picker support

### Supported AI Providers
OpenAI, Azure OpenAI, Google Gemini, Vertex AI, AWS Bedrock, Anthropic, Mistral, Cohere, Groq, Together AI, DeepInfra, DeepSeek, Hunyuan, SambaNova, Grok

---

## Quick Start Commands

```bash
# Build
make build.controller      # Kubernetes controller
make build.extproc         # External processor
make build.aigw            # Standalone CLI

# Test
make test                  # Unit tests
make test-coverage         # Coverage report
make test-extproc          # ExtProc integration tests
make test-controller       # Controller integration tests
make test-e2e              # Full E2E with kind cluster

# Pre-commit (required before PR)
make precommit             # All checks: lint, format, spellcheck, tidy

# Code Generation
make apigen                # Generate CRDs
make codegen               # Generate K8s clients/informers
make apidoc                # Generate API documentation
```

---

## Project Structure

```
cmd/
├── controller/            # Kubernetes controller (port 9443 webhook, 9090 metrics, 1063 gRPC)
├── extproc/               # Envoy external processor filter
└── aigw/                  # Standalone CLI (no K8s required)

internal/
├── metrics/               # OpenTelemetry metrics implementation
├── tracing/               # Distributed tracing with OpenInference
├── controller/            # K8s reconciliation logic
├── extproc/               # Request/response processing
├── apischema/             # Provider API schemas (OpenAI, Cohere, etc.)
├── mcpproxy/              # Model Context Protocol proxy
├── backendauth/           # Backend authentication
└── pprof/                 # Go profiling (port 6060)

api/v1alpha1/              # Custom Resource Definitions
manifests/charts/          # Helm charts for deployment
tests/                     # Unit, integration, E2E, benchmark tests
examples/                  # Configuration examples
```

---

## Enterprise Monitoring & Observability

### Prometheus Metrics

**Location**: `internal/metrics/`

**Gen AI Semantic Convention Metrics** (OpenTelemetry standard):
| Metric | Type | Description |
|--------|------|-------------|
| `gen_ai.client.token.usage` | Histogram | Token consumption by type |
| `gen_ai.server.request.duration` | Histogram | Request latency |
| `gen_ai.server.time_to_first_token` | Histogram | Streaming TTFT |
| `gen_ai.server.time_per_output_token` | Histogram | Streaming token rate |

**Standard Attributes**:
- `gen_ai.operation.name`: chat, completion, embeddings, rerank, image_generation, messages
- `gen_ai.provider.name`: openai, aws.bedrock, anthropic, etc.
- `gen_ai.request.model`, `gen_ai.response.model`, `gen_ai.original.model`
- `gen_ai.token.type`: input, output, cached_input

**Custom Header Mapping**: Map HTTP headers to metric attributes via `--metricsRequestHeaderAttributes`

**Endpoints**:
- Controller metrics: `:9090/metrics`
- AIGW CLI metrics: `:1064/metrics`

### Distributed Tracing

**Location**: `internal/tracing/`

**Features**:
- OpenInference semantic conventions for LLM observability
- Full request/response capture including prompts and completions
- Provider-specific span attributes (OpenAI, Cohere, etc.)
- Multiple propagators: B3, Jaeger, OT, AWS X-Ray

**Environment Variables**:
```bash
OTEL_SDK_DISABLED=false                    # Enable/disable exporters
OTEL_METRICS_EXPORTER=prometheus           # none|console|prometheus|otlp
OTEL_EXPORTER_OTLP_ENDPOINT=http://...     # OTLP collector endpoint
OTEL_AIGW_SPAN_REQUEST_HEADER_ATTRIBUTES=header1:attr1,header2:attr2
OTEL_AIGW_METRICS_REQUEST_HEADER_ATTRIBUTES=header1:attr1,header2:attr2
```

**Recommended Tracing Backends**:
- Phoenix/Arize for LLM-specific observability
- Jaeger for general distributed tracing
- OTEL Collector for flexible routing

### Access Logging

**Location**: `examples/access-log/`

Configure Envoy access logs with AI Gateway metadata including:
- Selected model and provider
- Token usage (input/output)
- Request duration and status

### Health Checks

**Kubernetes Probes** (configured in Helm):
- Liveness: gRPC port 1063
- Readiness: gRPC port 1063

**AIGW CLI**:
- HTTP health: `:1064/healthy`
- Docker HEALTHCHECK: `healthcheck` subcommand

### Performance Profiling

**pprof Server** (port 6060, disable with `DISABLE_PPROF=true`):
- `/debug/pprof/` - Index
- `/debug/pprof/profile` - CPU profile
- `/debug/pprof/heap` - Memory profile
- `/debug/pprof/trace` - Execution trace

---

## Enterprise Deployment Patterns

### Kubernetes Deployment

```bash
# Install CRDs
helm install ai-gateway-crds manifests/charts/ai-gateway-crds-helm/

# Install Controller
helm install ai-gateway manifests/charts/ai-gateway-helm/ \
  --set controller.logLevel=info \
  --set controller.metricsRequestHeaderAttributes="x-api-key:api_key,x-tenant-id:tenant_id"
```

**Key Controller Ports**:
- 9443: Webhook/APIs
- 9090: Prometheus metrics
- 1063: gRPC health/admin

### Standalone Mode (No Kubernetes)

```bash
# Run with Docker Compose
docker-compose -f cmd/aigw/docker-compose-otel.yaml up

# Ports
# 1975: OpenAI-compatible API
# 1064: Admin/metrics/health
```

### High Availability

- Enable leader election: `--enableLeaderElection=true`
- Configure cache sync timeout: `--cacheSyncTimeout=60s`
- Use namespaced reconciliation: `--watchNamespaces=ns1,ns2`

---

## Testing Patterns

### Unit Tests
```bash
make test                  # All unit tests
make test-coverage         # With coverage report
```

### Integration Tests
```bash
make test-extproc          # ExtProc without K8s (requires func-e)
make test-controller       # K8s integration via EnvTest
make test-crdcel           # CEL validation (K8s 1.31, 1.32, 1.33)
```

### E2E Tests
```bash
make test-e2e              # Full kind cluster tests
make test-e2e-aigw         # Standalone CLI tests
make test-e2e-upgrade      # Upgrade scenario tests
make test-e2e-namespaced   # Namespaced operation tests
```

### Benchmark Tests
```bash
go test -timeout=15m -run='^$' -bench=. ./tests/bench/...
```

---

## Key Configuration Files

| File | Purpose |
|------|---------|
| `Makefile` | Build automation and test targets |
| `Dockerfile` | Multi-stage container build (distroless) |
| `go.mod` | Dependencies (Go 1.25) |
| `.golangci.yml` | Linter configuration |
| `.testcoverage.yml` | Coverage thresholds |
| `manifests/charts/` | Helm deployment charts |

---

## Development Workflow

### Before Creating PR
```bash
make precommit test        # Must pass
git commit -s              # DCO sign-off required
```

### Common Development Tasks

**Adding a New Metric**:
1. Define in `internal/metrics/metrics.go`
2. Implement in `internal/metrics/metrics_impl.go`
3. Register in `internal/metrics/register.go`
4. Add tests in `internal/metrics/metrics_test.go`

**Adding Tracing for New Provider**:
1. Create handler in `internal/tracing/openinference/<provider>/`
2. Register span attributes per OpenInference conventions
3. Add VCR cassettes in `tests/extproc/vcr/cassettes/`

**Adding New CRD Fields**:
1. Modify types in `api/v1alpha1/`
2. Run `make apigen` to regenerate CRDs
3. Run `make codegen` to regenerate clients
4. Add CEL validation tests in `tests/crdcel/`

---

## Observability Best Practices

### Token Usage Monitoring
```yaml
# Prometheus alert example
- alert: HighTokenUsage
  expr: sum(rate(gen_ai_client_token_usage_bucket{token_type="output"}[5m])) > 10000
  labels:
    severity: warning
```

### Request Latency SLOs
```yaml
# P99 latency tracking
- record: gen_ai:request_duration:p99
  expr: histogram_quantile(0.99, sum(rate(gen_ai_server_request_duration_bucket[5m])) by (le, provider))
```

### Cost Attribution
Use custom header mapping to track costs by tenant/team:
```bash
--metricsRequestHeaderAttributes="x-tenant-id:tenant_id,x-cost-center:cost_center"
```

### Tracing for Debugging
Enable full request/response capture in development:
```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://phoenix:4317 ./aigw
```

---

## API Endpoints

### OpenAI-Compatible
- `POST /v1/chat/completions`
- `POST /v1/completions`
- `POST /v1/embeddings`
- `POST /v1/images/generations`

### Provider-Specific
- `POST /cohere/v2/rerank`
- `POST /anthropic/v1/messages`

### Admin/Metrics
- `GET /metrics` - Prometheus metrics
- `GET /healthy` - Health check
- `GET /debug/pprof/*` - Profiling (if enabled)

---

## Environment Variables Reference

| Variable | Default | Description |
|----------|---------|-------------|
| `OTEL_SDK_DISABLED` | false | Disable OTEL exporters |
| `OTEL_METRICS_EXPORTER` | prometheus | Metrics export target |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | - | OTLP collector endpoint |
| `DISABLE_PPROF` | false | Disable profiling server |
| `AIGW_RUN_ID` | random | Run identifier for XDG paths |

---

## Related Documentation

- [Official Docs](https://aigateway.envoyproxy.io/docs)
- [API Reference](https://aigateway.envoyproxy.io/docs/api/)
- [Metrics Guide](site/docs/capabilities/observability/metrics.md)
- [Tracing Guide](site/docs/capabilities/observability/tracing.md)
- [Access Logs Guide](site/docs/capabilities/observability/accesslogs.md)
