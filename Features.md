# When a customer places an order

```mermaid
sequenceDiagram
    participant Client
    participant Ordering
    participant Menu
    participant Stock
    participant Preparation as Drink<br/>Preparation

    Client ->> +Ordering : Order
    Ordering ->> +Menu : Get recipe
    Menu -->> -Ordering : Recipe
    loop for each ingredient in recipe
        Ordering ->> +Stock : Get available quantity
        Stock -->> -Ordering : Available quantity
    end
    alt required quantities are available
        Ordering -->> +Preparation: Queue order
        Ordering -->> -Client : Invoice
    end
```

# 🚧 Business rules

# 🚧 Roadmap