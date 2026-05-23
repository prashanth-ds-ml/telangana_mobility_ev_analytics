# DAX Measures

Planned measures:

```DAX
Total Vehicles = COUNTROWS(vehicle_sales)

EV Vehicles =
CALCULATE(
    [Total Vehicles],
    vehicle_sales[fuel_type] = "Electric"
)

EV Share % = DIVIDE([EV Vehicles], [Total Vehicles])

Manufacturer Market Share % =
DIVIDE(
    [Total Vehicles],
    CALCULATE([Total Vehicles], ALL(vehicle_sales[manufacturer]))
)
```

