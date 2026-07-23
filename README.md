# lablease-go

[![ci](https://github.com/spital/lablease-go/actions/workflows/ci.yml/badge.svg)](https://github.com/spital/lablease-go/actions/workflows/ci.yml)
**Every test runs with `go test -race`.** Correctness tests run against real PostgreSQL, never mocks.

`lablease` hands out exclusive, TTL-bounded leases on shared lab resources (test devices,
licenses, environments). It runs as N identical stateless Go replicas over a single PostgreSQL
source of truth.

> **The claim:** three Go replicas can concurrently acquire, renew, expire, and release
> PostgreSQL-backed leases without double-allocation or unsafe retries.

The correctness core — *no resource is ever held by two active leases* — is enforced at three
independent layers:

1. an allocation transaction using `SELECT ... FOR UPDATE SKIP LOCKED`, so concurrent replicas
   lock *different* rows instead of queueing on the same one;
2. guarded compare-and-set state transitions (`... WHERE state = 'active'`), so every transition
   is idempotent under duplicate processing;
3. a partial unique index `leases_one_active_per_resource` — even if every application-level
   protection failed, PostgreSQL itself refuses a second active lease.
