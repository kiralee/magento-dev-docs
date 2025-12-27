# Message Queue Detailed Architecture

## 📋 Tổng Quan

Message Queue là critical component của Magento 2 architecture, cung cấp asynchronous communication mechanism cho loosely coupled systems. Document này phân tích chi tiết về Queue Interface, Consumer Types, Consumers Runner Process, và các implementation patterns.

## 🎯 Message Queue Processing Design

### Current Implementations

Hiện tại có 2 types của implementations của `QueueInterface`:

| Implementation | Description |
|----------------|-------------|
| **MySQL** | Based on MySQL database, currently không support Bulk APIs; không scale well và designed cho out of the box experience; cho practical purposes RabbitMQ should be utilized để handle large scale requirements |
| **RabbitMQ** | RabbitMQ implementation based on AMQP protocol, supports callback mechanism và polling based approach như supported bởi underlying channel implementation & specification |

### Queue Interface UML

```mermaid
classDiagram
    class QueueInterface {
        <<interface>>
        +dequeue() EnvelopeInterface
        +acknowledge(EnvelopeInterface) void
        +subscribe(callable, int) void
        +reject(EnvelopeInterface, bool) void
        +push(string, string) void
    }
    
    class MysqlQueue {
        +dequeue() EnvelopeInterface
        +acknowledge(EnvelopeInterface) void
        +subscribe(callable, int) void
        +reject(EnvelopeInterface, bool) void
        +push(string, string) void
    }
    
    class RabbitMQQueue {
        +dequeue() EnvelopeInterface
        +acknowledge(EnvelopeInterface) void
        +subscribe(callable, int) void
        +reject(EnvelopeInterface, bool) void
        +push(string, string) void
    }
    
    QueueInterface <|.. MysqlQueue
    QueueInterface <|.. RabbitMQQueue
```

## 🔄 Consumers Runner Process

`ConsumersRunner` là main class, facilitates processing của Queued Messages, và based on configuration trong **queue_consumer.xml**, nó calls appropriate `ConsumerInterface` implementation.

### Consumers Runner UML

```mermaid
sequenceDiagram
    participant CR as ConsumersRunner
    participant Config as queue_consumer.xml
    participant Queue as QueueInterface
    participant Consumer as ConsumerInterface
    
    CR->>Config: Read Configuration
    Config-->>CR: Consumer Definitions
    CR->>Queue: Subscribe to Topics
    Queue->>Consumer: Dispatch Message
    Consumer->>Consumer: Process Message
    Consumer->>Queue: Acknowledge/Reject
```

## 👥 Different Types of Consumers

Có 3 different implementations của `ConsumerInterface`:

| # | Class Name | Purpose / Description |
|---|------------|----------------------|
| 1 | **Consumer** | Cho both synchronous và asynchronous style message processing; trong synchronous style topics, **response** được defined cùng với **request** trong communication.xml; response queue name được made từ original topic name bằng cách append prefix |
| 2 | **MassConsumer** | Mainly designed cho asynchronous style message processing; primarily used cho Async APIs và Async Bulk APIs |
| 3 | **BatchConsumer** | Supports batch processing của messages, helps trong picking & merging messages to specified batch size, và then process them together, before querying another batch |

### Consumer Interface UML

```mermaid
classDiagram
    class ConsumerInterface {
        <<interface>>
        +process(EnvelopeInterface) void
    }
    
    class Consumer {
        +process(EnvelopeInterface) void
        -processSynchronous() void
        -processAsynchronous() void
    }
    
    class MassConsumer {
        +process(EnvelopeInterface) void
        -processBulk() void
    }
    
    class BatchConsumer {
        +process(EnvelopeInterface) void
        -processBatch() void
        -mergeMessages() array
    }
    
    ConsumerInterface <|.. Consumer
    ConsumerInterface <|.. MassConsumer
    ConsumerInterface <|.. BatchConsumer
```

## 📡 Queue Interface Methods

Table below describes tất cả methods expected to be implemented bởi specific Queue provider:

| # | Method | Purpose / Description | Related RabbitMQ Method |
|---|--------|----------------------|------------------------|
| 1 | `dequeue()` | Get a single message từ queue | `basic_get()` |
| 2 | `acknowledge()` | Acknowledge message delivery | `basic_ack()` |
| 3 | `subscribe()` | Wait for messages và dispatch them, based on pub/sub mechanism, consumes messages through callbacks, until connection is closed | `basic_consume()` |
| 4 | `reject()` | Reject message, messages gets returned to queue | `basic_reject()` |
| 5 | `push()` | Push message to queue directly without using exchange; uses publish behind the scenes | `basic_publish()` |

### Method Details

#### dequeue()

```php
/**
 * Get a single message from the queue
 *
 * @return \Magento\Framework\MessageQueue\EnvelopeInterface|null
 */
public function dequeue();
```

**Usage**: Polling-based approach để get messages từ queue.

#### acknowledge()

```php
/**
 * Acknowledge message delivery
 *
 * @param \Magento\Framework\MessageQueue\EnvelopeInterface $envelope
 * @return void
 */
public function acknowledge(\Magento\Framework\MessageQueue\EnvelopeInterface $envelope);
```

**Usage**: Confirm message đã được processed successfully.

#### subscribe()

```php
/**
 * Wait for messages and dispatch them
 *
 * @param callable $callback
 * @param int $maxMessages
 * @return void
 */
public function subscribe(callable $callback, int $maxMessages = 0);
```

**Usage**: Callback-based approach để consume messages.

#### reject()

```php
/**
 * Reject message, messages gets returned to the queue
 *
 * @param \Magento\Framework\MessageQueue\EnvelopeInterface $envelope
 * @param bool $requeue
 * @return void
 */
public function reject(
    \Magento\Framework\MessageQueue\EnvelopeInterface $envelope,
    bool $requeue = true
);
```

**Usage**: Reject message và optionally requeue it.

#### push()

```php
/**
 * Push message to queue directly
 *
 * @param string $topicName
 * @param string $message
 * @return void
 */
public function push(string $topicName, string $message);
```

**Usage**: Directly push message to queue without using exchange.

## 🏗️ Architecture Patterns

### Synchronous Communication

Trong synchronous style, response được defined cùng với request:

```xml
<!-- communication.xml -->
<config>
    <topic name="catalog.product.get" request="Magento\Catalog\Api\Data\ProductInterface">
        <handler name="catalogProductGet" type="Magento\Catalog\Model\ProductRepository" method="get"/>
        <response name="catalog.product.get.response"/>
    </topic>
</config>
```

**Flow**:
1. Producer sends message to `catalog.product.get` topic
2. Consumer processes message
3. Consumer sends response to `catalog.product.get.response` topic
4. Producer receives response

### Asynchronous Communication

Trong asynchronous style, chỉ có request, không có response:

```xml
<!-- communication.xml -->
<config>
    <topic name="catalog.product.save" request="Magento\Catalog\Api\Data\ProductInterface">
        <handler name="catalogProductSave" type="Magento\Catalog\Model\ProductRepository" method="save"/>
    </topic>
</config>
```

**Flow**:
1. Producer sends message to `catalog.product.save` topic
2. Consumer processes message asynchronously
3. No response expected

### Batch Processing

BatchConsumer processes multiple messages together:

```php
class BatchConsumer implements ConsumerInterface
{
    private $batchSize = 100;
    
    public function process(EnvelopeInterface $envelope)
    {
        $batch = $this->collectBatch($envelope);
        
        if (count($batch) >= $this->batchSize) {
            $this->processBatch($batch);
        }
    }
    
    private function processBatch(array $batch)
    {
        // Process all messages in batch
        foreach ($batch as $message) {
            $this->handler->process($message);
        }
    }
}
```

## 🔧 Configuration

### queue_consumer.xml

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:MessageQueue/etc/queue_consumer.xsd">
    <consumer name="catalog.product.save"
              queue="catalog.product.save"
              connection="db"
              maxMessages="1000"
              consumersNumber="5"
              handler="Magento\Catalog\Model\ProductRepository::save"/>
    
    <consumer name="sales.order.place"
              queue="sales.order.place"
              connection="amqp"
              maxMessages="500"
              consumersNumber="3"
              handler="Magento\Sales\Model\OrderRepository::place"/>
</config>
```

### Configuration Parameters

- **name**: Consumer name
- **queue**: Queue name
- **connection**: Connection type (db, amqp)
- **maxMessages**: Maximum messages to process before restart
- **consumersNumber**: Number of consumer processes
- **handler**: Handler class and method

## 🚀 Running Consumers

### CLI Command

```bash
# Run specific consumer
bin/magento queue:consumers:start catalog.product.save

# Run with options
bin/magento queue:consumers:start catalog.product.save --max-messages=1000

# Run multiple consumers
bin/magento queue:consumers:start catalog.product.save sales.order.place
```

### Supervisor Configuration

```ini
[program:magento_queue_consumer]
command=/path/to/php bin/magento queue:consumers:start catalog.product.save --max-messages=1000
autostart=true
autorestart=true
user=www-data
numprocs=5
redirect_stderr=true
stdout_logfile=/var/log/magento/queue_consumer.log
```

## 📊 Supported Technologies

Magento supports multiple message queue technologies:

1. **AWS EventBridge**
2. **AWS MQ**
3. **AWS SQS**
4. **AWS Kinesis**
5. **Apache Kafka**
6. **Azure Service Bus**
7. **PHP Enqueue Library**
8. **Adobe I/O**

## 🔗 References

- [Magento Message Queue Design](https://github.com/magento/architecture/blob/main/design-documents/message-queue/MagentoMessageQueueDesign.md)
- [Message Queue Architecture](./async-operations.md)
- [Asynchronous Operations](./async-operations.md)

---

**Next**: [Encryption/Decryption Flow](./encrypt-decrypt-flow.md)

