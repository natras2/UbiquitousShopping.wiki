The following glossary would help the reader to understand the terms used in the ubiquitous language specific for this project.

### **Customer**
It is the subject which access the shop to buy the different kind of merch offered.

Synonyms: ***User***, ***Buyer***, ***Client***

### **Sales assistant**
It is the subject which verifies the weight of the concrete pruducts and the ones registered in the system; then allows to the User to pay and complete the purchase 

Synonyms: ***Cashier***, ***Operator***

### **Merch**
Good stocked inside the *Merch container* that can be bought by the *User*.

For each merch we could store a *Price per gram* and a *Merch weight threshold*, that, once trailed, pulls the system to send an alert to the *Sales assistants* for provisioning.

### **Product**
Amount of *Merch* moved inside the *Client container* and added to the *Cart*.

Synonyms: ***Cart item***, ***Weighted merch***

### **Digital Label**
The set of informations referring to a specific merch and its supply chain (e.g. origin, producers, intermediaries, guarantees provided) with the *Stores* where it is present. 

### **User registration**
Enrollment process of the *User* inside the application.

Synonyms: ***User sign up***

### **Shopping**
Purchase session of the *User* on the application.

### **Product weight**
The weight of the *Product* extracted. It is given by the difference between initial and final *Merch weights*

### **Client container**
Container used by the the *User* to stock the *Product*.

### **Merch container**
Container which stocks the *Merch* before the extraction and purchase of the *User*.

Synonyms: ***Dispenser***

### **Extraction**
The process of handling a *Merch* from the *Merch container* to the *Client container*.

### **Cart**
List of *Product* that *User* is buying.

Status of *Cart*:  
- ***Open cart***: The cart can be modified by adding a product inside since it is currently being used by a *Client* to make *Shopping*.
- ***Closed cart***: The cart cannot be modified since the *Shopping* is ended.

### **Cart receipt**
The outcome of the *Shopping* inside the application including the list of *Products* bought.

### **Merch container status**
The status that *Merch container* can assume.

Status of *Merch container*:  
- ***Reserved Container***: The container is being used by a *Client*.
- ***Available Container***: The container is free to be used by another *Client*.

### **End-of-shopping QR code**
The QR code to be shown to the *Cashier* at the end of *Shopping*.

It contains information about the *Cart*.

### **Merch QR code**
The QR code that the *User* can scan to read further information about a specific *Merch*.

It contains information about the *Merch* (origin and information about supply chain).

### **Store**
The location where the client is entered to shop.

### **Store tag**
The QR code that the *Client* can scan to explore the sales and information about the *Store*.

It contains information as number of operators, quantity of plastic and CO2 saved in the week (eg.), ... .

### **Weight sensor**
The weight sensor used to measure the difference between the initial weight of the *Dispenser* and the final weight after the extraction (initial weight - product extracted).

### **Merch weight**
The weight of the *Merch*.

### **Product tag**
The QR code or NFC tag that is scanned by *User* to start the extraction.

### **Past shopping**
*Carts* of the previous *Shopping* sessions.

Synonyms: ***Past purchases***, ***Cart history***

### **Product addition method**
The way used by the *Client* to scan the *Product tag*.

### **Plus "+" button**
The button to press for adding a new *Product* to the *Cart*.

### **Merch weight threshold**
The weight threshold of a *Merch* in a *Dispencer*, under which value the *Sales assistant* gets alerted for provision

### **Total price**
The sum of the prices of the *Products* in the *Cart* during a *Shopping* session

### **Promotional offers**
The available offers that can be applied by a *User* since he verified the necessary conditions (if present)

Synonyms: ***Offers***, ***Available offers***

### **Checkout**
The operation executed by the *Customer* to end *Shopping*, so change the status of *Cart* from *Open cart* to *Close cart*.

### **Registration**
The operation executed by the *Customer* for creating the profile in the system by the insert of personal information, **that still require** the validation by a *Sales assistant*.

### **ID Validation**
The operation executed by the *Sales assistant* to confirm the data inserted by the *Customer* in the *Registration*.

### **Validation QR code**
The code used by the *Sales assistant* to validate the *Registration* of the *Customer*.

### **Cart owner**
The *Customer* whose a Cart is associated to.

It also identifies the rights of a *Sales assistant* to operate on behalf of a *Costumer* that requires assistance during the *Shopping* session