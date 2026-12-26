# Relay

> A real-time event delivery platform (WebSockets, SSE, gRPC, NATS) designed to scale to millions of connections

**Status:** under active development. See the [roadmap](docs/ROADMAP.md). Each feature below is checked off only once it's implemented and tested.

## Overview

- Relay is a multi-tenant pub/sub delivery platform, similar in spirit to Pusher or Ably. Publishers send events over REST or a bidirectional gRPC stream; subscribers receive them over WebSockets or SSE.
- The ingest API writes events to NATS JetStream for durability. Fan-out workers consume by channel and route each event only to the edge nodes that hold subscribers for that channel; edge nodes push to sockets through a bounded per-connection queue so one slow client can't block anyone else.
- Reliability: event IDs with a per-channel replay buffer in Redis Streams, so clients that reconnect with Last-Event-ID or a resume token get what they missed. Heartbeats reap dead connections, and deploys drain nodes gracefully with jittered reconnect hints to avoid a thundering herd.
- Security: tenant API keys for publishers, short-lived channel-scoped JWTs for subscribers, Origin checks, per-tenant quotas, and outbound webhooks signed with HMAC-SHA256 and protected against SSRF.
- Concurrency and scale: asyncio + uvloop edge nodes, one process per core with SO_REUSEPORT, CPU-heavy serialization offloaded to a process pool, and a GIL vs free-threaded Python benchmark. I built a distributed load generator to measure connections per node and p99 delivery latency.

## Architecture

```text
 publishers --REST / gRPC bidi--> [ Ingest API ] --> NATS JetStream (durable, per-channel subjects)
                                                          |
                                         [ Fan-out workers (process per core) ]
                                           channel -> edge-node map (Redis)
                                                          |
                        +------------------+--------------+-------------+
                        v                  v                            v
                  [ Edge node 1 ]    [ Edge node 2 ]   ...      [ Edge node N ]
                  asyncio+uvloop     WS + SSE sockets            bounded send queues
                        |                  |                            |
   clients <---WS/SSE---+------------------+---------- via Sentinel / L4 LB

 [ Auth/Presence svc (gRPC) ]   Redis: presence TTLs, replay ring buffers, quotas
 [ Webhook dispatcher ] --HMAC-signed POST--> customer servers   (retries + DLQ, SSRF guard)
```

## Concepts covered

| Concept | Where it shows up |
|---|---|
| Async I/O | Tens of thousands of long-lived sockets per process, heartbeats, bounded queues |
| Multiprocessing | SO_REUSEPORT edge workers; ProcessPool for serialization; fan-out worker processes |
| Multithreading | Thread pool for blocking SDK calls; GIL vs free-threaded fan-out benchmark |
| APIs | REST publish, gRPC bidi streaming, WebSockets, SSE with Last-Event-ID, webhooks |
| Queues | NATS JetStream streams, consumer groups, at-least-once delivery, DLQ for webhooks |
| Security | Scoped short-lived JWTs, API keys, Origin checks, quotas, HMAC webhooks, SSRF guard |
| Proxy | Runs behind Sentinel: Upgrade handling, idle timeouts, draining, L4 vs L7 for sockets |

## Tech stack

| Area | Choice |
|---|---|
| Language / runtime | Python 3.13+ (plus a 3.14 free-threaded build for benchmarks), asyncio, uvloop |
| Public APIs | FastAPI/Starlette: REST, WebSocket and SSE endpoints; Pydantic models |
| Internal APIs | gRPC (grpcio aio), protobuf managed with buf |
| Messaging | NATS JetStream (ADR compares Kafka and Redis pub/sub) |
| State | Redis: presence, replay buffers (Streams), quotas |
| Testing / perf | pytest-asyncio, custom multi-process asyncio load generator, k6, docker-compose |

## Scale journey

| Stage | What changes |
|---|---|
| v0 | One process, in-memory channel registry |
| v1 | Redis-backed fan-out so several nodes work behind a load balancer |
| v2 | NATS JetStream for durability and replay; separate ingest / fan-out / edge tiers |
| v3 | Channel sharding with consistent hashing, presence in Redis, graceful draining |
| v4 | Process per core, measured connections per node, capacity plan for 1M connections |

## Feature checklist

- [ ] **Scaffold + single-node pub/sub**
- [ ] **WebSocket delivery**
- [ ] **SSE delivery + replay**
- [ ] **Auth, tenancy, quotas**
- [ ] **Broker: NATS JetStream + multi-node**
- [ ] **gRPC services**
- [ ] **Presence, sharding, draining**
- [ ] **Signed webhooks**
- [ ] **Concurrency runtime + observability**
- [ ] **Load test + run behind Sentinel**

## Benchmarks

_Results will be published here with the hardware, commands and dates used._

## License

MIT
