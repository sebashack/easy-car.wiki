## Car search with filters

At `/cars` the cars that are listed can be filtered by multiple query parameters such as "Condition", "Brand", "Transmission",
and `Price range`. For example, the search could be configured with the following parameters:

```
Condition = used
Brand = Mazda
Transmission = Automatic
Price range = Between 80M and 120M
```

The implementation has three components:

- Controller method: https://github.com/sebashack/easy-car/blob/main/src/app/Http/Controllers/CarController.php#L13
- CRUD method: https://github.com/sebashack/easy-car/blob/main/src/app/Models/Car.php#L178
- View: https://github.com/sebashack/easy-car/blob/main/src/resources/views/car/index.blade.php#L91


## Top 5 best rated car models

At `/community` the top 5 best rated car models are listed together with their average rating. This list gets updated
every time new reviews are submitted.

The implementation has three components:

- Controller method section: https://github.com/sebashack/easy-car/blob/main/src/app/Http/Controllers/CommunityController.php#L14
- Crud method: https://github.com/sebashack/easy-car/blob/main/src/app/Models/CarModel.php#L81
- View component: https://github.com/sebashack/easy-car/blob/main/src/resources/views/community/index.blade.php#L4


## Top 5 most sold car models

At `/community` the top 5 most sold car models are listed together with the number of sold units for each. This list gets
updated every time new orders are created.

The implementation has three components:

- Controller method section:  https://github.com/sebashack/easy-car/blob/main/src/app/Http/Controllers/CommunityController.php#L15
- Crud method: https://github.com/sebashack/easy-car/blob/main/src/app/Models/CarModel.php#L91
- View component: https://github.com/sebashack/easy-car/blob/main/src/resources/views/community/index.blade.php#L24


## PDF generation of orders

Users that have purchased a car, can download a PDF receipt of their orders.

The implementation has two components:

- Controller method: https://github.com/sebashack/easy-car/blob/main/src/app/Http/Controllers/OrderController.php#L121
- PDF view: https://github.com/sebashack/easy-car/blob/main/src/resources/views/layouts/pdf.blade.php


## PDF/CSV sales report
Admin can download a pdf/csv report of all car sales.

The implementation has three components:

- Interface: https://github.com/sebashack/easy-car/blob/main/src/app/Interfaces/SalesReportGenerator.php
- CSV class: https://github.com/sebashack/easy-car/blob/main/src/app/Util/SalesReportCsv.php
- PDF class: https://github.com/sebashack/easy-car/blob/main/src/app/Util/SalesReportPdf.php

## Car Repair

Users can search for garages to repair their cars.

The implementation has two components:

- Controller method: https://github.com/sebashack/easy-car/blob/main/src/app/Http/Controllers/CarRepairController.php
- View component: https://github.com/sebashack/easy-car/blob/main/src/resources/views/map/index.blade.php

## API Available Cars

External users can request our available cars.

The implementation has three components:
- Controller method section: https://github.com/sebashack/easy-car/blob/main/src/app/Http/Controllers/Api/CarApiController.php
- CRUD method: https://github.com/sebashack/easy-car/blob/main/src/app/Models/Car.php#L204
- Resource: https://github.com/sebashack/easy-car/blob/main/src/app/Http/Resources/CarResource.php

## External allied products

Users can visualize the products of one of our allies.

The implementation has two components:
- Controller method section: https://github.com/sebashack/easy-car/blob/main/src/app/Http/Controllers/AlliedProductController.php
- View component: https://github.com/sebashack/easy-car/blob/main/src/resources/views/shoes/index.blade.php

 


