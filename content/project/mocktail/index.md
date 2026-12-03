+++
draft = false
date = '2026-11-16T10:00:00+07:00'
title = 'mocktail'
type = 'project'
description = 'Self-hostable API mocking in a single Rust binary that matches requests, templates responses from them, replays OpenAPI specs, and injects faults, with one core running natively on SQLite or on Cloudflare Workers.'
image = ['thumbnail.png']
repository = 'https://github.com/mnabila/mocktail'
demo = 'https://mocktail.mnabila.com'
category = 'saas'
status = 'shipped'
languages = ['rust', 'typescript']
tools = ['axum', 'sveltekit', 'sqlite', 'cloudflare-workers', 'openapi', 'docker']
+++

Mocking a backend usually forces a trade between control and convenience. Hosted services like Beeceptor or Postman's mock servers start in seconds, but your request definitions and your traffic logs live on someone else's infrastructure, behind an account and often a monthly bill. Self-hosted tools keep the data local, yet most are built for one deployment shape only, a desktop app, a JVM service like WireMock, or a serverless function, and none of them is the same tool whether you run it on a spare VM or push it to the edge.

mocktail is self-hostable API mocking in a single Rust binary. You point your app at it instead of a real or not-yet-built backend, and it matches the incoming request, returns a response templated from that request, replays an OpenAPI spec, injects faults, and logs every call for you to inspect. What makes it different is that one core runs two ways without changing the logic: a native binary backed by a single SQLite file, or a Cloudflare Worker backed by D1, with the same SvelteKit admin portal embedded in both. No account, no hosted service, no monthly bill, and your mocks and logs never leave your hardware.

## Problem Background

- **Mock definitions behind someone else's login**: hosted mock services keep your endpoints and your recorded traffic on their servers. For an internal or pre-release API, that is data I would rather not hand to a third party.
- **One tool per deployment shape**: the local mock tools I tried were each built for a single environment, a desktop app or a JVM service. Moving the same mocks from my laptop to a shared VM, or out to the edge, meant a different tool and a different config.
- **Heavy to operate for what it is**: a mock server should be one process I can start and forget, not a stack with an external database and a runtime to babysit.
- **Mocking a not-yet-built API is the common case**: frontend work routinely blocks on a backend that does not exist yet. I needed to stand up a believable endpoint and change its behavior, latency, errors, malformed bodies, without redeploying anything.

## Solution Overview

mocktail is a Rust workspace with a deliberately thin boundary between what it does and where it runs. The domain and application logic live in one crate that stays free of any runtime, networking, or database code. Everything environment-specific, the HTTP server, the storage, the process lifecycle, sits outside that crate as adapters. That split is what lets the exact same matching, templating, and OpenAPI logic compile into a native tokio binary on SQLite and into a wasm Cloudflare Worker on D1.

The admin side is a SvelteKit portal compiled into the binary, so a single process serves the portal, the admin API, and the mock runtime on one host. Traffic is routed by host: the admin host serves the portal, and each workspace answers on its own subdomain.

**Tech stack:** Rust (edition 2024), axum, tokio, SQLite, Cloudflare Workers + D1, SvelteKit, OpenAPI 2.0/3.x

**My role:** Sole developer, architecture, every crate, the SvelteKit portal and marketing site, and deployment

## System Architecture

The workspace is organized so the logic has no idea which runtime it is in. A request flows through the HTTP layer into the core, and the core reaches storage only through ports that an adapter fills in:

```mermaid
flowchart TB
    client["Your app / test suite"]
    portal["Embedded SvelteKit portal"]
    http["mocktail-http (axum)<br/>delivery + host routing"]
    core["mocktail-core<br/>matching, templating, OpenAPI, auth<br/>wasm32-clean, ports as traits"]
    sqlite["SQLite adapter (one file)"]
    d1["Cloudflare D1 adapter"]
    native[["mocktail-native<br/>tokio binary"]]
    worker[["mocktail-worker<br/>wasm32 Worker"]]

    client -->|mock traffic| http
    portal -->|admin API| http
    http --> core
    core --> sqlite
    core --> d1
    native --> http
    native --> sqlite
    worker --> http
    worker --> d1
```

```
crates/
  mocktail-core/          -- pure domain + application, wasm32-clean (no tokio, no net)
    modules/
      matching/           -- request matcher, path params, deterministic precedence
      mock/               -- stored mocks and templated responses
      openapi/            -- import (parse, preview, commit) and export
      auth/               -- OAuth2/OIDC, RBAC, explicit account linking
      collection/ folder/ -- how mocks are grouped and routed
  mocktail-http/          -- axum delivery layer + host routing, shared by both runtimes
  mocktail-infra-sqlite/  -- SQLite adapter implementing the core ports
  mocktail-native/        -- native binary: tokio, config.yaml, Dockerfile
  mocktail-worker/        -- Cloudflare Workers build (wasm32) backed by D1
frontend/                 -- embedded SvelteKit admin portal
website/                  -- the marketing site (mocktail.mnabila.com)
```

| Crate | Responsibility |
| --- | --- |
| `mocktail-core` | Pure domain and application logic: matching, precedence, templating, OpenAPI parse/preview/commit/export, auth and RBAC. No IO, builds for `wasm32`. |
| `mocktail-http` | axum delivery layer and host routing; serves the portal, admin API, and mock runtime. Shared by both runtimes. |
| `mocktail-infra-sqlite` | SQLite adapter that implements the core's storage ports for the native binary. |
| `mocktail-native` | The native binary: tokio runtime, `config.yaml`, Dockerfile, process lifecycle. |
| `mocktail-worker` | The Cloudflare Workers build (`wasm32`), storing data in D1. |

The core defines what it needs (storage, request dispatch) as trait ports and never implements them. `mocktail-infra-sqlite` fills those ports for the native binary, and a D1-backed adapter fills them inside the Worker. `mocktail-http` is the only place that speaks HTTP, which is why the two runtime crates are thin: each one wires the shared HTTP layer to its storage and hands off to the platform's event loop.

## Key Features

- **Host-routed workspaces with RBAC**: each workspace answers on its own subdomain (`{workspace}.host/{collection}/...`), scoped with `owner`, `editor`, and `viewer` roles.
- **Request matching with deterministic precedence**: match on method, path (`:param` or `{param}`), query, headers, and body (exact, regex, or JSON subset), with a defined order so overlapping rules never resolve ambiguously.
- **Response templating from the request**: build the reply out of what came in, with `{{path.x}}`, `{{query.x}}`, `{{header.x}}`, `{{body}}`, and helpers like `{{now}}`.
- **Proxy forwarding**: on a match, forward the request to a real upstream and return its response as-is, so a collection can be part live and part mocked.
- **Fault and latency injection**: add delays, malformed bodies, and connection resets to prove your app degrades gracefully against a failing upstream.
- **OpenAPI 2.0/3.x import and export**: import a spec (JSON or YAML) with a diff preview before committing, re-import to reconcile changes, or export a collection back to a spec.
- **SSO sign-in**: Google, GitHub, and GitLab OAuth2/OIDC, with explicit account linking rather than a silent merge by email address.
- **Per-collection IP allowlist and request logs**: restrict a collection by IP or CIDR (v4/v6), and inspect both matched and unmatched traffic to see what the client actually sent.

## Technical Challenges and Solutions

**Keeping one core that compiles for both a server and the edge.** The hard constraint is that `mocktail-core` has to build for `wasm32`, which rules out `tokio`, `std::net`, and anything that reaches for the clock or the filesystem directly. Everything the logic needs, storage, time, request dispatch, is declared as a trait port in the core and implemented as an adapter outside it: SQLite for the native binary, D1 for the Worker. The trade-off is that the core can never take a shortcut through IO, so even simple operations thread through a port and an `async-trait`, which adds indirection and a little boilerplate. In return, the matching, templating, and OpenAPI code is written once and runs unchanged in both runtimes.

**Multi-tenant host routing against Cloudflare's TLS rules.** Giving every workspace its own subdomain is clean in the app but collides with how certificates and wildcard DNS actually work on Cloudflare. Dot-form hosts (`acme.mocktail.example.com`) are sub-subdomains that Universal SSL does not cover, so they need Advanced Certificate Manager for a wildcard certificate. Hyphen-form hosts (`acme-mocktail.example.com`) stay one label deep and are covered, but Cloudflare rejects infix wildcard routes, so they have to be matched with a leading-`*` route plus a zone-wide wildcard DNS record. mocktail supports both forms through a `workspaceSeparators` setting. The trade-off is explicit: the dot form is prettier but costs an ACM subscription, the hyphen form is free but needs broader wildcard DNS, so I pushed the choice to config instead of picking one for everyone.

**Deterministic matching when several mocks could answer.** A single request can satisfy more than one stored matcher, for example a literal path and a regex that both fit. If resolution order is incidental, the same request can return different mocks across restarts. The matching module encodes an explicit precedence, where more specific matchers win, so a request always resolves to the same mock. The trade-off is that precedence is a fixed rule the user has to learn rather than a priority they hand-tune per mock, but it makes behavior reproducible, which matters more for a testing tool.

**SSO that refuses to merge accounts by email.** Linking a Google, GitHub, and GitLab identity into one account by matching email addresses is the convenient path, and it is also how accounts get taken over when a provider returns an email the user never verified. mocktail never auto-merges: linking a second provider to an existing account is an explicit action. The trade-off is a little more friction the first time you add a provider, in exchange for closing an account-takeover vector that silent email matching leaves open.

## Lessons Learned

**A runtime-free core buys you a second deployment target almost for free.** Forcing the domain logic to stay `wasm32`-clean felt like a constraint while writing it, but it is the only reason the same code runs as a VM binary and as an edge Worker. The discipline paid for itself the moment the second runtime existed.

**Multi-tenancy by hostname moves the hard part out of the code and into DNS and TLS.** The routing logic is small; the real work was certificates, wildcard records, and Cloudflare's rules about where a `*` may appear. Plan that infrastructure before promising per-tenant subdomains.

**Make the convenient-but-unsafe default impossible, not optional.** Auto-merging SSO accounts by email is the kind of shortcut that is fine until it is a breach. Deciding up front that linking is always explicit removed a whole class of problem instead of documenting around it.

**Config beats a default when reasonable people would choose differently.** The dot-versus-hyphen workspace host is a genuine trade with no universal winner, so it is a setting. Hard-coding either one would have made the tool wrong for half its users.

## Conclusion

mocktail is API mocking you run yourself, in one binary, without giving up the features that make a hosted service convenient. Point a client at it, shape the response from the request, forward to a real upstream when you want, break the upstream on purpose, and read back exactly what was sent, all on hardware you control.

```bash
git clone https://github.com/mnabila/mocktail
cd mocktail/crates/mocktail-native
make dev   # builds the SvelteKit portal and serves everything on http://localhost:8787
```

| Run it as | Backed by | Where it fits |
| --- | --- | --- |
| `mocktail-native` binary | a single SQLite file | a spare VM, a container, your laptop |
| `mocktail-worker` | Cloudflare D1 | the edge, with no server to run |

The full source is on [GitHub](https://github.com/mnabila/mocktail), and a live instance runs at [mocktail.mnabila.com](https://mocktail.mnabila.com). Mock the backend you do not have yet, on the hardware you already do.
