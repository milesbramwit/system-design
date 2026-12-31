# Real-Time Communication

## The problem

HTTP normally follows a request-response model. The client sends a request and the server responds.

What if the server has new information that it needs to send to the client, such as an incoming message or an update to ticket availability?

## 1. Polling

The client sends requests at regular intervals to check for updates.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Any updates?
    S-->>C: No
    C->>S: Any updates?
    S-->>C: No
    C->>S: Any updates?
    S-->>C: New data
```

Simple to implement, but many requests may return no new information. Increasing the polling interval reduces traffic but increases the delay before clients receive updates.

## 2. Long Polling

The client sends a request, but the server keeps the request open until an update is available or the request times out. The client then immediately sends another request.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Wait for updates
    Note over S: Hold request open
    S-->>C: New data
    C->>S: Wait for more updates
```

This avoids most empty polling responses, but clients still need to reconnect after each response or timeout.

## 3. Server-Sent Events (SSE)

The client opens a persistent HTTP connection. The server sends multiple events over that connection as updates become available.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET event stream
    S-->>C: Event 1
    S-->>C: Event 2
    S-->>C: Event 3
```

Communication on the stream is one-way (server to client). The client can continue using regular HTTP requests to perform other operations.

SSE works well for notifications, live feeds, and streaming text. Browsers can automatically reconnect, but the server needs to support replay or the client must refresh its state to recover missed updates.

## 4. WebSockets

WebSockets establish a persistent bidirectional connection. Both the client and server can send messages independently.

Useful when both sides frequently send updates, such as chat applications, multiplayer games, or collaborative editors.

## Comparison

| Approach | Direction | Connection |
| --- | --- | --- |
| Polling | Client-initiated | Repeated HTTP requests |
| Long polling | Client-initiated | Request held until update or timeout |
| SSE | Server to client | Persistent HTTP stream |
| WebSockets | Bidirectional | Persistent socket |

## Example

In the [Ticketmaster design](../designs/ticketmaster.md), I would use SSE to push seat availability changes and waiting room notifications. We only need the server to send updates, so WebSockets are unnecessary.

At scale, we can use a pub/sub system to distribute event updates to whichever servers maintain the client connections.
