# nobet

**A job queue for .NET that lives in the PostgreSQL database you already have, tested by killing it.**

> **Status: planned.** There is no code here yet. This page is the design I am going to build against. If you need a queue today, use [Hangfire](https://www.hangfire.io/) or [Quartz.NET](https://www.quartz-scheduler.net/).

*Nöbet* is Turkish for standing watch.

## The problem

An order is saved, then the process dies before the confirmation email is queued. The customer has paid and hears nothing. With a separate message broker, the database and the queue can always disagree like this.

If the job is a row in the same database, it can be written in the same transaction as the order. Either both exist or neither does.

## Design

| Decision | Reason |
| --- | --- |
| Enqueue inside your own EF Core transaction | The job cannot be lost, or exist for an order that was rolled back |
| Workers claim rows with `FOR UPDATE SKIP LOCKED` | Many workers can share a table without waiting for each other |
| A claim is a lease that expires | A job held by a dead worker becomes available again |
| Every claim gets a higher number than the last | A worker that froze and woke up late cannot overwrite the result of its replacement |
| `LISTEN` / `NOTIFY` wakes workers, polling backs it up | Fast when things work, still correct when a notification is missed |
| Retries back off with jitter, then the job is parked | One broken job does not take the queue down with it |

## The promise

Delivery is **at least once**. A worker can finish the work and die before saying so, and no queue can hide that. nobet will give each job a stable key, so a handler can recognise work it has already done.

## How it will be tested

A test runs real worker processes against a real PostgreSQL and kills them at random points, thousands of times. After each run it checks:

- every committed job was completed or parked, none vanished,
- no job exists for a transaction that was rolled back,
- no result was written by a worker whose lease had expired.

## Milestones

1. **Core.** Table, enqueue in a transaction, claim, complete.
2. **Failure.** Leases, claim numbers, retries, parked jobs.
3. **Crash test.** The harness above, running in CI.
4. **Operations.** Scheduled jobs, metrics through OpenTelemetry, a page listing parked jobs.
5. **Benchmark.** Published with the script and the hardware it ran on.

## Stack

C# on .NET 10, PostgreSQL, EF Core for the transactional enqueue.

## Türkçe

nobet, .NET için PostgreSQL üzerinde çalışan bir iş kuyruğu olacak. İş, siparişle aynı transaction içinde yazıldığı için süreç yarıda ölse bile kaybolmayacak. Testleri, çalışan işçileri rastgele anlarda öldürüp hiçbir işin kaybolmadığını kontrol edecek. Henüz kod yok, bu sayfa tasarımı anlatıyor.

[Yunus Emre Durak](https://yunusemredurak.com.tr)
