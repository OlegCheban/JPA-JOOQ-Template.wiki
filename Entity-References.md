# ⚡ Use getReferenceById() when you only need a reference

**Problem:** Fetching a full entity (findById) when you only need a reference (e.g., for setting relationships) leads to unnecessary database queries and increased memory usage.

## ❌ DON'T DO THIS

```java
public Order createOrderForCustomer(Long customerId, BigDecimal amount) {
    Customer customer = customerRepository.findById(customerId);
    Order newOrder = new Order();
    newOrder.setCustomer(customer);
    newOrder.setTotalAmount(amount);
    return orderRepository.save(newOrder);
}
```

**Issues:**
- Performs a database query to load the entire Customer entity
- Slower under high-load scenarios or with large associated entities

## ✅ INSTEAD, DO THIS

```java
public Order createOrderForCustomer(Long customerId, BigDecimal amount) {
    Customer customer = customerRepository.getReferenceById(customerId);
    Order newOrder = new Order();
    newOrder.setCustomer(customer);
    newOrder.setTotalAmount(amount);
    return orderRepository.save(newOrder);
}
```

## 🎯 Benefits

- No unnecessary SQL SELECT query is executed
- Better overall performance, especially in write-heavy or large-domain models
- Reduced memory usage
- Faster response times for relationship-setting operations

## 📋 Key Principle

Use `getReferenceById()` when you only need the entity reference, not its data. This method returns a proxy object that contains only the ID, avoiding the database query until you actually access the entity's properties.

## ⚠️ Important Notes

- `getReferenceById()` will throw `EntityNotFoundException` if the entity doesn't exist when you try to access its properties
- Use `findById()` when you need to validate existence or access entity data immediately
- Perfect for setting foreign key relationships without loading full entities

## 🔗 Related Patterns

- [Transaction Boundaries](Transaction-Boundaries) - Optimize transaction scope for better performance
- [Dynamic Projections](Dynamic-Projections) - Efficient data retrieval patterns

---

[← Back to Cookbook](Home)