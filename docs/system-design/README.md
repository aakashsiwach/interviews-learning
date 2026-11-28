# Microservices & System Design Interview Questions

## 1. What is the difference between Microservices and RESTful APIs?

Microservices is an architectural style in which an application is divided into independently deployable services around business capabilities. REST is an API architectural style for communication over HTTP.

They are not alternatives: microservices often expose REST APIs, but can also communicate through messaging or other protocols.

## 2. How do microservices communicate?

Two common approaches:

- **Synchronous:** REST/HTTP or gRPC, where the caller waits for a response.
- **Asynchronous:** message brokers such as RabbitMQ or Kafka, where services communicate through messages/events.

Choose based on latency, coupling, reliability, and whether the caller needs an immediate answer.

## 3. Synchronous vs asynchronous communication

| Synchronous | Asynchronous |
|---|---|
| Caller waits for response | Caller can continue after publishing |
| Direct request/response | Often event/message based |
| Simpler for immediate reads/validation | Useful for background and decoupled workflows |
| Runtime dependency on receiver | Broker can buffer messages, depending on configuration |

Example: an API can synchronously validate a payment request, then publish an event for notifications or downstream processing.

## 4. What is a Load Balancer?

A load balancer distributes incoming requests across multiple healthy application instances. It improves availability and capacity and can perform health checks and routing.

## 5. What is a Message Queue?

A message queue stores messages until consumers process them. It decouples producers from consumers and can smooth traffic spikes, support retries, and enable asynchronous workflows.

With RabbitMQ, publisher confirms indicate the broker accepted responsibility for a published message. Consumer acknowledgements indicate successful processing from the consumer's perspective. Failed messages can be retried or dead-lettered according to configuration. Consumers should be idempotent because redelivery can happen.

## 6. Give a real-world example of load balancing

Suppose an invoice application runs on three API instances behind a load balancer. Requests are distributed across healthy instances. If one instance fails its health check, traffic is routed to the remaining healthy instances.

## 7. How do Redis and message queues improve backend performance?

Redis can reduce repeated database reads by serving frequently requested data from memory. A message queue moves non-critical or long-running work out of the synchronous request path, so the API can respond sooner and workers process tasks independently.

Redis caching and durable message queues solve different problems; neither replaces the transactional database.
