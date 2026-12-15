[中文首页](https://github.com/SuperiorChuo/gopherforge/wiki/Home) · [Live demo](https://superiorchuo.github.io/gopherforge/) · [English documentation](https://superiorchuo.github.io/gopherforge/docs/en/) · [Release notes](https://github.com/SuperiorChuo/gopherforge/releases)

GopherForge is a Go and React starter project for building admin consoles. It includes role-based access control, multi-tenant user management, audit logs and monitoring. You can also add approval workflows, messaging, ticketing, call center features and AI tools.

## Try the console

Open the [demo](https://superiorchuo.github.io/gopherforge/) and sign in with sample credentials. Under **System Management → User Management**, find the user `zhangsan` and look up their role in **Role Management**. The demo serves sample data in the browser. Use a local stack to test real permissions, database writes and API filters.

## Choose a guide

| Goal | Where to start |
| --- | --- |
| Run the stack locally | Follow [Getting Started](https://superiorchuo.github.io/gopherforge/docs/en/guide/getting-started.html) with a fresh database. The [v2.2.0 source](https://github.com/SuperiorChuo/gopherforge/tree/v2.2.0) matches the examples in this wiki. |
| Locate a backend service | Start with the [architecture overview](https://superiorchuo.github.io/gopherforge/docs/en/guide/architecture.html), then match the request path to a [gateway route](https://github.com/SuperiorChuo/gopherforge/blob/v2.2.0/microservices/docker-compose.yml). |
| Understand access control | Read about [roles and permissions](https://superiorchuo.github.io/gopherforge/docs/en/modules/rbac.html) and [tenant boundaries](https://superiorchuo.github.io/gopherforge/docs/en/modules/tenant.html). |
| Plan a rollout | Review [deployment options](https://superiorchuo.github.io/gopherforge/docs/en/reference/deployment.html) and the [upgrade guide](https://superiorchuo.github.io/gopherforge/docs/en/reference/upgrade.html). Version 2 uses a new database baseline and does not support an in-place migration from v1.x. |

## Trace a request in the source

For the notice list, follow [the React request](https://github.com/SuperiorChuo/gopherforge/blob/v2.2.0/microservices/web/src/api/system/notice.ts#L4-L9) to [the Go route](https://github.com/SuperiorChuo/gopherforge/blob/v2.2.0/microservices/services/system/internal/api/routes.go#L121-L130) and [the database query](https://github.com/SuperiorChuo/gopherforge/blob/v2.2.0/microservices/services/system/internal/dao/system/notice.go#L31-L55). Passing `status=0` selects disabled notices. Omitting `status` includes both enabled and disabled notices. The [Chinese walkthrough](https://github.com/SuperiorChuo/gopherforge/wiki/二次开发实战) uses this distinction to show how to add another filter.
