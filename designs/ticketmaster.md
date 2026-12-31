# Design Ticketmaster

## Functional Requirements

- Book tickets for an event.
- View events, including venue information and available seats.
- Search for events by name, location, type, and date.

## Non-Functional Requirements

- **Strong consistency for booking:** A ticket should never be sold to two users.
- **High availability for search and viewing events:** Slightly stale data is acceptable here.
- Reads significantly outnumber writes.
- Handle large traffic spikes for popular events.
- Low-latency search.

## Core Entities

| Entity | Fields |
| --- | --- |
| Event | id, venueId, performerId, name, description, type, startTime |
| Venue | id, name, address, city, latitude, longitude, seatMap, capacity |
| Performer | id, name, description, type |
| Ticket | id, eventId, seatId, price, currency, status, userId, reservationId, reservedUntil |

Use PostgreSQL to store these entities. Tickets belong to an event, so we can query them by eventId rather than storing an array of ticket IDs on the Event.

For assigned seating, add a unique constraint on (eventId, seatId) to prevent duplicate ticket records.

## API

```text
GET /events/:eventId
  -> Event & Venue & Performer & Ticket[]

GET /search?term={term}&location={location}&type={type}&date={date}
  -> Partial<Event>[]

POST /booking/reserve
  Header: Authorization (JWT or session token)
  Body: {ticketId}
  -> {reservationId, reservedUntil}

POST /booking/confirm
  Header: Authorization (JWT or session token)
  Body: {ticketId, reservationId, paymentMethodId}
  -> {bookingStatus}
```

The reservation ID identifies a specific hold, and the user ID comes from verified authentication. Use Stripe's client-side payment collection rather than sending raw card details through our backend.

For larger events, we could paginate tickets or retrieve them by seating section instead of returning every ticket at once.

## High-Level Design

```mermaid
flowchart LR
    C[Client] <--> G["API Gateway<br/>Auth, Rate Limiting, Routing"]
    G <--> S[Search Service]
    G <--> E[Event CRUD Service]
    G <--> B[Booking Service]
    S <--> DB[(PostgreSQL)]
    E <--> DB
    B <--> DB
    B <-->|Optional ticket lock| R[(Redis)]
    B <--> P[Stripe]
```

### Event CRUD Service

Retrieves events, venue information, performers, and tickets from PostgreSQL.

Since these endpoints are read-heavy and can tolerate some stale data, we can use read replicas and cache the relatively static event information.

### Search Service

The simplest implementation is to query PostgreSQL using a case-insensitive substring search:

```sql
SELECT e.id, e.name, e.start_time, v.name AS venue
FROM events e
JOIN venues v ON e.venue_id = v.id
WHERE e.name ILIKE '%' || $1 || '%'
  AND v.city = $2;
```

The problem with searching for a term anywhere in the name using `%term%` is that a normal B-tree index generally cannot help with the leading wildcard. We potentially have to scan a large portion of the data.

PostgreSQL trigram indexes could improve this, but at scale I would move search into a dedicated search engine.

### Booking Service

Booking involves two calls:

1. **Reserve:** Temporarily reserve a ticket for the user for 10 minutes.
2. **Confirm:** Collect payment through Stripe and mark the ticket as booked.

#### Reserving a Ticket

The main challenge is preventing two users from reserving the same ticket.

We can use an atomic conditional update in PostgreSQL:

```sql
UPDATE tickets
SET status = 'RESERVED',
    user_id = $2,
    reservation_id = $3,
    reserved_until = NOW() + INTERVAL '10 minutes'
WHERE id = $1
  AND (
      status = 'AVAILABLE'
      OR (status = 'RESERVED' AND reserved_until <= NOW())
  )
RETURNING reservation_id, reserved_until;
```

If the update returns a row, the reservation succeeded. If no row is returned, the ticket is unavailable (return HTTP 409 Conflict).

Concurrent updates to the same ticket are serialized by PostgreSQL. We don't want to hold a database transaction open for the entire 10-minute reservation period.

#### Confirming a Ticket

- Check that the reservation belongs to the user, has the matching reservation ID, and has not expired.
- Atomically change the ticket from `RESERVED` to `PAYMENT_PENDING` and record a payment attempt before contacting Stripe.
- Process payment through Stripe, using a stable idempotency key for that payment attempt so retries do not charge the user twice.
- If payment succeeds, mark the ticket as `BOOKED`. If payment fails definitively, release the ticket or allow the user to try again before the reservation expires.

```mermaid
flowchart LR
    A[AVAILABLE] -->|Reserve| R[RESERVED]
    R -->|Expires| A
    R -->|Confirm valid hold| P[PAYMENT_PENDING]
    P -->|Payment succeeds| B[BOOKED]
    P -->|Payment fails or is cancelled| A
```

Stripe and PostgreSQL cannot be updated in a single ACID transaction. If we lose the response from Stripe, use its webhook or reconcile the payment status using the recorded payment attempt. A pending payment should not expire like an ordinary reservation until its outcome is known.

All booking updates must check the reservation ID and current state. PostgreSQL is the source of truth, and booking reads/writes go through the primary. Failover must also preserve acknowledged bookings.

### What if a user never confirms their reservation?

There are a few ways to handle reservations expiring:

- **Cron job:** Periodically reset expired reserved tickets to AVAILABLE. The downside is the delay between the expiration and the next run.
- **Check the timestamp:** Treat a reserved ticket whose reservedUntil has passed as logically available, both when reading availability and trying to reserve it. A cron job can still clean up expired rows.
- **Redis distributed lock:** Store a lock for each reserved ticket with a TTL of 10 minutes. For example:

```redis
SET ticket:123:lock reservation-456 NX EX 600
```

`NX` means set the key only if it does not already exist, and `EX` sets its expiration in seconds. This is useful for quickly rejecting competing reservation attempts.

I would keep the reservation and expiration in PostgreSQL and use Redis as an optional optimization. A Redis lock could expire or disappear during failover, so it should not be the only thing preventing double booking. If we release a Redis lock early, we should only delete it if its value still matches our reservation ID, using an atomic check-and-delete.

Even if Redis goes down, PostgreSQL can continue to enforce the reservation rules.

## Deep Dives

### Optimize Search

Instead of searching PostgreSQL directly, use Elasticsearch (or OpenSearch).

The search engine tokenizes documents and creates an **inverted index**, mapping terms to the documents containing them.

```text
Event 1: "New York Jazz Festival"
Event 2: "New York Rock Concert"

new      -> [1, 2]
york     -> [1, 2]
jazz     -> [1]
festival -> [1]
rock     -> [2]
concert  -> [2]
```

This allows us to look up matching events by term rather than scanning the entire events table. We can also rank results by relevance and use built-in geospatial queries to find events within a given radius.

Store a denormalized event document that includes relevant performer and venue information so search does not require database joins.

#### How do we keep Elasticsearch up to date?

We could write to both PostgreSQL and Elasticsearch when an event changes, but one write could succeed while the other fails.

I would use **Change Data Capture (CDC)** instead.

```mermaid
flowchart LR
    DB[(PostgreSQL)] -->|Write-ahead log| CDC[CDC]
    CDC --> Q[Event Stream]
    Q --> W[Indexing Worker]
    W --> ES[(Elasticsearch)]
    S[Search Service] --> ES
```

Changes are captured from the database, published to a stream, and processed by a worker that updates the corresponding search documents. Changes to a venue or performer may require updating multiple event documents.

The search index will be eventually consistent, which is acceptable for search. Indexing throughput can lag behind database writes, but there should be relatively few updates to venue, performer, and event metadata. We should not index every ticket reservation.

#### Caching

- OpenSearch has built-in caching for frequently used filters and eligible repeated queries.
- We can also use Redis to cache results for common searches, with a short TTL.
- Use a CDN to cache public, non-personalized event information and search responses.

Live ticket availability and booking requests should not be served from a CDN cache.

### Scalability for Popular Events

Popular events may have thousands of users looking at the same seats. By the time a user selects a ticket, it may already be reserved by someone else.

#### Keeping Ticket Availability Up to Date

We could periodically poll the server, but this generates a lot of unnecessary requests for popular events.

| Approach | How it works |
| --- | --- |
| Long polling | Client sends a request that the server holds until there is an update or timeout. The client then reconnects. |
| Server-Sent Events (SSE) | The server continuously streams updates over an HTTP connection to the client. |
| WebSockets | A persistent bidirectional connection between client and server. |

I would use SSE since we only need the server to push ticket updates to users. Booking requests can still use normal HTTP.

The client initially fetches the seat map, then subscribes to updates for that event. Reservation, booking, and expiration changes can be published to subscribers. On reconnect, the client can refresh the current seat map.

This improves the user experience, but it doesn't guarantee that a displayed seat is still available when clicked. The booking service still makes the final decision.

#### Virtual Waiting Room

For extremely popular events, we can put users in a virtual waiting room before granting access to the live ticket selection and booking process.

- Maintain a queue per event using a Redis sorted set, with arrival time as the score (and a tie-breaker for simultaneous arrivals).
- Admit users in order as capacity becomes available. For users waiting before a sale opens, we could randomize their initial order to improve fairness.
- Use SSE to notify users when they can enter.
- Issue short-lived admission tokens that the gateway verifies before allowing access to booking endpoints.

The goal is to control the number of concurrent users attempting to book tickets, rather than allowing everyone to repeatedly query and reserve the same inventory.

## Advanced Design

```mermaid
flowchart LR
    C[Client] <--> CDN[CDN]
    CDN <--> G["API Gateway<br/>Auth, Rate Limiting, Routing"]

    G <--> S[Search Service]
    S <--> ES[(Elasticsearch / OpenSearch)]

    G <--> E[Event CRUD Service]
    E <--> DB[(PostgreSQL)]
    DB -.->|CDC via event stream| ES

    G <--> W[Virtual Waiting Room]
    W <--> Q[(Redis Sorted Set)]
    W -.->|SSE admission notification| C
    W -.->|Admission token| G

    G -->|Reserve / Confirm| B[Booking Service]
    B <--> DB
    B <-->|Optional ticket locks| R[(Redis)]
    B <--> P[Stripe]

    DB -.->|Committed ticket changes| U[Availability Updates]
    U -.->|SSE ticket updates| C
```

PostgreSQL remains the source of truth for tickets, while search, caching, and live seat updates can tolerate eventual consistency. The waiting room controls traffic before it reaches the booking service.
