<picture>
  <source media="(max-width: 655px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-en-mobile-dark.png">
  <source media="(max-width: 655px)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-en-mobile.png">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-en-dark.png">
  <img src="https://raw.githubusercontent.com/SuperiorChuo/gopherforge/main/docs/screenshots/hero-banner-en.png" width="100%" alt="GopherForge · Open-source Go microservices starter kit with a React admin console">
</picture>

<p align="center">
  <a href="https://superiorchuo.github.io/gopherforge/"><strong>Live demo</strong></a> &nbsp;·&nbsp;
  <a href="https://superiorchuo.github.io/gopherforge/docs/en/"><strong>English documentation</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/SuperiorChuo/gopherforge/releases"><strong>Release notes</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/SuperiorChuo/gopherforge/wiki/Home"><strong>中文首页</strong></a>
</p>

## What would you like to do?

| Task | Recommended reading |
| --- | --- |
| Run the stack locally and sign in | [Getting started →](https://superiorchuo.github.io/gopherforge/docs/en/guide/getting-started.html) |
| Find the service that handles an API request | [Architecture overview →](https://superiorchuo.github.io/gopherforge/docs/en/guide/architecture.html) |
| Check who can view and edit records | [Roles and permissions](https://superiorchuo.github.io/gopherforge/docs/en/modules/rbac.html) · [Tenant boundaries](https://superiorchuo.github.io/gopherforge/docs/en/modules/tenant.html) |
| Plan a deployment or upgrade | [Deployment options](https://superiorchuo.github.io/gopherforge/docs/en/reference/deployment.html) · [Upgrade guide](https://superiorchuo.github.io/gopherforge/docs/en/reference/upgrade.html) |
| Diagnose startup and configuration issues | [Troubleshooting →](https://superiorchuo.github.io/gopherforge/docs/en/reference/faq.html) |

## Try the console

Sign in to the [demo](https://superiorchuo.github.io/gopherforge/) with a made-up username and password. Under **System Management → User Management**, find `zhangsan` and note the assigned role. Look up its code in **Role Management**. The demo uses sample data in the browser. Run the stack locally to test permissions, database writes and API filters.

## Trace a request in the source

To see how the console loads notices, follow the [React request](https://github.com/SuperiorChuo/gopherforge/blob/v2.2.0/microservices/web/src/api/system/notice.ts#L4-L9) through the [gateway](https://github.com/SuperiorChuo/gopherforge/blob/v2.2.0/microservices/docker-compose.yml#L341-L354) to the [Go route](https://github.com/SuperiorChuo/gopherforge/blob/v2.2.0/microservices/services/system/internal/api/routes.go#L121-L130) and the [database query](https://github.com/SuperiorChuo/gopherforge/blob/v2.2.0/microservices/services/system/internal/dao/system/notice.go#L31-L55).

Passing `status=0` selects disabled notices. Omitting `status` includes both enabled and disabled notices. The [Chinese walkthrough](https://github.com/SuperiorChuo/gopherforge/wiki/二次开发实战) shows how to add a filter for the person who created each notice.

## Version compatibility

The examples in this wiki use [v2.2.0](https://github.com/SuperiorChuo/gopherforge/tree/v2.2.0). Start with a fresh database. Version 2 uses a new schema baseline, so projects on v1.x need a [separate migration plan](https://superiorchuo.github.io/gopherforge/docs/en/reference/upgrade.html).
