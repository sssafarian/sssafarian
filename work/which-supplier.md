# Which supplier gets the order?

Three suppliers quoted for the same brake pad set. We need 500 units in 14 days.

| Supplier | Unit price | Minimum order | Shipping | Lead time | Order total for 500 |
|---|---:|---:|---:|---:|---:|
| A | €8.40 | 800 | €180 | 10 days | €6,900, with 300 extra units |
| **B** | **€9.10** | **500** | **€150** | **12 days** | **€4,700** |
| C | €9.40 | 500 | €100 | 7 days | €4,800 |

I'd order from B. A has the lowest unit price, but you pay for 800 units to get 500.

## Try a different order

| If the order is | I'd choose | Because |
|---|---|---|
| 500 units in 8 days | C at €4,800 | A and B are too slow. €100 more than B buys five days |
| 800 units in 14 days | A at €6,900 | now the lowest unit price is also the lowest total |
| 741 units in 14 days | B | the last quantity where B is cheaper |
| 742 units in 14 days | A | the answer flips here |
| 500 units in 5 days | nobody yet | no supplier is on time, so I'd ask C whether 5 days is possible before anything else |

The interactive version lets you type any quantity and deadline. It is one HTML file in the `supplier-to-invoice` project, at `demo/index.html`, and opens with a double click.

## What I would negotiate first

A has the best unit price and loses only because of its minimum. So I would ask A for a trial batch of 500 units at the same price and shipping. If A agrees, the order costs €4,380, which is €320 less than B. Until A confirms in writing, the recommendation stays B.


## Then the invoice arrives

B bills 500 units. The warehouse has counted 480. The invoice is held until someone explains the other 20.


Code, tests and the one-page buyer's brief are in `supplier-to-invoice`.

[← Back to profile](../README.md)
