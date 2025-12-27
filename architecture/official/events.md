# Events System - Magento 2 Official Architecture

## 📋 Tổng Quan

Magento 2 sử dụng event-driven architecture để enable loose coupling giữa components. Events được dispatch khi certain actions occur, và observers react to these events.

**Nguồn chính thức**: 
- [Magento DevDocs - Events and Observers](https://devdocs.magento.com/guides/v2.4/extension-dev-guide/events-and-observers.html)

## 🎯 Event Types

### Synchronous Events

Synchronous events execute observers immediately:

- **Blocking**: Block execution until observers complete
- **Order Matters**: Observer execution order matters
- **Error Handling**: Errors trong observers affect main flow

### Asynchronous Events

Asynchronous events execute observers trong background:

- **Non-Blocking**: Don't block main execution
- **Queue-Based**: Processed via message queue
- **Error Isolation**: Errors không affect main flow

## 👁️ Observers

### Observer Configuration (events.xml)

```xml
<event name="catalog_product_save_after">
    <observer name="customObserver" instance="Vendor\Module\Observer\ProductSave"/>
</event>
```

### Observer Implementation

```php
class ProductSave implements \Magento\Framework\Event\ObserverInterface
{
    public function execute(\Magento\Framework\Event\Observer $observer)
    {
        $product = $observer->getEvent()->getProduct();
        // Process product
    }
}
```

## 📡 Event Dispatching

### Dispatch Event

```php
$this->eventManager->dispatch('custom_event', [
    'product' => $product,
    'data' => $data,
]);
```

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Events and Observers](https://devdocs.magento.com/guides/v2.4/extension-dev-guide/events-and-observers.html)

