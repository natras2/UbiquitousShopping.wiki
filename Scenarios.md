Miro: [Miro](https://miro.com/app/board/uXjVOlex750=/?share_link_id=783867920534)

### Client registration

|||
|---|---|
|Description| THe process of registration of the Client to the system, allowing them to manage new carts |
|Actors| Client, Sales assistant |
|Associations| |
|Pre-conditions| |
|Post-conditions| |
|Main scenario| |
|Alternative scenarios| |
|||

### Authentication

|||
|---|---|
|Description| The process by which a Customer or a Sales assistant confirms their identity to the Portal and is authorized to perform operations on the system |
|Actors| Client, Sales assistant |
|Associations| Purchase history browsing, Merch scan, Profile management, Cart management, Cart generation, Product addition, Checkout & payment, Dispenser provision |
|Pre-conditions| The Client or the Sales assistant must have been registered to the system |
|Post-conditions| The Client or the Sales assistant is logged in |
|Main scenario| 1. The application shows the login screen for the Client or Sales assistant <br>2. The Client or Sales assistant enters their e-mail address and password <br>3. The Client or Sales assistant presses the button to log in <br>4. The system verifies the credentials and they are found to be correct <br>5. The Client or Sales assistant is shown a screen that allows them to perform the operations within their competence. |
|Alternative scenarios| 4a. The credentials are invalid <br>``A warning is shown to the Client or Sales assistant`` <br>4b. The Client is not registered <br>``An informational alert is shown and the Client is redirected to the signup page`` |
|||

### Purchase history browsing

|||
|---|---|
|Description| The process by which the _Client_ accesses the list of his _Past shopping_ and checks for the purchased _Product_ informations and _Digital Label_ |
|Actors| Client |
|Associations| Authentication |
|Pre-conditions| The _Client_ must be logged in |
|Post-conditions| None |
|Main scenario| 1. The client clicks on the "Past purchases" button <br>2. The "Past purchase" page is shown <br>3. They scroll the list of past purchases, ordered by date <br>4. They click on a cart <br>5. They check for the products they bought <br>6. They click on a product to check for the associated information and Digital Lable |
|Alternative scenarios| 2a. The client has never made any purchase at a store:<br>``The "Past page" will be shown with an error message`` |
|||

### Merch scan

|||
|---|---|
|Description| The process done by the Client to access to the _Digital Label_ of a _Merch_ and eventually proceed to the extraction.|
|Actors| Client|
|Associations| Authentication, Product addition|
|Pre-conditions| The Client must be logged in.|
|Post-conditions| |
|Main scenario| 1. The client has an _Open cart_ and clicks on the plus "+" button in the cart management view.<br>2. The Client scans the QR code near to the _Dispenser_.<br>3. The "Merch page" is shown.<br>4. The Client explore all the available information in the _Digital label_.<br>5. The Client press the button to start the _extraction_.|
|Alternative scenarios| A. The Client has not an _Open cart_ <br> ``1. The Client clicks on the button to explore the _Digital label_ of a _Merch_ on the "Home page"``<br>``5. The Client press the button to generate a _Cart_ and start the _Extraction_.``<br>B. The client uses NFC as addition method, the NFC reader has been enabled. <br>``2. The Client leans their phone on the NFC tag near to the _Dispenser_``|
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
|Pre-conditions| - The _Client_ must be logged in<br>- The _Client_ must have created a new _Open cart_<br>- The _Client_ must have chosen a product addition method |
|Post-conditions| - The _Product_ is in the _Cart_<br>- The _Merch weight_ of the _Dispenser_ is updated |
|Main scenario| 1. The client clicks on the plus "+" button in the cart management view <br/>2. The client scans the QR code near to the dispenser  <br/>3. The application stores the current _Merch weight_, stated by the Weight sensor on the target _Dispenser_ <br/>4. The client extracts the product from the _Dispenser_ <br/>5. The client clicks on a button to check-out from the dispenser <br/>6. The system stores the new _Merch weight_, stated by the Weight sensor and measures the difference with the initial _Merch weight_: it gets the _Product weight_ <br/>7. The application calculates the price of the product |
|Alternative scenarios| 2a. The client uses NFC as addition method, the NFC reader has been enabled <br/>``The client leans their phone on the NFC tag`` <br>3a. The _Merch weight_ read by the Weight sensor is sensibly different by the last _Merch weight_ stored on the system <br/>``The system returns an error message and an alert is sent to the Sales Assistant`` | 
|Assumption|The user won't change the method of addition (through QR scan or NFC) many times during a single shopping session |
|||

Note: It is the backend server that stores and manages the data referring the carts and the product addition, starting from the first connection to the weight sensor, to the calculation of the product price. In fact, the sensors are not connected with the user application, but only and exclusively with the central system. The moment the user uses the product tag to connect, the system reads the current weight of the sensor. As soon as the extraction is finished, the value of the weight sensor is read again, which will be saved by the system and used to calculate the difference with the initial weight, multiplying it by the weight per gram: this will return the price that will be pushed to the customer.

### Checkout and payment

|||
|---|---|
|Description| The process by which the _Client_ ends their _Shopping_ session and pays for the _Products_ in their _Cart_ |
|Actors| Client, Sales assistant |
|Associations| Authentication, Cart Management |
|Pre-conditions| - The _Client_ must be logged in<br>- The _Client_ must have created an _Open cart_ |
|Post-conditions| - The _Client_ has payed for their _Products_<br>- The status of the _Cart_ changes from _Open cart_ to _Closed cart_ |
|Main scenario| 1. The _Client_ clicks on the "End-of-shopping" button <br>2. A review of the _Cart_ is shown for confirmation <br>3. The _Cart_ gets confirmed and its status changes from _Open cart_ to _Closed cart_ <br>4. An _End-of-shopping QR code_ gets generated and shown <br>5. The _Client_ shows the _End-of-shopping QR code_ to the _Sales assistant_ <br>6. The _Sales assistant_ scans the _End-of-shopping QR code_ <br>7. The _Sales assistant_ enables the _Client_ for payment <br>8. The _Client_ pays for the _Products_ in the _Cart_ |
|Alternative scenarios| 2a. The _Cart_ is empty<br>``The cart gets nulled and the client gets redirected to the user application homepage``<br>3a. The _Cart_ doesn't get confirmed<br>``The client gets redirected to the cart management view`` |
|||

### Dispenser provision

|||
|---|---|
|Description| The process through which the _Sales assistant_ fills the _Dispenser_ |
|Actors| Sales assistant, Weight sensor |
|Associations| Authentication |
|Pre-conditions| The Sales assistant must be logged in |
|Post-conditions| - The _Dispenser_ is filled<br>- The _Merch weight_ of the targeted _Dispencer_ must be over the _Merch weight threshold_ |
|Main scenario| 1. The SA clicks on the "Store management" button <br>2. The SA clicks on the "Scan" button <br>3. The SA leans their phone on the NFC reader <br>4. The application stores the current _Merch weight_, stated by the Weight sensor on the target _Dispenser_ <br/>5. The client extracts the product from the _Dispenser_ <br>6. The SA refills the _Dispencer_ <br>7. The SA clicks on a button to check-out from the dispenser <br/>8. The system stores the new _Merch weight_, stated by the Weight sensor |
|Alternative scenarios| None |
|||
