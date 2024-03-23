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

# Features

## Display menu

Display list of drinks, including name and unit price for each drink.

<img width="150" alt="Display menu" src="https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/5bf2e83b-27d6-4d66-8aca-e226af2753c9">

## Display invoices

Display list of invoices, including order and total price.

<img width="250" alt="Display invoices" src="https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/4c59ba21-2713-4c9d-83f7-5452cfb092fd">

## Display drinks in preparation

Display list of drinks pending preparation. The refresh rate is every 5 seconds.

<img width="250" alt="Display drinks in preparation" src="https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/2b49cbe3-1620-4c66-b3bf-4c548d1b671f">

## Place an order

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

* The order includes customer name, drink selected from menu (cf. [Display menu](#display-menu)) and quantity.
* Nominal case: 
  * The invoice is displayed (cf. [Display invoices](#display-invoices)).
  * All ordered drinks are displayed (cf. [Display drinks in preparation](#display-drinks-in-preparation)).
* Order is rejected if selected drink is not on the menu.
* Order is rejected if required quantity is not available in stock for at least one necessary ingredient.
* If stock is unknown, all ingredients are considered as unavailable.

<img width="280" alt="Step 1" src="https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/f0156956-5aa0-43b6-80cd-ae0ff2c53a3e"> <img width="280" alt="Step 2" src="https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/28adcb6a-24a3-4e5b-bf6f-dce65ef1ea93"> <img width="280" alt="Step 3" src="https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/5f43463c-86ca-4035-80ce-cf6688220419">

# 🚧 Roadmap
