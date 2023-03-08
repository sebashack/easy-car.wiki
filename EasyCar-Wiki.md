# Logo

# Project description

EasyCar is a Web dealership that focuses on selling a wide variety of cars either brand new or second-hand. Our application
has an administrator who is capable of updating our inventory by adding cars, modifying car attributes (price, model, color, etc),
removing cars, and so on. The Web app has a car gallery that allows users to view both new and second-hand cars as well as perform
different types of queries to filter cars by different keywords and attributes such as price, car type (suv, sedan, etc.),
mileage, etc.

Unregistered users will be able to navigate the site and view our car gallery, but in order for them to have access to our
app's functionality, they will have to create an account. Once registered, non-admin users will be able to select a number of
car items they want to purchase, create an order and pay. Once the payment is notified to the administrator, the vehicles
will be shipped to your preferred address by our delivery team.

One of our outstanding features is that regular users are capable of publishing their second-hand cars so that they can
sell them via our Web platform. More specifically, regular users are capable of creating a publication request that contains
their second-hand car's relevant information, that is, picture, model, car type, mileage, price, etc. This publication request
is then sent to the app's administrator who is in charge of approving or denying it. In case the request is accepted, the
car will immediately be available in the gallery and other users will be able to purchase it. However, if the request is
rejected, the car won't be available for selling. Users are able to check the state of their publication requests on their
requests page.

Finally, as we deeply care about people's experience with different car models, we allow our users to post reviews with
ratings about the car models they have purchased. These reviews are available for each car on the gallery.


# Class diagram

![class_diagram](class-diagram-v3.png)


# Style guide

The code style for this project is managed automatically by `php PINT`. Once you have cloned the repository and installed
all of the project's dependencies--check the [README](https://github.com/sebashack/easy-car/blob/main/README.md) for more
information--`PINT` will be available and you should be able to use the `style.sh` script at the root of the project. This
script has two usage modes:

- `./style check` checks if the project's code abides by PINT's coding conventions. If there are any issues, PINT
  will show a warning message without modifying any of the code.

- `./style fix` fixes the code style which means that all of the files that don't comply with with PINT's coding conventions
  will be edited.
