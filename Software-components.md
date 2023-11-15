This section is meant to depict the logical architecture of the solution, by listing and shortly describing the software components which constitute our software deployment.

## 1. Back-end microservices

We've identified six backend microservices, mapping the designed bounded context according to the [microservices board](Microservices-board).

In detail, the microservices are:
- ### Authentication service

  This microservice maps the Authentication context.

  It is the microservice in charge of execute the login procedure and validate the token for authorizing the operations with other microservices. 

  #### API
  - [POST] **/auth/login**
  - [POST] **/auth/signup** 

 
- ### Shopping service

  This microservice maps the Shopping context.

  It is the microservice in charge of managing the procedures of shopping: from creating a new Cart, scanning Merch and visualizing the Digital label, adding a Product inside the Cart and visualize the offers available.

   #### API
   - [GET]  **/shopping/dispenser/:iddispenser/scan**
   - [PUT]  **/shopping/dispenser/:iddispenser/lock**
   - [POST] **/shopping/cart/create**
   - [GET]  **/shopping/cart/:idcart**
   - [PUT]  **/shopping/cart/:idcart/add**
   - [GET]  /shopping/offers



- ### Checkout service

  This microservice maps the Checkout context.

  It is the microservice in charge of managing the Checkout procedures and apply the Offers to the Cart.

  #### API
  - [PUT] **/checkout/close/:idcart**
  - [GET] /checkout/close/:idcart/review
  - [PUT] /checkout/close/:idcart/validate
  - [PUT] /checkout/offers/apply


- ### Account management service

  This microservice maps the Account management context.

  It is the microservice in charge of creating, validating and managing the Customer's account.

  #### API
  - [GET] **/account**
  - [PUT] /account/edit
  - [PUT] /account/ID/validate

- ### Store management service

  This microservice maps the Store management context.

  It is the microservice in charge of managing the refill operations of Dispensers and supporting the Customers in their Shopping.

  #### API
  - [GET] **/store/:idstore/dispenser**
  - [GET] **/store/:idstore/dispenser/:iddispenser**
  - [PUT] **/store/:idstore/dispenser/:iddispenser/refill**
  - [GET] /store/:idstore/carts
  - [GET] /store/:idstore/carts/:idcart


- ### Cart History service

  This microservice maps the Cart History context.

  It is the microservice in charge of accessing to Past purchases and the Products inside them.

  #### API
  - [GET] /history
  - [GET] /history/:idcart
  - [GET] /history/:idcart/:idproduct

## 2. Front-end applications

- ### Customer application
  
  Application for executing all the Customer's operations:

  - Create a new account
  - Modify the data inside
  - Logging in with credentials
  - Creating a new Cart
  - Add new Product in the Cart
  - Scan a Merch and visualize the Digital label
  - Visualize and apply offers
  - Proceed with Checkout operations
  - Visualize Past purchases

- ### Sales assistant application

  Application for executing all the Sales assistant's operations:

  - Logging in with credentials
  - Validate a Customer account
  - Manage the Dispeser refill
  - Access to the Open carts in a Store and manage as the owner (to support  Customer in their activities)

  (it may be useful to extend them by adding some o possibility of the Customer: scanning Merch, visualize and apply offers to Customer's Cart, ...)

## 3. Embedded system components

- ### Dispenser's weight sensor agent
  Software components in charge of managing the weight changing of Dispenser. In detail, it sends the weight measured to the system in the following conditions:
  
  - when the Customer start the Extraction
  - when the Customer ends the Exctraction
  - when the Sales assistant ends the Dispenser refill
  
  The system save the weight measured in those cases but it is measured the weight before and after the extraction to gurantee a fair treatment for each Customer.

  To manage all the extraction out of any Shopping session, it is expected to :
  - measure the differences between the last weight measured and the new one
  - have a notification system whenever the weight change without having the Reserved Container.