## Subdomain: _Customer Information Management_

### CustomerRegistration

|||
|---|---|
|Description| The process of registration of informatio about the Customer to the system |
|Actors| Customer |
|Associations| |
|Pre-conditions| |
|Post-conditions| - The Customer received the QR code for validation |
|Main scenario| 1.  A screen containing a form requiring first name, last name, home address, the ID document number, e-mail address and a password is shown to the Customer <br>2. The Customer fills in the fields and presses the button to advance <br>3. The system informs the Customer of the next steps and asks for confirmation of the entered email address <br>4. The system sends the Customer's email address an email containing a QR code to be shown within 7 days to the Sales assistant at the nearest _Store_ <br> |
|Alternative scenarios| A. The email has not been received <br>``4. After 2 minutes of wait, the Customer can resend the email``<br> |
|||

### CustomerIDValidation

|||
|---|---|
|Description| The process of validation of the Customer account by verifying the compliance of the information inserted and the ID Card number |
|Actors| Sales assistant |
|Associations| |
|Pre-conditions| - The Customer must be done the registration |
|Post-conditions| - The Customer is registered to the system and can proceed with Shopping|
|Main scenario| 1.  The Customer shows the Validation QR code received by email <br>2. The Sales assistant accesses the "Validate user ID" page <br>3. The Sales assistant scans the QR code <br>4. The Sales assistant enters the Customer's ID number <br>6. The system verifies that the stored and entered ID numbers match and validates the account |
|Alternative scenarios| A. The code is not shown within 7 days<br>``2. The Sales assistant cannot access to the validation procedure and the Customer's data are deleted`` <br>B. The ID number doesn't match<br>``6. The Sales assistant can do up to 3 attempts, then the Customer's data are deleted`` |
|||

### ProfileManagement

|||
|---|---|
|Description| The process through which the Customer can update their personal information and preferences |
|Actors| Customer |
|Associations| Authentication |
|Pre-conditions| - The Customer must be logged in |
|Post-conditions| |
|Main scenario| 1. In the application's "Home page", the Customer clicks on the "Account" button <br>2. The Customer clicks on the button "Edit" near to the information to modify <br>3. The systems sends a mail to the Customer with the link to modify the information <br>4. The Customer press on the link and access to a web page for modifying the information <br>5. The Customer insert the information to modify and the new one. <br>6. The Customer press the button to confirm the data inserted and the system verify the compliance with the one stored in the system <br>7. The system sends a mail to the Customer to confirm the change of information |
|Alternative scenarios| A. The mail with the link has not been received <br>``4. After 2 minutes of wait, the Customer can press again the button and resend the email``<br>B. The link is not used in 30 minutes<br>``4. The operation of updating is stopped and the link is no more valid``<br>C. The information inserted by the Customer doesn't match with the ones stored in the system <br>``7. A warning is shown to the Customer and he can insert again up to 3 attempts, then the operation for updating is stopped and the link is no more valid``<br>D. The confirmation email has not been received <br>``8. The operation of updating is stopped and it must be re-started``<br> |
|||

### CartHistoryVisualization

|||
|---|---|
|Description| The process by which the Customer accesses the list of his _Past shopping_ and checks for the purchased _Product_ informations and _Digital Label_ |
|Actors| Customer |
|Associations| Authentication |
|Pre-conditions| - The Customer must be logged in |
|Post-conditions| |
|Main scenario| 1. The Customer clicks on the "Past purchases" button <br>2. The "Past purchase" page is shown <br>3. They scroll the list of _Past purchases_, ordered by date <br>4. They click on a _Cart_ <br>5. They check for the _Products_ they bought <br>6. They click on a _Product_ to check for the associated information and _Digital Label_ |
|Alternative scenarios| A. The Customer has never made any purchase at a _Store_:<br>``2. The "Past page" will be shown with an error message`` |
|||

## Subdomain: _Authentication_

### Authentication

|||
|---|---|
|Description| The process by which a Customer or a Sales assistant confirms their identity to the Portal and is authorized to perform operations on the system |
|Actors| Customer, Sales assistant |
|Associations| Purchase history browsing, Merch scan, Profile management, Cart management, Cart generation, Product addition, Checkout & payment, Dispenser provision |
|Pre-conditions| - The Customer or the Sales assistant must have been registered to the system |
|Post-conditions| - The Customer or the Sales assistant is logged in |
|Main scenario| 1. The application shows the login screen for the Customer or Sales assistant <br>2. The Customer or Sales assistant enters their e-mail address and password <br>3. The Customer or Sales assistant presses the button to log in <br>4. The system verifies the credentials and they are found to be correct <br>5. The Customer or Sales assistant is shown an "Home page" that allows them to perform the operations within their competence. |
|Alternative scenarios| A. The credentials are invalid <br>``4. A warning is shown to the Customer or Sales assistant`` <br>B. The Customer is not registered <br>``4. An informational alert is shown and the Customer is redirected to the signup page`` |
|||

## Subdomain: _Shopping Management_

### CartGeneration

|||
|---|---|
|Description| The process by which the Customer generates a new _Cart_ |
|Actors| Customer |
|Associations| Authentication |
|Pre-conditions| - The Customer must be logged in |
|Post-conditions| - An _Open cart_ is generated<br> - A _Shopping_ session gets started  |
|Main scenario| 1. In the application's "Home page", the Customer clicks on the "New cart" button<br>2. It is asked the user which method they're going to use to scan the _Merch tags_<br>3. The Customer selects QR code<br>4. The cart management view is shown |
|Alternative scenarios| A. The Customer wants to use NFC tag scanning<br>``3. The Customer selects NFC scan`` |
|||

### MerchScan

|||
|---|---|
|Description| The process done by the Customer to access to the _Digital Label_ of a _Merch_ and eventually proceed to the extraction.|
|Actors| Customer|
|Associations| Authentication, Product addition|
|Pre-conditions| - The Customer must be logged in.|
|Post-conditions| |
|Main scenario| 1. The Customer has an _Open cart_ and clicks on the plus "+" button in the cart management view.<br>2. The Customer scans the QR code near to the _Dispenser_.<br>3. The "Merch page" is shown.<br>4. The Customer explore all the available information in the _Digital Label_.<br>5. The Customer press the button to start the _extraction_.|
|Alternative scenarios| A. The Customer has not an _Open cart_ <br> ``1. The Customer clicks on the button to explore the Digital Label of a Merch on the "Home page"``<br>``5. The Customer press the button to generate a Cart and start the Extraction.``<br>B. The Customer uses NFC as addition method, the NFC reader has been enabled. <br>``2. The Customer leans their phone on the NFC tag near to the Dispenser``|
|||

### ProductAddition

|||
|---|---|
|Description| The process of adding a _Merch_ to the _Cart_ |
|Actors| Customer, Weight sensor|
|Associations| Authentication, Cart management, Merch scan |
|Pre-conditions| - The Customer must be logged in<br>- The Customer must have created a new _Open cart_<br>- The Customer must have chosen a product addition method |
|Post-conditions| - The _Product_ is in the _Cart_<br>- The _Merch weight_ of the _Dispenser_ is updated |
|Main scenario| 1. The Customer does the Merch scan <br> 2. The application stores the current _Merch weight_, stated by the Weight sensor on the target _Dispenser_ <br/>3. The Customer extracts the product from the _Dispenser_ <br/>4. The Customer clicks on a button to check-out from the dispenser <br/>5. The system stores the new _Merch weight_, stated by the Weight sensor and measures the difference with the initial _Merch weight_: it gets the _Product weight_ <br/>6. The application calculates the price of the product |
|Alternative scenarios| <br>A. The _Merch weight_ read by the Weight sensor is sensibly different by the last _Merch weight_ stored on the system <br/>``2. The system returns an error message and an alert is sent to the Sales assistant`` | 
|Assumption|The user won't change the method of addition (through QR scan or NFC) many times during a single shopping session |
|||

Note: It is the backend server that stores and manages the data referring the carts and the product addition, starting from the first connection to the weight sensor, to the calculation of the product price. In fact, the sensors are not connected with the user application, but only and exclusively with the central system. The moment the user uses the product tag to connect, the system reads the current weight of the sensor. As soon as the _Extraction_ is finished, the value of the weight sensor is read again, which will be saved by the system and used to calculate the difference with the initial weight, multiplying it by the weight per gram: this will return the price that will be pushed to the customer.

### OfferVisualization

|||
|---|---|
|Description| The process through which the Customer access to the Offers available |
|Actors| Customer |
|Associations| Authentication |
|Pre-conditions| - The Customer is logged in |
|Post-conditions| |
|Main scenario| 1. The Customer clicks on the button about offers <br>2. The Customer looks at the offers available for him and select one of them <br> 3. The application show the product concerning that offer <br> 4. The Customer press on the button of the products and accesses to Digital Label |
|Alternative scenarios| |
|||

### Cart management (**questo lo abbiamo tolto ma volevo chiederti conferma prima di eliminarlo**)

|||
|---|---|
|Description| The process through which the Customer can add _Products_, scroll over added _Products_ and checkout from the _Shopping_ session |
|Actors| Customer |
|Associations| Authentication, Cart management, Checkout & payment |
|Pre-conditions| - The Customer is logged in |
|Post-conditions| |
|Main scenario| 1. The Customer performs Product addition to the cart through the plus "+" button<br>2. The Customer scrolls over added product, access _Products_' _Digital Label_, check for _Product weight_ and prices, explore _Applicable offers_ and check the current _Total price_<br>3. The Customer performs Checkout & payment through the "End of shopping" button |
|Alternative scenarios| |
|||

Note: once the new Open cart gets generated, it asks the user which method of product addition they want to use (QR code or NFC). It will change the plus "+" button to make it adhere to the preference of the user. The addition method can be easily changed by holding pressed the plus "+" button.


## Subdomain: _Checkout_

N.B. Qui ho deciso di escludere lo use case della offer application perchè mi è sembrato essere solo uno step del checkout piuttosto che una casisitica a sé stante

### Checkout

|||
|---|---|
|Description| The process by which the Customer ends their _Shopping_ session, applies the Offers and pays for the _Products_ in their _Cart_ |
|Actors| Customer, Sales assistant |
|Associations| Authentication |
|Pre-conditions| - The Customer must be logged in<br>- The Customer must have created an _Open cart_ |
|Post-conditions| - The Customer has payed for their _Products_<br>- The status of the _Cart_ changes from _Open cart_ to _Closed cart_ |
|Main scenario| 1. The Customer clicks on the "End-of-shopping" button <br>2. The system calculates and apply discounts and offers<br>3. A review of the _Cart_ (_Product_ + prices) is shown for confirmation <br>4. The _Cart_ gets confirmed and its status changes from _Open cart_ to _Closed cart_ <br>5. An _End-of-shopping QR code_ gets generated and shown <br>6. The Customer shows the _End-of-shopping QR code_ to the Sales assistant <br>7. The Sales assistant scans the _End-of-shopping QR code_ <br>8. The Sales assistant enables the Customer for payment <br>9. The Customer pays for the _Products_ in the _Cart_ |
|Alternative scenarios| A. The _Cart_ is empty<br>``2. The cart gets nulled and the Customer gets redirected to the user application "Home Page"``<br>B. The _Cart_ doesn't get confirmed by the Customer<br>``3. The Customer gets redirected to the cart management view`` |
|||

## Subdomain: _Store Management_

### DispenserProvisioning

|||
|---|---|
|Description| The process through which the Sales assistant fills the _Dispenser_ |
|Actors| Sales assistant, Weight sensor |
|Associations| Authentication |
|Pre-conditions| The Sales assistant must be logged in |
|Post-conditions| - The _Dispenser_ is filled<br>- The _Merch weight_ of the targeted _Dispencer_ must be over the _Merch weight threshold_ |
|Main scenario| 1. The SA clicks on the "Store management" button <br>2. The SA clicks on the "Scan" button <br>3. The SA leans their phone on the NFC reader <br>4. The application stores the current _Merch weight_, stated by the Weight sensor on the target _Dispenser_ <br/>5. The Customer extracts the product from the _Dispenser_ <br>6. The SA refills the _Dispencer_ <br>7. The SA clicks on a button to check-out from the dispenser <br/>8. The system stores the new _Merch weight_, stated by the Weight sensor |
|Alternative scenarios| |
|||

### StoreCartsMonitoring

|||
|---|---|
|Description| The process through which the Sales assistant access to the Open carts in the Store in a certain moment |
|Actors| Sales assistant |
|Associations| Authentication |
|Pre-conditions| - The Sales assistant must be logged in |
|Post-conditions| |
|Main scenario| 1. The Sales assistant press the button "Carts in Store" and access to the "Carts in Store" screen <br>2. The system shows the list with all the Open carts in the Store <br> 3. The Sales assistant scrolls them and access to one of them to support the Shopping of the Customer <br> 4. The system shows the Product inserted in the Open cart <br> |
|Alternative scenarios| A. The Cart clicked is not Open Cart anymore <br>``4. Error page and the Sales assistant gets redirected to the to the "Carts in Store" screen``<br> |
|||