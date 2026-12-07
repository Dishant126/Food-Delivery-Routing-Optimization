# Food Delivery Routing Optimization

An end-to-end Google OR-Tools routing solution for assigning 20 food delivery orders to delivery partners. The notebook models the problem as a capacity-constrained pickup and delivery vehicle routing problem, with each restaurant pickup and customer destination represented as a paired stop.

## Features

- Haversine-based distance calculation between latitude and longitude coordinates
- Capacity constraints for delivery partners
- Pickup-before-delivery ordering
- Same-vehicle assignment for paired pickup and delivery stops
- Maximum route-distance optimization
- Reproducible route and cost output

## Algorithm

The solution uses Google OR-Tools routing APIs to build a distance matrix and solve the pickup-and-delivery problem. It also applies:

- 20 delivery partner vehicles
- Vehicle capacity limits
- Pickup and delivery precedence constraints
- Global span and total-distance optimization

The Haversine formula converts geographic coordinates into distance values, and the routing solver searches for feasible routes that minimize travel distance.

## Project Structure

| File | Description |
| --- | --- |
| `Food-Delivery-Routing-Optimization.ipynb` | Main notebook containing the implementation and results |
| `data/sample_data_set_assignment_v6.xlsx` | Swiggy order assignment dataset |
| `LICENSE` | Apache License 2.0 |

## Getting Started

### Prerequisites

- Python 3.10 or later
- Jupyter Notebook or JupyterLab

### Installation

```bash
pip install jupyter notebook pandas openpyxl ortools
```

### Run the Notebook

```bash
jupyter notebook Food-Delivery-Routing-Optimization.ipynb
```

Run all notebook cells in order. The first code cell installs and imports the required libraries.

## Dataset

The workbook `data/sample_data_set_assignment_v6.xlsx` contains the restaurant and delivery locations used by the routing model. The notebook reads the coordinates and converts them into a 41-location routing matrix, including the depot and paired pickup-delivery points.

## Results

The optimized solution travels approximately **37.797 km** across all routes, with an estimated travel cost of **Rs. 113** when assuming a cost of Rs. 3 per kilometer.

## Optimal Routes

Route for vehicle 0:
 38 ->  25 ->  18 ->  5 -> Distance of the route: 3172m

Route for vehicle 1:
 35 ->  15 -> Distance of the route: 592m

Route for vehicle 2:
 33 ->  13 -> Distance of the route: 626m

Route for vehicle 3:
 26 ->  6 -> Distance of the route: 1035m

Route for vehicle 4:
 27 ->  37 ->  7 ->  17 -> Distance of the route: 3060m

Route for vehicle 5:
 30 ->  10 -> Distance of the route: 1229m

Route for vehicle 6:
 23 ->  3 -> Distance of the route: 1413m

Route for vehicle 7:
 39 ->  19 -> Distance of the route: 1597m

Route for vehicle 8:
 24 ->  4 -> Distance of the route: 1739m

Route for vehicle 9:
 29 ->  9 -> Distance of the route: 1951m

Route for vehicle 10:
 32 ->  12 -> Distance of the route: 2037m

Route for vehicle 11:
 40 ->  20 -> Distance of the route: 2147m

Route for vehicle 12:
 34 ->  14 -> Distance of the route: 2168m

Route for vehicle 13:
 21 ->  1 -> Distance of the route: 2181m

Route for vehicle 14:
 36 ->  16 -> Distance of the route: 2356m

Route for vehicle 15:
 31 ->  11 -> Distance of the route: 1958m

Route for vehicle 16:
 28 ->  8 -> Distance of the route: 4212m

Route for vehicle 17:
 22 ->  2 -> Distance of the route: 4324m

Route for vehicle 18:
Distance of the route: 0m

Route for vehicle 19:
Distance of the route: 0m

Total Distance of all routes: 37797m

## License

This project is licensed under the [Apache License 2.0](LICENSE).


