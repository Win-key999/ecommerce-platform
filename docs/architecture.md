# Architecture

```mermaid
flowchart TB
  C[Client] --> GW[API Gateway]
  GW --> USR[User] & PRD[Product] & INV[Inventory] & CRT[Cart] & ORD[Order] & PAY[Payment]
  ORD -- Feign --> CRT
  ORD -- Feign --> PRD
  CRT -- Feign --> PRD
  ORD <-- Kafka --> INV
  ORD <-- Kafka --> PAY
  ORD -- order.events --> NTF[Notification]
  NTF -- AMQP --> RMQ[(RabbitMQ)]
```

## Kafka topics (key = orderId unless noted)
inventory.commands, inventory.events, payment.commands, payment.events, order.events,
product.events (key = productId), plus `.DLT` per consumed topic.

## RabbitMQ
Exchange `notification.exchange` (topic), queues `notification.email.queue` and
`notification.sms.queue`, each with retry queue (TTL 10s) and shared `notification.dlq`.

## Order states
PENDING -> STOCK_RESERVED -> CONFIRMED; terminal failures: REJECTED, CANCELLED.

## Saga compensation
- No stock: REJECTED.
- Payment failed: ReleaseStock, then CANCELLED.
- Timeout: compensate, and refund if a payment arrives late.
