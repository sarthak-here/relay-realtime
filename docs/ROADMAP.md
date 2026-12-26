# Relay roadmap

Built during days 11-20 of a 30-day build. Every day ends with a push.

## Day 11: Scaffold + single-node pub/sub

_Learn: Pub/sub model, idempotency keys, channel registry design_

- [ ] `chore: scaffold project with uv, ruff, mypy, pytest and CI`
- [ ] `feat(api): REST publish endpoint with Pydantic models and idempotency keys`
- [ ] `feat(core): in-memory channel registry and fan-out`
- [ ] `test: publish/subscribe unit tests`

## Day 12: WebSocket delivery

_Learn: WS protocol, ping/pong heartbeats, slow-consumer problem_

- [ ] `feat(ws): subscribe/unsubscribe message protocol`
- [ ] `feat(ws): ping/pong heartbeats and dead-connection reaping`
- [ ] `feat(ws): bounded per-connection send queue with slow-consumer disconnect`
- [ ] `test: WebSocket integration tests`

## Day 13: SSE delivery + replay

_Learn: SSE format, Last-Event-ID, Redis Streams as a ring buffer_

- [ ] `feat(sse): SSE endpoint with event ids and retry hints`
- [ ] `feat(replay): per-channel replay buffer in Redis Streams`
- [ ] `feat(replay): Last-Event-ID and WS resume-token catch-up`
- [ ] `test: reconnect and replay tests`

## Day 14: Auth, tenancy, quotas

_Learn: Authenticating WebSockets, token scoping, Origin checks_

- [ ] `feat(auth): tenant API keys for publishers`
- [ ] `feat(auth): short-lived channel-scoped JWTs for subscribers`
- [ ] `feat(auth): private and presence channel authorization with Origin checks`
- [ ] `feat(ratelimit): per-tenant publish and connection quotas`

## Day 15: Broker: NATS JetStream + multi-node

_Learn: Streams, consumers, ack semantics, at-least-once delivery_

- [ ] `docs(adr): choose NATS JetStream over Kafka and Redis pub/sub`
- [ ] `feat(broker): publish events to JetStream`
- [ ] `feat(fanout): fan-out workers with durable consumers`
- [ ] `feat(edge): edge nodes subscribe to node-specific subjects`
- [ ] `test: multi-node docker-compose integration test`

## Day 16: gRPC services

_Learn: Protobuf, four gRPC call types, deadlines and status codes_

- [ ] `feat(grpc): protobuf definitions and generated stubs via buf`
- [ ] `feat(grpc): internal Auth/Presence service on grpc.aio`
- [ ] `feat(grpc): bidirectional streaming publisher API`
- [ ] `test: gRPC service tests`

## Day 17: Presence, sharding, draining

_Learn: Consistent hashing, TTL-based presence, thundering herd_

- [ ] `feat(presence): presence tracking with TTL heartbeats in Redis`
- [ ] `feat(shard): consistent-hash channel to fan-out shard assignment`
- [ ] `feat(edge): graceful drain on SIGTERM with reconnect hints`
- [ ] `feat(client): jittered exponential reconnect backoff`

## Day 18: Signed webhooks

_Learn: HMAC signatures, replay windows, SSRF and DNS rebinding_

- [ ] `feat(webhooks): dispatcher with HMAC-SHA256 signature and timestamp`
- [ ] `feat(webhooks): retries with backoff, dead-letter queue and replay endpoint`
- [ ] `feat(security): SSRF guard blocking private ranges with pinned DNS resolution`
- [ ] `test: webhook signing and SSRF tests`

## Day 19: Concurrency runtime + observability

_Learn: Process-per-core sockets, offloading CPU work, free-threaded CPython_

- [ ] `feat(runtime): multi-process edge nodes with SO_REUSEPORT`
- [ ] `perf: offload heavy serialization to a process pool`
- [ ] `perf: benchmark GIL vs free-threaded Python for fan-out`
- [ ] `feat(obs): metrics for connections, delivery latency and consumer lag`

## Day 20: Load test + run behind Sentinel

_Learn: Load generator design, ephemeral ports, fd limits, capacity planning_

- [ ] `perf: distributed multi-process asyncio load generator`
- [ ] `perf: record max connections per node and p99 delivery latency`
- [ ] `feat(deploy): run Relay behind Sentinel with WS/SSE pass-through`
- [ ] `docs: README, ADRs and load-test results`

## Stretch goals

- [ ] Multi-region with geo-routing
- [ ] Message history API
- [ ] Client SDK in JS
