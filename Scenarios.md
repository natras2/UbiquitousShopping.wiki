Link Miro: [Miro](https://miro.com/app/board/uXjVOlex750=/?share_link_id=783867920534)

### Authentication

|||
|---|---|
|Description| |
|Actors| |
|Associations| |
|Pre-conditions| |
|Post-conditions| |
|Main scenario| |
|Alternative scenarios| |
|||

### Purchase history browsing

|||
|---|---|
|Description| The process by which the user accesses the list of his past purchases and carts and checks for the purchased product informations |
|Actors| Client |
|Associations| Authentication |
|Pre-conditions| The client must be logged in |
|Post-conditions| None |
|Main scenario| 1. The client clicks on the "Past purchases" button <br>2. The "Past purchase" page is shown <br>3. They scroll the list of past purchases, ordered by date <br>4. They click on a cart <br>5. They check for the products they bought <br>6. They click on a product to check for the associated information and Digital Lable |
|Alternative scenarios| 2a. The client has never made any purchase at a store:<br>``The "Past page" will be shown with an error message`` |
|||

### Merch scan

|||
|---|---|
|Description| |
|Actors| |
|Associations| |
|Pre-conditions| |
|Post-conditions| |
|Main scenario| |
|Alternative scenarios| |
|||

### Profile management

|||
|---|---|
|Description| |
|Actors| |
|Associations| |
|Pre-conditions| |
|Post-conditions| |
|Main scenario| |
|Alternative scenarios| |
|||

### Cart management

|||
|---|---|
|Description| |
|Actors| |
|Associations| |
|Pre-conditions| |
|Post-conditions| |
|Main scenario| |
|Alternative scenarios| |
|||

### Cart generation

|||
|---|---|
|Description| |
|Actors| |
|Associations| |
|Pre-conditions| |
|Post-conditions| |
|Main scenario| |
|Alternative scenarios| |
|||

Note: once the new Open cart gets generated, it asks the user which method of product addition they want to use (QR code or NFC). It will change the plus "+" button to make it adhere to the preference of the user. The addition method can be easily changed by holding pressed the plus "+" button.

### Product addition

|||
|---|---|
|Description| The process of adding a _Merch_ to the _Cart_ |
|Actors| Client, Weight sensor|
|Associations| Authentication, Cart management |
|Pre-conditions| The _Client_ must be logged in, they must have created a new _Open cart_ and must have chosen a product addition method |
|Post-conditions| The _Product_ is in the _Cart_, the _Merch weight_ of the _Dispenser_ is updated |
|Main scenario| 1. The client clicks on the plus "+" button in the cart management view <br/>2. The client scans the QR code near to the dispenser  <br/>3. The application stores the current _Merch weight_, stated by the Weight sensor on the target _Dispenser_ <br/>4. The client extracts the product from the _Dispenser_ <br/>5. The client clicks on a button to check-out from the dispenser <br/>6. The system stores the new _Merch weight_, stated by the Weight sensor and measures the difference with the initial _Merch weight_: it gets the _Product weight_ <br/>7. The application calculates the price of the product |
|Alternative scenarios| 2a. The client uses NFC as addition method, the NFC reader has been enabled <br/>``The client leans their phone on the NFC tag`` | 
|Assumption|The user won't change the method of addition (through QR scan or NFC) many times during a single shopping session |
|||

Note: It is the backend server that stores and manages the data referring the carts and the product addition, starting from the first connection to the weight sensor, to the calculation of the product price. In fact, the sensors are not connected with the user application, but only and exclusively with the central system. The moment the user uses the product tag to connect, the system reads the current weight of the sensor. As soon as the extraction is finished, the value of the weight sensor is read again, which will be saved by the system and used to calculate the difference with the initial weight, multiplying it by the weight per gram: this will return the price that will be pushed to the customer.

- mantenere il peso attuale del merch serve per l'approvvigionamento. Il sistema può mantenere, per ciascun prodotto il prezzo al grammo e una threshold che, se superata, invia un alert all'applicativo dei sales assistant per la provision.

### Checkout and payment

|||
|---|---|
|Description| |
|Actors| |
|Associations| |
|Pre-conditions| |
|Post-conditions| |
|Main scenario| |
|Alternative scenarios| |
|||

### Dispenser provision

|||
|---|---|
|Description| |
|Actors| |
|Associations| |
|Pre-conditions| |
|Post-conditions| |
|Main scenario| |
|Alternative scenarios| |
|||
