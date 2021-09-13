# API-Routes

## Users

* Sign Up

  * `POST /users/sign-up`  

* Log In

  * `POST /users/login`

## Products

  * `GET /products`               - Gets all products
  * `GET /products/:productId`    - Get a specific product based on product id

## Orders

  * `GET /orders/user/:userId`                    - Gets all orders by user id
  * `GET /orders/:ordersId`                       - Gets a specific order
  * `POST /orders/user/:userId                    - User can create a new order 
