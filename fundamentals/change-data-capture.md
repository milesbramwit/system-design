# Change Data Capture (CDC)

## What is it?

Change Data Capture is a way of detecting changes to a database and making them available to other systems. When a row is inserted, updated, or deleted, we can publish a corresponding event without having to query the database repeatedly.

## Why use CDC?

Suppose we store user profiles in PostgreSQL and maintain a separate Elasticsearch index. Whenever a profile changes, both stores need to be updated.

We could have the application write to both systems, but one write could succeed while the other fails. This is known as the dual-write problem.

Instead, PostgreSQL can remain the source of truth, and we can use CDC to update Elasticsearch asynchronously.

## How it works

Most relational databases maintain a transaction log to record changes. In PostgreSQL, this is the write-ahead log (WAL).

A CDC connector, such as Debezium, can consume committed changes from the database through logical decoding and publish them to a stream such as Kafka.

```mermaid
flowchart LR
    A[Application] -->|Writes| D[(PostgreSQL)]
    D -->|WAL changes| C[CDC Connector]
    C --> K[Kafka]
    K --> W[Consumer]
    W --> S[(Search Index)]
```

For example, an update might produce an event like:

```json
{
  "operation": "UPDATE",
  "table": "users",
  "before": {"id": 123, "name": "John"},
  "after": {"id": 123, "name": "Jake"}
}
```

The consumer can then update the search document for user 123. The exact structure of the change event depends on the connector.

## Trade-offs

- The application only writes to one database.
- Multiple consumers can process the same changes for different purposes.
- The downstream systems are eventually consistent, so updates may not appear immediately.
- Consumers should be idempotent because changes may be delivered more than once.
- Changes for the same record should be processed in order to avoid overwriting newer data with older data.
- A stalled connector may cause transaction logs to accumulate.

When starting a new consumer, we generally need an initial snapshot of existing data followed by changes from a corresponding log position.

## Example

In the [Ticketmaster design](../designs/ticketmaster.md), PostgreSQL stores event, venue, and performer data. CDC publishes changes that an indexing worker uses to keep Elasticsearch up to date. Search results can tolerate the small delay between a database update and indexing.
