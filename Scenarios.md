Miro: [Miro](https://miro.com/app/board/uXjVOlex750=/?share_link_id=783867920534)

### Client registration

|||
|---|---|
|Description| The process of registration of the Client to the system, allowing them to manage new carts |
|Actors| Client, Sales assistant |
|Associations| |
|Pre-conditions| |
|Post-conditions| The Client is registered to the system |
|Main scenario| 1.  A screen containing a form requiring first name, last name, home address, the ID document number, e-mail address and a password is shown to the Client <br>2. The Client fills in the fields and presses the button to advance <br>3. The system informs the Client of the next steps and asks for confirmation of the entered email address <br>4. The system sends the Client's email address an email containing a QR code to be shown within 7 days to the Sales assistant at the nearest _Store_ <br>5. The Sales assistant accesses the "Validate user ID" page <br>6. The Sales assistant scans the QR code <br>7. The Sales assistant enters the Client's ID number <br>8. The system verifies that the stored and entered ID numbers match and validates the account |
|Alternative scenarios| A. The email has not been received <br>``4. After 2 minutes of wait, the Client can resend the email``<br> B. The code is not shown within 7 days<br>``4. The Client's data are deleted`` <br>C. The ID number doesn't match<br>``9. The Sales assistant can do up to 3 attempts, then the Client's data are deleted`` |
|||

### Authentication

|||
|---|---|
|Description| The process by which a Customer or a Sales assistant confirms their identity to the Portal and is authorized to perform operations on the system |
|Actors| Client, Sales assistant |
|Associations| Purchase history browsing, Merch scan, Profile management, Cart management, Cart generation, Product addition, Checkout & payment, Dispenser provision |
|Pre-conditions| The Client or the Sales assistant must have been registered to the system |
|Post-conditions| The Client or the Sales assistant is logged in |
|Main scenario| 1. The application shows the login screen for the Client or Sales assistant <br>2. The Client or Sales assistant enters their e-mail address and password <br>3. The Client or Sales assistant presses the button to log in <br>4. The system verifies the credentials and they are found to be correct <br>5. The Client or Sales assistant is shown an "Home page" that allows them to perform the operations within their competence. |
|Alternative scenarios| A. The credentials are invalid <br>``4. A warning is shown to the Client or Sales assistant`` <br>B. The Client is not registered <br>``4. An informational alert is shown and the Client is redirected to the signup page`` |
|||

### Purchase history browsing

|||
|---|---|
|Description| The process by which the Client accesses the list of his _Past shopping_ and checks for the purchased _Product_ informations and _Digital Label_ |
|Actors| Client |
|Associations| Authentication |
|Pre-conditions| The Client must be logged in |
|Post-conditions| |
|Main scenario| 1. The Client clicks on the "Past purchases" button <br>2. The "Past purchase" page is shown <br>3. They scroll the list of _Past purchases_, ordered by date <br>4. They click on a _Cart_ <br>5. They check for the _Products_ they bought <br>6. They click on a _Product_ to check for the associated information and _Digital Label_ |
|Alternative scenarios| A. The Client has never made any purchase at a _Store_:<br>``2. The "Past page" will be shown with an error message`` |
|||

### Merch scan

|||
|---|---|
|Description| The process done by the Client to access to the _Digital Label_ of a _Merch_ and eventually proceed to the extraction.|
|Actors| Client|
|Associations| Authentication, Product addition|
|Pre-conditions| The Client must be logged in.|
|Post-conditions| |
|Main scenario| 1. The Client has an _Open cart_ and clicks on the plus "+" button in the cart management view.<br>2. The Client scans the QR code near to the _Dispenser_.<br>3. The "Merch page" is shown.<br>4. The Client explore all the available information in the _Digital Label_.<br>5. The Client press the button to start the _extraction_.|
|Alternative scenarios| A. The Client has not an _Open cart_ <br> ``1. The Client clicks on the button to explore the Digital Label of a Merch on the "Home page"``<br>``5. The Client press the button to generate a Cart and start the Extraction.``<br>B. The Client uses NFC as addition method, the NFC reader has been enabled. <br>``2. The Client leans their phone on the NFC tag near to the Dispenser``|
|||

### Profile management

|||
|---|---|
|Description| The process through which the Client can update their personal information and preferences |
|Actors| Client |
|Associations| Authentication |
|Pre-conditions| The Client must be logged in |
|Post-conditions| |
|Main scenario| 1. In the application's "Home page", the Client clicks on the "Account" button <br>2. The Account page is shown<br>3. The Client changes its personal information through the text fields on the page |
|Alternative scenarios| |
|||

### Cart management

|||
|---|---|
|Description| The process through which the Client can add _Products_, scroll over added _Products_ and checkout from the _Shopping_ session |
|Actors| Client |
|Associations| Authentication, Cart management, Checkout & payment |
|Pre-conditions| The Client is logged in |
|Post-conditions| |
|Main scenario| 1. The Client performs Product addition to the cart through the plus "+" button<br>2. The Client scrolls over added product, access _Products_' _Digital Label_, check for _Product weight_ and prices, explore _Applicable offers_ and check the current _Total price_<br>3. The Client performs Checkout & payment through the "End of shopping" button |
|Alternative scenarios| |
|||

### Cart generation

|||
|---|---|
|Description| The process by which the Client generates a new _Cart_ |
|Actors| Client |
|Associations| Authentication |
|Pre-conditions| The Client must be logged in |
|Post-conditions| - An _Open cart_ is generated<br> - A _Shopping_ session gets started  |
|Main scenario| 1. In the application's "Home page", the Client clicks on the "New cart" button<br>2. It is asked the user which method they're going to use to scan the _Merch tags_<br>3. The Client selects QR code<br>4. The cart management view is shown |
|Alternative scenarios| A. The Client wants to use NFC tag scanning<br>``3. The Client selects NFC scan`` |
|||

Note: once the new Open cart gets generated, it asks the user which method of product addition they want to use (QR code or NFC). It will change the plus "+" button to make it adhere to the preference of the user. The addition method can be easily changed by holding pressed the plus "+" button.

### Product addition

|||
|---|---|
|Description| The process of adding a _Merch_ to the _Cart_ |
|Actors| Client, Weight sensor|
|Associations| Authentication, Cart management, Merch scan |
|Pre-conditions| - The Client must be logged in<br>- The Client must have created a new _Open cart_<br>- The Client must have chosen a product addition method |
|Post-conditions| - The _Product_ is in the _Cart_<br>- The _Merch weight_ of the _Dispenser_ is updated |
|Main scenario| 1. The Client does the Merch scan <br> 2. The application stores the current _Merch weight_, stated by the Weight sensor on the target _Dispenser_ <br/>3. The Client extracts the product from the _Dispenser_ <br/>4. The Client clicks on a button to check-out from the dispenser <br/>5. The system stores the new _Merch weight_, stated by the Weight sensor and measures the difference with the initial _Merch weight_: it gets the _Product weight_ <br/>6. The application calculates the price of the product |
|Alternative scenarios| <br>A. The _Merch weight_ read by the Weight sensor is sensibly different by the last _Merch weight_ stored on the system <br/>``2. The system returns an error message and an alert is sent to the Sales assistant`` | 
|Assumption|The user won't change the method of addition (through QR scan or NFC) many times during a single shopping session |
|||

Note: It is the backend server that stores and manages the data referring the carts and the product addition, starting from the first connection to the weight sensor, to the calculation of the product price. In fact, the sensors are not connected with the user application, but only and exclusively with the central system. The moment the user uses the product tag to connect, the system reads the current weight of the sensor. As soon as the _Extraction_ is finished, the value of the weight sensor is read again, which will be saved by the system and used to calculate the difference with the initial weight, multiplying it by the weight per gram: this will return the price that will be pushed to the customer.

### Checkout and payment

|||
|---|---|
|Description| The process by which the Client ends their _Shopping_ session and pays for the _Products_ in their _Cart_ |
|Actors| Client, Sales assistant |
|Associations| Authentication, Cart management |
|Pre-conditions| - The Client must be logged in<br>- The Client must have created an _Open cart_ |
|Post-conditions| - The Client has payed for their _Products_<br>- The status of the _Cart_ changes from _Open cart_ to _Closed cart_ |
|Main scenario| 1. The Client clicks on the "End-of-shopping" button <br>2. The system calculates and apply discounts and offers<br>3. A review of the _Cart_ (_Product_ + prices) is shown for confirmation <br>4. The _Cart_ gets confirmed and its status changes from _Open cart_ to _Closed cart_ <br>5. An _End-of-shopping QR code_ gets generated and shown <br>6. The Client shows the _End-of-shopping QR code_ to the Sales assistant <br>7. The Sales assistant scans the _End-of-shopping QR code_ <br>8. The Sales assistant enables the Client for payment <br>9. The Client pays for the _Products_ in the _Cart_ |
|Alternative scenarios| A. The _Cart_ is empty<br>``2. The cart gets nulled and the Client gets redirected to the user application "Home Page"``<br>B. The _Cart_ doesn't get confirmed by the Client<br>``3. The Client gets redirected to the cart management view`` |
|||

### Dispenser provision

|||
|---|---|
|Description| The process through which the Sales assistant fills the _Dispenser_ |
|Actors| Sales assistant, Weight sensor |
|Associations| Authentication |
|Pre-conditions| The Sales assistant must be logged in |
|Post-conditions| - The _Dispenser_ is filled<br>- The _Merch weight_ of the targeted _Dispencer_ must be over the _Merch weight threshold_ |
|Main scenario| 1. The SA clicks on the "Store management" button <br>2. The SA clicks on the "Scan" button <br>3. The SA leans their phone on the NFC reader <br>4. The application stores the current _Merch weight_, stated by the Weight sensor on the target _Dispenser_ <br/>5. The Client extracts the product from the _Dispenser_ <br>6. The SA refills the _Dispencer_ <br>7. The SA clicks on a button to check-out from the dispenser <br/>8. The system stores the new _Merch weight_, stated by the Weight sensor |
|Alternative scenarios| |
|||
