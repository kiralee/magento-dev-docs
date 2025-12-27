# Asynchronous Operations

## 📋 Tổng Quan

Asynchronous Operations là critical component của Magento 2 architecture, cho phép offload resource-intensive tasks từ user requests sang backend và schedule long-running processes. Document này phân tích Message Queue Architecture, Consumer Processes, Background Processes, và Asynchronous Import Service.

## 🎯 Tại Sao Cần Asynchronous Operations?

### Business Critical Component

Cron và Message Queue là một trong những components quan trọng nhất của Magento:
- **Offload tasks**: Resource-intensive tasks được move từ user request sang backend
- **Schedule processes**: Allow scheduling long-running processes
- **Scalability**: Enable horizontal scaling
- **Reliability**: Ensure critical operations được complete even khi system under load

### Current Challenges

Current implementation không provide business critical foundation hoặc visibility required cho fully functioning e-commerce system:
- Limited visibility vào running processes
- No clear separation giữa business critical và non-critical processes
- Difficult to manage và monitor
- No proper error handling và retry mechanisms

## 📨 Message Queue Architecture

### Overview

Magento uses message queue architecture cho all asynchronous communication, nơi message sender và receiver loosely coupled và không talk directly với nhau.

```mermaid
graph TB
    subgraph "Message Queue Architecture"
        Producer[Message Producer]
        Queue[Message Queue]
        Consumer[Message Consumer]
    end
    
    Producer -->|Publish| Queue
    Queue -->|Consume| Consumer
    Consumer -->|Process| BusinessLogic[Business Logic]
```

### Architecture Components

1. **Message Producer**: Publishes messages to queue
2. **Message Queue**: Stores messages temporarily
3. **Message Consumer**: Consumes và processes messages

### Supported Technologies

Magento supports multiple message queue technologies:

1. **AWS EventBridge**
2. **AWS MQ**
3. **AWS SQS**
4. **AWS Kinesis**
5. **Apache Kafka**
6. **Azure Service Bus**
7. **PHP Enqueue Library**
8. **Adobe I/O**

### Queue Interface

```php
interface QueueInterface
{
    /**
     * Publish message to queue
     *
     * @param string $topicName
     * @param mixed $message
     * @return void
     */
    public function publish($topicName, $message);
}
```

### Consumer Interface

```php
interface ConsumerInterface
{
    /**
     * Process message from queue
     *
     * @param \Magento\Framework\MessageQueue\EnvelopeInterface $envelope
     * @return void
     */
    public function process(\Magento\Framework\MessageQueue\EnvelopeInterface $envelope);
}
```

## 🔄 Consumer Processes Improvements

### Current State

Consumer processes hiện tại có limitations:
- No proper error handling
- No retry mechanisms
- No visibility vào running processes
- Difficult to manage multiple consumers

### Improvements

#### 1. Poison Pill Pattern

**Problem**: Messages có thể cause consumer to hang hoặc fail repeatedly.

**Solution**: Implement poison pill pattern:
- Track số lần message được retried
- After threshold, move message to dead letter queue
- Alert administrators

```php
class PoisonPillHandler
{
    const MAX_RETRIES = 3;
    
    public function handle($message, $retryCount)
    {
        if ($retryCount >= self::MAX_RETRIES) {
            // Move to dead letter queue
            $this->deadLetterQueue->publish($message);
            // Alert administrators
            $this->alertService->sendAlert($message);
            return;
        }
        
        // Retry message
        $this->queue->publish($message);
    }
}
```

#### 2. Consumer Process Management

**Improvements**:
- Process timeouts (default X minutes, configurable per job)
- Retry limits
- Exponential backoff
- Multi-threaded core processes out of the box

## ⚙️ Background Processes Proposal

### Overview

Cron là one of the most business critical components của Magento, offloading resource-intensive tasks từ user request vào backend và allowing scheduling long-running processes.

### Problem

Cron implementation trong current existence không provide business critical foundation hoặc visibility required cho fully functioning e-commerce system.

### Solution - Business Critical Foundation

Overall approach của how Magento handles backend/scheduled tasks needs to be reviewed với **business critical** foundation in mind. This involves re-architecture của cron itself và move toward service-based AMQP.

#### 1. Separation

Separation của business critical và non-business critical backend processes như part của core architecture của Magento. This should be multi-threaded "out the box" running business critical processes trong their own threads (Emails, Indexes).

**Architectural goal**: Service isolation sử dụng Cron để schedule và message queues cho all processes với scalable workers cho execution.

**Key Features**:
- Multi-thread core processes out the box (e.g., workers)
- Process timeouts (Default X minutes và configurable by job)
- Retry limits
- Exponential back off

#### 2. Visibility

On Magento 1, có AOE Scheduler cung cấp considerably enhanced user experience. Module này không available cho Magento 2.

**Features**:
- Admin visible timeline của scheduled tasks (Scheduled, in progress, complete, errored)
- Ability to schedule, delete, remove, pause specific tasks
- Cleanup của redundant processes để reduce noise
- Logging và Alerting

#### 3. Education

- Technical documentation cho effectively implementing schedules vào Magento modules
- Technical documentation cho when to use cron vs AMQP
- Setup documentation cho multi-threaded implementation

### Current Cron Jobs

Current cronjobs chạy trong core của Magento:

**Sales**:
- `sales_send_order_emails`
- `sales_send_order_invoice_emails`
- `sales_send_order_shipment_emails`
- `sales_send_order_creditmemo_emails`
- `sales_clean_quotes`
- `sales_clean_orders`
- `aggregate_sales_report_order_data`
- `aggregate_sales_report_invoiced_data`
- ...

**Catalog**:
- `catalog_index_refresh_price`
- `catalog_product_flat_indexer_store_cleanup`
- `catalog_product_outdated_price_values_cleanup`
- `catalog_product_frontend_actions_flush`
- `catalog_product_attribute_value_synchronize`
- ...

**Indexers**:
- `indexer_reindex_all_invalid`
- `indexer_update_all_views`
- `indexer_clean_all_changelogs`
- ...

**And many more...**

### Staged Approach

#### Stage 1 - Framework

Create/expand framework cho AMQP và Worker management:

1. Review queue interfaces
2. Standardise data structure
3. Error handling, logging và alerting
4. Review worker interfaces
5. Review worker management

**Problems to solve**:
- Worker management: How to manage workers từ simple to expert levels của complexity
- Multi-node infrastructure support
- Highly scalable implementation từ highly scaled environment to single server infrastructure

**Potential use**: [Kubernetes Cron Jobs](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/)

#### Stage 1 - Dashboard

1. Visibility của each queue và number of items trong each queue
2. Visibility của any errors

#### Stage 2 - Transactional Emails

Migrate following cron tasks vào new queue-based implementation:
- `sales_send_order_emails`
- `sales_send_order_invoice_emails`
- `sales_send_order_shipment_emails`
- `sales_send_order_creditmemo_emails`

#### Stage 3 - Indexers

- `sales_grid_order_async_insert`
- `sales_grid_order_invoice_async_insert`
- `sales_grid_order_shipment_async_insert`
- `sales_grid_order_creditmemo_async_insert`
- `catalog_index_refresh_price`
- `catalog_product_flat_indexer_store_cleanup`
- ...

## 📥 Asynchronous Import Service

### Context

Main idea của extension là replace current Import module với new implementation cho phép users import objects trong Magento bằng cách sử dụng Asynchronous approach.

### Basic Idea

```mermaid
sequenceDiagram
    participant User
    participant Import UI
    participant Import Service
    participant Message Queue
    participant Consumer
    
    User->>Import UI: Upload CSV file
    Import UI->>Import Service: Validate file
    Import Service-->>Import UI: File UUID
    Import UI-->>User: File UUID
    
    User->>Import Service: Start import (UUID)
    Import Service->>Import Service: Parse file
    Import Service->>Import Service: Split into messages
    Import Service->>Message Queue: Send messages
    Message Queue->>Consumer: Process messages
    Consumer->>Consumer: Import objects
    
    User->>Import Service: Check status (UUID)
    Import Service-->>User: Status + Failed items
    User->>Import Service: Resubmit failed items
```

### Flow

1. **User uploads file**: User uploads `*.csv` (hoặc any other) file format
2. **Extension receives file**: Extension receive file, validate it và return to user **File UUID**
3. **User starts import**: By using File UUID, user can start import với customer parameters (if applicable)
4. **Module processes file**: Module sẽ parse file, split it on single messages và sends to Asynchronous API
5. **User checks status**: Later on user can request back status của import và resubmit objects which were failed during the import

### Proposed Phases

- [Phase 1](base-extension.md): Base extension
- [Phase 2](import-ui.md): Import UI

## 🔧 Best Practices

### 1. Message Design

- **Idempotent operations**: All operations should be idempotent
- **Message size**: Keep messages small
- **Message format**: Use consistent message format

### 2. Error Handling

- **Retry logic**: Implement proper retry logic
- **Dead letter queue**: Use dead letter queue cho failed messages
- **Logging**: Log all errors và retries

### 3. Performance

- **Batch processing**: Process messages in batches khi possible
- **Parallel processing**: Use parallel consumers cho independent operations
- **Monitoring**: Monitor queue depth và processing time

### 4. Security

- **Message validation**: Validate all messages
- **Authentication**: Ensure proper authentication
- **Authorization**: Check permissions before processing

## 📊 Monitoring và Observability

### Key Metrics

1. **Queue depth**: Number of messages trong queue
2. **Processing time**: Time to process messages
3. **Error rate**: Percentage của failed messages
4. **Throughput**: Messages processed per second

### Tools

- **Admin dashboard**: Visual timeline của scheduled tasks
- **Logging**: Comprehensive logging của all operations
- **Alerting**: Alerts cho critical failures
- **Metrics**: Real-time metrics về queue và consumer health

## 🔗 References

- [Message Queue Architecture](https://github.com/magento/architecture/blob/main/design-documents/message-queue/message-queue-architecture.md)
- [Background Processes Proposal](https://github.com/magento/architecture/blob/main/design-documents/background-processes/background-processes-proposal.md)
- [Asynchronous Import Service](https://github.com/magento/architecture/blob/main/design-documents/asynchronous-import/asycnhronous-import-service.md)
- [Service Isolation Architecture](./service-isolation.md)

---

**Next**: [Testing Strategy](./testing-strategy.md)

