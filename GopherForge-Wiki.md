<picture>
  <source media="(max-width: 655px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-en-mobile-dark.png">
  <source media="(max-width: 655px)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-en-mobile.png">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-en-dark.png">
  <img src="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-en.png" width="100%" alt="GopherForge v2.5.0 · Open-source Go microservices starter kit with a React admin console">
</picture>

<p align="center">
  <a href="https://superiorchuo.github.io/gopherforge/"><strong>Live demo</strong></a> &nbsp;·&nbsp;
  <a href="https://superiorchuo.github.io/gopherforge/docs/en/"><strong>English documentation</strong></a> &nbsp;·&nbsp;
  <a href="https://superiorchuo.github.io/gopherforge/docs/architecture/gopherforge-system-architecture.html?lang=en"><strong>Interactive Architecture</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/SuperiorChuo/gopherforge/releases/tag/v2.5.0"><strong>v2.5.0 Release</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/SuperiorChuo/gopherforge/wiki/Home"><strong>中文首页</strong></a>
</p>

## What would you like to do?

| Task | Recommended reading |
| --- | --- |
| Run the stack locally and sign in | [Getting started →](https://superiorchuo.github.io/gopherforge/docs/en/guide/getting-started.html) |
| Explore the 12-service & dual-mode `allinone-core` topology | [Architecture overview →](https://superiorchuo.github.io/gopherforge/docs/en/guide/architecture.html) · [Interactive diagram →](https://superiorchuo.github.io/gopherforge/docs/architecture/gopherforge-system-architecture.html?lang=en) |
| Browse the full 697-path OpenAPI 3.1 contract | [Scalar API Reference →](https://superiorchuo.github.io/gopherforge/docs/api-reference.html?lang=en) · [API Guide →](https://superiorchuo.github.io/gopherforge/docs/en/reference/api.html) |
| Check RBAC, Permission Trace & 7/7 PostgreSQL RLS `strict` | [Roles & permissions](https://superiorchuo.github.io/gopherforge/docs/en/modules/rbac.html) · [Tenant boundaries](https://superiorchuo.github.io/gopherforge/docs/en/modules/tenant.html) |
| Deploy on Compose, Swarm or Kubernetes (Helm v3) | [Production deployment](https://superiorchuo.github.io/gopherforge/docs/en/reference/deployment.html) · [Kubernetes & Helm →](https://superiorchuo.github.io/gopherforge/docs/en/reference/kubernetes.html) |
| Review benchmarks, SLOs or upgrade paths | [Benchmarks & SLO](https://superiorchuo.github.io/gopherforge/docs/en/reference/benchmarks.html) · [Upgrade guide](https://superiorchuo.github.io/gopherforge/docs/en/reference/upgrade.html) |
| Diagnose startup, gateway `403`, or config issues | [Troubleshooting & FAQ →](https://superiorchuo.github.io/gopherforge/docs/en/reference/faq.html) |

## What's new in v2.5.0

- **Dual-Mode Kubernetes Helm Chart**: `platform/deploy/helm/go-admin-kit/` toggles cleanly between `allinone` (`allinone-core` 6-in-1 + 6 engines) and `microservices` (12 standalone HA services) (`allinone-core` 6-in-1 + 6 engines), shipping automated `cert-manager` internal gRPC mTLS (`templates/grpc-mtls.yaml`), `NetworkPolicy`, HPA, PDB, and `ServiceMonitor`.
- **Full-Stack `2+` HA Across All 12 Services**: Redis-backed `leader.RunSingleton` election and `cc` Redis Pub/Sub Hub eliminate every `replicas: 1` bottleneck.
- **Zero-Trust Perimeter & 7/7 PostgreSQL RLS `strict`**: Edge `internal-api-deny` (`403` via `noop@internal`), zero-restart mutual-TLS internal gRPC (`monitor:9081`, `audit:9082`, `identity:9083`) + `GRPC_INTERNAL_TOKEN`, and database-enforced `FORCE ROW LEVEL SECURITY` (DefaultDeny) across all 7 domains.

## Try the console

Sign in to the [live demo](https://superiorchuo.github.io/gopherforge/) (15 modules, 648 zero-backend endpoints) with any fictional username and password. Under **System Management → User Management**, find `zhangsan` and inspect his roles and Permission Trace Graph. Run the stack locally to verify real PostgreSQL writes and live filters.

## Trace a request in the source

To follow how the console lists notices in `v2.5.0`, trace the [React API client](https://github.com/SuperiorChuo/gopherforge/blob/v2.5.0/microservices/web/src/api/system/notice.ts) through the [Traefik Compose route](https://github.com/SuperiorChuo/gopherforge/blob/v2.5.0/microservices/docker-compose.yml) to the [Go route handler](https://github.com/SuperiorChuo/gopherforge/blob/v2.5.0/microservices/services/system/internal/api/routes.go) and [DAO query](https://github.com/SuperiorChuo/gopherforge/blob/v2.5.0/microservices/services/system/internal/dao/system/notice.go).

Passing `status=0` filters disabled notices; omitting `status` returns both enabled and disabled rows. The [Chinese walkthrough](https://github.com/SuperiorChuo/gopherforge/wiki/二次开发实战) demonstrates adding a `creator` filter end to end.

## Version compatibility

Examples in this wiki target [v2.5.0](https://github.com/SuperiorChuo/gopherforge/tree/v2.5.0) (schema migrations `000001`–`000104`). Start with a fresh database for new installs; projects upgrading from v1.x require a [separate migration plan](https://superiorchuo.github.io/gopherforge/docs/en/reference/upgrade.html).
