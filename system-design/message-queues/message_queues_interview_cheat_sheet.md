# Message Queues, Pub/Sub, and Streaming Interview Cheat Sheet

## First question to ask

Am I solving:
- a **work queue**
- a **fanout event**
- a **durable replayable event stream**

That question often decides the tool.

---

## Quick mental model

| Need | Best fit |
|---|---|
| One job, one worker | SQS or RabbitMQ |
| One event, many subscribers | SNS or RabbitMQ pub/sub |
| Durable event backbone with replay | Kafka or Kinesis |
| Java enterprise messaging API | JMS |
| Open messaging protocol | AMQP |

---

## System selection in one line

### Kafka
Use when you need retention, replay, partitions, consumer groups, CDC, analytics, or an event backbone.

### Kinesis
Use when you need similar streaming behavior but want a managed AWS-native service.

### SQS
Use for background jobs, worker pools, retries, DLQs, and load smoothing.

### SNS
Use for pub/sub fanout, notifications, and SNS to SQS fanout patterns.

### JMS
Use when Java applications need a standard messaging API across providers.

### AMQP
Use when you need an interoperable messaging protocol with broker routing semantics.

### RabbitMQ
Use for classic broker workloads, task queues, request/reply, routing keys, exchanges, TTL, and dead lettering.

---

## When to choose Kafka vs RabbitMQ

### Choose Kafka if you need
- replay
- long retention
- many consumer groups
- CDC
- stream processing
- analytics pipelines

### Choose RabbitMQ if you need
- task queues
- request/reply
- flexible routing
- TTL and DLQ
- broker-managed workflows
- simpler classic messaging patterns

---

## When to choose SQS vs SNS

### SQS
One consumer processes each job.

### SNS
One publish fans out to many subscribers.

### Common AWS pattern
Use **SNS -> multiple SQS queues**.

---

## When to choose Kafka vs Kinesis

### Kafka
- open ecosystem
- portable
- strong event-streaming ecosystem
- event backbone across many teams

### Kinesis
- AWS-native
- managed
- great for logs, clickstream, telemetry, Lambda and Firehose pipelines

---

## JMS vs AMQP vs RabbitMQ

- **JMS** = Java API
- **AMQP** = protocol
- **RabbitMQ** = broker

Say that clearly in interviews.

---

## Examples

### Background PDF generation
Use **SQS** or **RabbitMQ**

### OrderPlaced fanout
Use **SNS -> SQS** or **Kafka** if replay and long-term event backbone matter

### Fraud detection pipeline
Use **Kafka** or **Kinesis**

### Incident notifications
Use **SNS**

### Legacy Java enterprise integration
Use **JMS** with a provider like ActiveMQ Artemis or IBM MQ

### Multi-language routing with exchanges
Use **RabbitMQ** with **AMQP**

---

## Delivery semantics

### At most once
May lose messages, no duplicates

### At least once
No loss preferred, duplicates possible
Most common real-world model

### Exactly once
Usually narrower than people think
Still design consumers to be idempotent

---

## Ordering

Ordering is usually only guaranteed:
- per queue
- per partition
- per key
- per message group

Never assume global ordering by default.

---

## Retry / DLQ / idempotency

Always mention:
- retry policy
- idempotency key or dedupe strategy
- dead-letter queue

That makes your answer sound complete.

---

## Strong interview answer

> I separate messaging into work queues, pub/sub fanout, and durable event streams. For simple background jobs, I use SQS or RabbitMQ. For fanout, I use SNS, often SNS to SQS. For retained replayable event backbones with many independent consumers, I use Kafka, or Kinesis if I want a managed AWS-native stream. JMS is the Java API, AMQP is the protocol, and RabbitMQ is the broker.

---

## One-line memory trick

**Queue for work, topic for fanout, log for replay.**
