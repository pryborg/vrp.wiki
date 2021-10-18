## Max stops per asset
Assets can be configured with a maximum stop count.

  - Asset: A
  - Max Stops: 1


## Rate module
Set unique rating for per-lane distance or capacity/product-driven costs.

**Weight-breaks: step function for weight-break cost calculations**

Product-capacity example:
  - Lane: A
  - Product Class: 1
  - Capacities: [0, 250, 500, 1000, 2000, 5000, 10000]
  - Per LB: [$0.1, $0.2, $0.3, $0.4, $0.5, $0.6, $0.7]

## DoT module
Penalization for DoT failure.

  - Asset: A
  - Drive Time: 10hr
  - Break Time Ratio: 1/10hr
  - Break Count: 1
  - Rest Time: 12hr

