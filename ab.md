# Abstract
One of the main problems in our consumer-driven society is the huge amount of plastic wasted every day, plastic coming in large part from product packaging. Albeit their operations have the largest impact in these terms, GDOs are failing at providing valuable solutions to this problem so, in recent years, new business models have been diffusing to address it. An example of this is provided by [Negozio Leggero](https://www.negozioleggero.it/), a retail chain counting more than 20 shops throughout Italy and Switzerland, whose value proposition is to remove packages in the last stages of the groceries' supply chain.

This project aims to support this new way of purchasing groceries, addressing one of the most impacting aspects of this approach: as the customers must be served, their shopping experience is strictly linked to the operations of the sales assistants.

The proposed solution sets out to allow customers to be more autonomous during the shopping session, assisting them by tracking the extraction of unpackaged products from dispensers that weight autonomously the precise quantity of goods extracted, through the employment of weight sensors. The information about the products would be saved inside a digital cart containing a comprehensive and informative summary of all the products taken by customers. 

The customer concludes the shopping session with a checkout procedure involving the generation of an "end-of-shopping QR" to be scanned by the sales assistant to move forward with the payment procedures.

The system involves two actors:
* **Customer**: which uses the application to track the products to buy, storing the associated information in a digital cart.
* **Sales assistant**: which assists the customer during the entire shopping session and allows them to pay.

The application should allow the Customers to:
* Create a new cart in which the products are inserted.
* Access the information about the products in the store, such as the expiration date, all the mandatory information to be inserted according to the law, as well as any supply chain traceability information.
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
