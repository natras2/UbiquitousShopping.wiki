This is the documentation of our SE project for the course of SE @DTM - University of Bologna.

Read the documentation below.

[Abstract](Abstract)

### Software requirements and ubiquitous language definition

* [Glossary](Glossary)
* [Eventstorming](https://miro.com/app/board/uXjVOyEJ3Tk=/?share_link_id=138010550818) `external` 
* [Context Map](https://miro.com/app/board/uXjVPI4FM0c=/?share_link_id=942202296754) `external` 
* Use Cases
    - [Use cases diagram](Use-Cases-Diagram)   
    - [Scenarios](Scenarios)


### Software architecture

A backend server manages the application entirely, starting from the first connection to the weight sensor, to the calculation of the product price. In fact, the sensors are not connected with the user application, but only and exclusively with the central system. The moment the user uses the product tag to connect, the system reads the current weight of the sensor. As soon as the extraction is finished, the value of the weight sensor is read again, which will be saved by the system and used to calculate the difference with the initial weight, multiplying it by the weight per gram: this will return the price that will be pushed to the customer.

Keeping the application on system is useful in case of:
- User application crash. If the operator can access all _Open carts_ in the store, then, assuming a window of time for recovery, the cart can be restored.
- Management and analysis of user cart data (e.g., inference of clients' shopping preferences).

* [Backend Microservices](https://github.com/natras2/gianfranco/wiki/Abstract)
