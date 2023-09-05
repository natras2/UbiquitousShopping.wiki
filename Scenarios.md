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
|Main scenario| 1. The client clicks on the plus "+" button in the cart management view <br/>2. The client scans the QR code near to the dispenser  <br/>3. The user application stores the current _Merch weight_, stated by the Weight sensor on the  <br/>4. The client extracts the product from the dispenser <br/>5. The client clicks on a button to check-out from the dispenser <br/>6. The system stores the new _Merch weight_, stated by the Weight sensor and measures the difference with the initial Merch weight <br/>7. The system calculates the price of the product |
|Alternative scenarios| 2a. The client uses NFC as addition method, the NFC reader has been enabled <br/>``The client leans their phone on the NFC tag`` | 
|Assumption|The user won't change the method of addition (through QR scan or NFC) many times during a single shopping session |
|||

Note: 
- il sistema centrale gestisce interamente l'applicazione, a partire dalla prima connessione al sensore di peso, fino al calcolo del peso. I sensori infatti non sono collegai con l'applicativo utenta ma solo ed esclusivamente con il sistema centrale. Nel momento che l'utente usa il Product tag per collegarsi, il sistema legge il peso attuale del sensore. Nel momento in cui l'estrazione è terminata viene letto nuovamente il valore del sensore di peso, che verrà salvato dal sistema e utilizzato per calcolare la differenza col peso iniziale, moltiplicandola per il peso al grammo: questo restituirà il prezzo che verrà pushato al cliente.
- mantenere l'applicativo su sistema è utile in caso di:
   - crash dell'applicativo utente. Se l'operatore può accedere a tutti gli Open cart in negozio, allora, ipotizzando una finestra di tempo per il recovery, il carrello può essere recuperato.
   - gestone e analisi dei dati sui carrelli degli utenti (e.g. preferenze d'acquisto).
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
