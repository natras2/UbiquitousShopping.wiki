This is the documentation of our SE project for the course of SE @DTM - University of Bologna.

Read the documentation below.

## [Abstract](Abstract)

## Software requirements and ubiquitous language definition

* [Glossary](Glossary)
* [Eventstorming](https://miro.com/app/board/uXjVOyEJ3Tk=/?share_link_id=138010550818) `external` 
* [Business domain and subdomains](Domain-and-subdomains)
* Use Cases
    - [Use cases diagram](Use-Cases-Diagram)   
    - [Scenarios](Scenarios)

## Context Map and Bounded contexts definition

* [Context Map](https://miro.com/app/board/uXjVPI4FM0c=/?share_link_id=942202296754) `external` 
* [Bounded contexts description](bounded-contexts-description)

## Software architecture

A backend server manages the application entirely. In fact, keeping the application on system is useful in case of user application crash, as if the operator can access all _Open carts_ in the store, then, assuming a window of time for recovery, the cart can be restored.
Moreover, it becomes necessary to manage and analyse user cart data (e.g., inference of clients' shopping preferences).

* [Software components](Software-components)
* [Deployment architecture](Deployment-architecture)

### Microservices 

* [Microservices board](Microservices-board)
* [Microservices description](Microservices-description)