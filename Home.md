# 📚 JPA-JOOQ-Template Cookbook

Welcome to the JPA-JOOQ-Template Cookbook! This comprehensive guide contains practical examples and best practices for optimizing database operations in Spring Boot applications using JPA and JOOQ.

## 🎯 Use Cases

| # | Use Case | Description | Performance Impact | Wiki Page |
|---|----------|-------------|-------------------|-----------|
| 1 | [**Transaction Boundaries**](Transaction-Boundaries) | Avoid long-running transactions that hold database connections | 🚀 **High** - Prevents connection pool exhaustion | [View Details](Transaction-Boundaries) |
| 2 | **Entity References** | Use `getReferenceById()` instead of `findById()` for relationships | ⚡ **Medium** - Eliminates unnecessary SELECT queries | [View Details](Entity-References) |
| 3 | **Dynamic Projections** | Single generic method for all projection types | 🛠️ **Low** - Improves maintainability and code organization | [View Details](Dynamic-Projections) |

---

## 🔄 Contributing

Have a performance optimization pattern or best practice to share? Feel free to contribute to this cookbook by:

1. Opening an issue with your proposed pattern
2. Following the established format (Problem → Don't Do This → Instead Do This → Benefits → Key Principle)
3. Including performance impact assessment
4. Providing working code examples

## 📖 Additional Resources

- [JPA-JOOQ-Template Repository](https://github.com/OlegCheban/JPA-JOOQ-Template)
- [Spring Data JPA Documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [JOOQ Documentation](https://www.jooq.org/doc/latest/manual/)

---

> 💡 **Tip**: This cookbook focuses on real-world performance optimization scenarios. Each pattern has been tested and validated in production environments.