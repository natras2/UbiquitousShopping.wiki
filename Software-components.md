This section is meant to depict the logical architecture of the solution, by listing and shortly describing the software components which constitute our software deployment.

## 1. Back-end microservices

We've identified six backend microservices, mapping the designed bounded context according to the [microservices board](Microservices-board).

In detail, the microservices are:
- ### Authentication service

  This microservice maps the Authentication context.

  It is the microservice in charge of execute the login procedure and validate the token for authorizing the operations with other microservices. 

  #### API
  - /auth/login [POST]
  - /auth/login/validate [GET]

 
- ### Shopping service

  This microservice maps the Shopping context.

  It is the microservice in charge of managing the procedures of shopping: from creating a new Cart, scanning Merch and visualizing the Digital label, adding a Product inside the Cart and visualize the offers available.

   #### API
   - /shopping/cart/:idcart [GET]
   - /shopping/cart/new [POST]
   - /shopping/cart/:idcart/add [POST]
   - /shopping/offers [GET]
   - /shopping/scan/:idmerch [GET]



- ### Checkout service

  This microservice maps the Checkout context.

  It is the microservice in charge of managing the Checkout procedures and apply the Offers to the Cart.

  #### API
  - /checkout/endshopping/:idcart [GET]
  - /checkout/endshopping/:idcart/validate [POST]
  - /checkout/offers/apply
  
  (re-think about them...)


- ### Account management service

  This microservice maps the Account management context.

  It is the microservice in charge of creating, validating and managing the Customer's account.

  #### API
  - /account/create [POST]
  - /account/edit [PUT]
  - /account/ID/validate [POST]

- ### Store management service

  This microservice maps the Store management context.

  It is the microservice in charge of managing the refill operations of Dispensers and supporting the Customers in their Shopping.

  #### API
  - /store/:idstore/refill-dispenser/:iddispenser [PUT]
  - /store/:idstore/carts [GET]
  - /store/:idstore/carts/pick/:idcart [GET]


- ### Cart History service

  This microservice maps the Cart History context.

  It is the microservice in charge of accessing to Past purchases and the Products inside them.

  #### API
  - /history [GET]
  - /history/:idcart [GET]
  - /history/:idcart/:idproduct [GET]

## 2. Front-end applications

- ### Customer application
- ### Sales assistant application

## 3. Embedded system components

- ### Dispenser's weight sensor agent