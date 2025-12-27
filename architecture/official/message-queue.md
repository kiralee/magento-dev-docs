# Message Queue System - Magento 2 Official Architecture

## 📋 Tổng Quan

Message Queue là critical component của Magento 2 architecture, cung cấp asynchronous communication mechanism cho loosely coupled systems. Document này phân tích chi tiết về Queue Interface, Consumer Types, Consumers Runner Process, và các implementation patterns.

**Nguồn chính thức**: 
- [Magento DevDocs - Message Queue](https://devdocs.magento.com/guides/v2.4/config-guide/mq/rabbitmq-overview.html)
- [Magento DevDocs - Message Queue Consumers](https://devdocs.magento.com/guides/v2.4/config-guide/mq/rabbitmq-message-queues.html)

## 🎯 Tại Sao Cần Message Queue?

Message Queue provides:

- **Asynchronous Processing**: Process tasks trong background
- **Decoupling**: Loose coupling giữa components
- **Scalability**: Scale consumers independently
- **Reliability**: Message persistence và retry mechanisms
- **Performance**: Non-blocking operations

## 🏗️ Queue Interface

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

### Queue Implementations

#### MySQL Queue

**Purpose**: Out-of-the-box experience, không cần additional services

**Characteristics**:
- Based on MySQL database
- Không support Bulk APIs
- Không scale well cho large scale
- Designed cho development và small deployments

**Configuration**: Default, no additional setup

#### RabbitMQ Queue

**Purpose**: Production-ready, scalable message queue

**Characteristics**:
- Based on AMQP protocol
- Supports callback mechanism
- Polling-based approach
- High performance và scalability

**Configuration**: Requires RabbitMQ server

## 👥 Consumer Types

Có 3 different implementations của `ConsumerInterface`:

### 1. Consumer

**Purpose**: Cho both synchronous và asynchronous style message processing

**Characteristics**:
- Synchronous: Response được defined cùng với request
- Asynchronous: Fire-and-forget style
- Response queue name được made từ original topic name

**Usage**:
```php
// Synchronous communication
$requestTopic = 'async.products.import';
$responseTopic = 'async.products.import.response';
```

### 2. MassConsumer

**Purpose**: Mainly designed cho asynchronous style message processing

**Characteristics**:
- Primarily used cho Async APIs
- Async Bulk APIs
- Batch processing support

**Usage**:
```php
// Bulk operations
$messages = [
    ['sku' => 'product1', 'action' => 'update'],
    ['sku' => 'product2', 'action' => 'update'],
];
```

### 3. BatchConsumer

**Purpose**: Supports batch processing của messages

**Characteristics**:
- Picks và merges messages to specified batch size
- Processes them together
- Before querying another batch

**Usage**:
```php
// Batch processing
$batchSize = 100;
$messages = $this->queue->dequeueBatch($batchSize);
$this->processBatch($messages);
```

## 🔄 Consumers Runner Process

`ConsumersRunner` là main class, facilitates processing của Queued Messages.

### Flow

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

### Configuration (queue_consumer.xml)

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework-message-queue:etc/consumer.xsd">
    <consumer name="productImportConsumer" 
              queue="async.products.import" 
              connection="db" 
              maxMessages="1000"
              consumers="5"/>
</config>
```

## 📡 Queue Interface Methods

### dequeue()

Get a single message từ queue:

```php
/**
 * Get a single message from the queue
 *
 * @return \Magento\Framework\MessageQueue\EnvelopeInterface|null
 */
public function dequeue();
```

**Usage**: Polling-based approach

### acknowledge()

Acknowledge message delivery:

```php
/**
 * Acknowledge message delivery
 *
 * @param \Magento\Framework\MessageQueue\EnvelopeInterface $envelope
 * @return void
 */
public function acknowledge(\Magento\Framework\MessageQueue\EnvelopeInterface $envelope);
```

**Usage**: Confirm message processed successfully

### subscribe()

Wait for messages và dispatch them:

```php
/**
 * Subscribe to queue
 *
 * @param callable $callback
 * @param int $maxMessages
 * @return void
 */
public function subscribe(callable $callback, int $maxMessages = 0);
```

**Usage**: Event-driven message consumption

### reject()

Reject message, messages gets returned to queue:

```php
/**
 * Reject message
 *
 * @param \Magento\Framework\MessageQueue\EnvelopeInterface $envelope
 * @param bool $requeue
 * @return void
 */
public function reject(\Magento\Framework\MessageQueue\EnvelopeInterface $envelope, bool $requeue = true);
```

**Usage**: Handle failed messages

### push()

Push message to queue:

```php
/**
 * Push message to queue
 *
 * @param string $topicName
 * @param string $message
 * @return void
 */
public function push(string $topicName, string $message);
```

**Usage**: Publish messages to queue

## 🚀 Running Consumers

### Start Consumer

```bash
# Start specific consumer
bin/magento queue:consumers:start productImportConsumer

# Start với max messages
bin/magento queue:consumers:start productImportConsumer --max-messages=1000

# Start multiple consumers
bin/magento queue:consumers:start productImportConsumer --multi-process=5
```

### Stop Consumer

```bash
# Stop consumer (Ctrl+C)
# Or kill process
kill <PID>
```

### List Consumers

```bash
# List all consumers
bin/magento queue:consumers:list
```

## 🔧 Configuration

### RabbitMQ Configuration (env.php)

```php
'queue' => [
    'amqp' => [
        'host' => 'localhost',
        'port' => 5672,
        'user' => 'guest',
        'password' => 'guest',
        'virtualhost' => '/',
        'ssl' => false,
    ],
    'consumers_wait_for_messages' => 1,
],
```

### MySQL Queue Configuration

MySQL queue sử dụng default database connection, no additional configuration needed.

## 📊 Message Flow

```mermaid
sequenceDiagram
    participant Publisher
    participant Queue
    participant Consumer
    participant Processor
    
    Publisher->>Queue: push(topic, message)
    Queue->>Queue: Store Message
    Consumer->>Queue: subscribe(callback)
    Queue->>Consumer: Dispatch Message
    Consumer->>Processor: process(message)
    Processor-->>Consumer: Success/Failure
    Consumer->>Queue: acknowledge() / reject()
```

## 🎯 Best Practices

### 1. Use RabbitMQ cho Production
RabbitMQ provides best performance và scalability:

```php
'queue' => [
    'amqp' => [
        'host' => 'rabbitmq.example.com',
        // ...
    ],
]
```

### 2. Configure Max Messages
Limit số messages processed per consumer:

```xml
<consumer name="productImportConsumer" maxMessages="1000"/>
```

### 3. Handle Errors Properly
Always handle errors trong consumer:

```php
public function process(\Magento\Framework\MessageQueue\EnvelopeInterface $envelope)
{
    try {
        // Process message
    } catch (\Exception $e) {
        // Log error
        $this->logger->error($e->getMessage());
        // Reject message
        throw $e;
    }
}
```

### 4. Use Supervisord cho Production
Manage consumers với Supervisord:

```ini
[program:magento_queue_consumer]
command=/path/to/magento/bin/magento queue:consumers:start productImportConsumer
autostart=true
autorestart=true
user=www-data
numprocs=5
```

## 📚 Tóm Tắt

| Component | Mô Tả | Key Features |
|-----------|-------|--------------|
| **Queue Interface** | Abstract interface cho queue operations | dequeue, acknowledge, subscribe, reject, push |
| **MySQL Queue** | Database-based queue | Simple, out-of-the-box |
| **RabbitMQ Queue** | AMQP-based queue | Production-ready, scalable |
| **Consumers** | Message processors | Consumer, MassConsumer, BatchConsumer |

---

## 🔗 Tài Liệu Liên Quan

- [Architecture Layers](./architecture-layers.md)
- [Asynchronous Operations](./../proposals/async-operations.md)
- [Message Queue Detailed](./../message-queue-detailed.md)

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Message Queue](https://devdocs.magento.com/guides/v2.4/config-guide/mq/rabbitmq-overview.html)
- [Magento DevDocs - Message Queue Consumers](https://devdocs.magento.com/guides/v2.4/config-guide/mq/rabbitmq-message-queues.html)
- [Magento DevDocs - Configure Message Queues](https://devdocs.magento.com/guides/v2.4/config-guide/mq/config-mq.html)

