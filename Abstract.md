## Problem
One of the main problems in our consumer-driven society is the huge amount of plastic wasted every day. The origins can be many and sometimes far from what citizens can see, although in some of them they part of the system and they literlly touch the waste: this is the case of grocery packaging in supermarket. 
Most of the time that a client purchase a good, a considerable portion is plastic. A study of Eva Pongrácz of 2007 ("The Environmental Impacts of Packaging.") discussed about the weight portion of packaging bought per each category of grocery, and it is not surprising to notice that many common goods have this percentage from 20-30% up to 60-80%. Basically the client is purchasing packaging with a bit of food, but her the point is understand: is the grocery packaging really necessary? The answer is "If the supply chain and the selling modality of retailers work in a certain way, yes". The package is critical for tracking the product, showing the legal information (expiring date and nutritional data), moving the single portion from producer to client easily and facilitating as most the provision procedures.
The large-scale distribution is designed to need the packaging, but re-planning the operations could avoid it.

Albeit their operations have a large impact in these terms, the large-scale retailers are failing at providing valuable solutions to this problem so, in recent years, new business models have been diffusing to address it. An example of this is provided by [Negozio Leggero](https://www.negozioleggero.it/), a retail chain counting more than 20 shops throughout Italy and Switzerland, whose value proposition is to sell groceries without packages by re-organising the groceries' supply chain.

This project aims to support this new way of purchasing groceries, addressing one of the most impacting aspects of this approach: as the customers must be served, their shopping experience is strictly linked to the operations of the sales assistants. This sets a constraint to the scalability of the business and to the possibility to have a strong impact on the planet. 

## Solution
The proposed solution sets out to allow customers to be more autonomous during the shopping session, assisting them by tracking the extraction of unpackaged products from dispensers that weight autonomously the precise quantity of goods extracted, through the employment of weight sensors. The information about the products would be saved inside a digital cart containing a comprehensive and informative summary of all the products taken by customers. 

The customer concludes the shopping session with a checkout procedure involving the generation of an "end-of-shopping QR" to be scanned by the sales assistant to move forward with the payment procedures.

The system involves two actors:
* **Customer**: which uses the application to track the products to buy, storing the associated information in a digital cart.
* **Sales assistant**: which assists the customer during the entire shopping session and allows them to pay.

The application should allow the Customers to:
* Create a new cart in which the products are inserted.
* Access the information about the products in the store (Digital label), such as the expiration date, all the mandatory information to be inserted according to the law, as well as any supply chain traceability information.
* Select the product to extract.
* Access to the above-mentioned information about the products already added to the cart and their price.
* Explore sales and active promotions.
* Produce the "end-of-shopping QR code" to be shown to the sales assistant.
* Access to the past shopping sessions and the above-mentioned information about bought products.

Moreover, the system should allow the Sales assistants to:
* Have a comprehensive overview of the open carts within the shop.
* Open the shopping session for customers facing difficulties using the application or needing support.
* Refill empty dispensers.
* Scan the "end-of-shopping QR code" produced by the Customer.
* Allow the Customer to proceed to pay.

## Alpha version
The project is at an early stage with a working version, based on real DB and working APIs, that allow to make certain operations:
* Authenticate with real credentials
* Open a new cart and start a new shopping session
* Scan the QR code of certain products
* Generate randomly a weight and add a product to the cart 
* Close a cart and proceed with checkout operations
* Proceed with refill operations of the Sales assistant
 
Below are shown some screens.

Customer operations:
1. Home page with the possibility to open a new cart.
2. Page selecting the products scanning method: QR code or NFC.
3. Virtual cart where is possible to access to the Digital label of the products and proceed with the Checkout operations (by creating an "end-of-shopping QR code").
4. Digital label of a product after extraction operations.
![image](https://github.com/natras2/UbiquitousShopping/assets/104080631/22788e97-5135-484d-8e7b-d4580a2f354e)

Sales assistant operations:
The screens visualized by the Sales assistant during the refill operations.
![image](https://github.com/natras2/UbiquitousShopping/assets/104080631/cf485c9b-6a80-44d7-83f8-e1f24021a0a1)
