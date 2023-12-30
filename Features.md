# Glossary

| Concept  | Definition                                                                                                                                                                                                   |
|:--------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Customer | Any person that comes to the counter of Pumpkin Spice Latte™ ordering drinks.<br/>Every customer has a name, which should be misspelled in order for them to enjoy the full Pumpkin Spice Latte™ experience. |
| Invoice  | A little note that includes unit prices for all ordered items, and most of all the total price that is expected to be paid by the customer.                                                                  |
|   Menu   | Every item that can be sold to customers, along with prices.<br/>The menu only includes drinks.                                                                                                              |
|  Order   | An order received from a specific customer, which includes a list of requested drinks. It can either be accepted or denied. In the former, an invoice is expected in return.                                 |
|  Recipe  | List of ingredients, along with quantities, required to prepare a given drink.                                                                                                                               |
|  Staff   | People working for Pumpkin Spice Latte™.<br/>Their mandate includes taking orders, receiving payment, preparing drinks and serving drinks.                                                                   |
|  Stock   | All ingredients that are currently available to be sold to customers.                                                                                                                                        |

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