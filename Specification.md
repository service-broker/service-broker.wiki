In this microservices architecture, independent service providers connect to a central service broker and advertise their services.  When a client needs some service, it sends a request to the service broker, who picks a qualified provider and forwards the request to it.  All communication between client and provider go through the broker.

### Messaging Protocol
We use WebSocket as the base protocol.  Each message is a WebSocket message and has two parts: a JSON-object header, followed _optionally_ by a newline (LF) character and an arbitrary payload.

### Service Providers
A service provider advertises its services by sending an empty-payload message to the broker with the following header fields:
```javascript
{
    type: "SbAdvertiseRequest",
    services: [
        {
            name: "service-1",
            capabilities: ["capability-1", "capability-2", ...]
            priority: 50
        },
        {
            name: "service-2",
            capabilities: [...],
            priority: 20
        }
    ]
}
```

> For a particular service, the broker MUST always pick the provider with the highest priority. If two or more providers specify the same priority, exactly one MUST be chosen in a fashion that evenly distributes the load.  The broker MAY pick providers randomly or in a round-robin fashion.

> A provider can indicate it supports ANY capabilities by omitting the `capabilities` field. 

When the broker forwards a client's request to the provider, it MUST add a `from` header containing the client's endpoint-id:
```javascript
{
    from: "endpoint-id"
}
```

To send a response to the client, the provider shall specify the client's endpoint-id in the `to` header.  The broker uses this header to route the response to the client:
```javascript
{
    to: "endpoint-id"
}
```

### Service Clients
To request service, a client sends a message to the broker.  The message itself is destined for a service provider.  But to allow the broker to pick a provider, the message's header must contain the following additional field:
```javascript
{
    service: {
        name: "service-name",
        capabilities: ["capability-1", "capability-2", ...]
    }
}
```

> The broker MUST pick a service provider who supports ALL of the listed capabilities.

When the broker forwards a provider's response to the client, it MUST add a `from` header containing the provider's endpoint-id:
```javascript
{
    from: "endpoint-id"
}
```

To send subsequent messages to the _same_ provider, the client shall specify the provider's endpoint-id in the `to` header:
```javascript
{
    to: "endpoint-id"
}
```

Clients can, of course, send messages to other clients by specifying their endpoint-id's in the `to` header.  How they discover each other's endpoint-id's is left to the service providers.

### Delivery Failure
When the broker fails to deliver a message for any reason, if the message contains an `id` header, the broker MUST send the following notification to the sender:
```javascript
{
    id: "the message's id",
    error: "reason for delivery failure"
}
```

### PUB/SUB
A subscriber indicates the set of topics it's interested in by sending the following message to the broker:
```javascript
{
    type: "SbSubscribeRequest",
    topics: [
        { name: "topic-1" },
        { name: "topic-2", capabilities: [...] }
    ]
}
```

A publisher publishes to a topic by sending the following message, including the content in the message payload:
```javascript
{
    type: "SbPublishRequest",
    topic: { name: "topic-2", capabilities: [...] }
}
```

Capabilities matching MAY be supported in the same manner as specified above for service provider selection.

### HTTP Adapter
The broker MAY accept service requests via HTTP, possibly on the same port it listens for WebSocket messages.  The HTTP request MUST have the following format:
```
POST /<SERVICE-NAME>?capabilities=<COMMA-SEP-LIST> HTTP/1.1
x-service-request-header: <OPTIONAL JSON-OBJECT>
Content-Type: <MIME-OF-PAYLOAD>

<PAYLOAD>
```

The broker MUST convert the HTTP request to WebSocket and deliver it to a qualified service provider, using the selection criteria described earlier in the specification.  Upon receiving a response from the provider, it MUST generate a corresponding HTTP response to the client in this format:
```
200 OK HTTP/1.1
x-service-response-header: <JSON-OBJECT>
Content-Type: <MIME-OF-PAYLOAD>

<PAYLOAD>
```