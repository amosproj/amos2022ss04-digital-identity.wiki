### Deprecated 

This page in the wiki is deprecated. An updated version can be viewed [here](https://github.com/amosproj/amos2022ss04-digital-identity/tree/main/Documentation/SoftwareArchitecture).

# Overview
This technical design documentation provides information on the architectural design decisions of the product. It will illustrate the components of the system and their relation to each other. Users of the software will gain an understanding of how the product works as well as understand the front- and backend architecture decisions.

The architecture of this software will be discussed first and afterwards it will go into the code architecture description.

# Architecture Description
* Please see [Architecture Description](https://github.com/amosproj/amos2022ss04-digital-identity/blob/main/Documentation/SoftwareArchitecture/SoftwareArchitectureDescription.pdf) for more information about the architecture of the Front- and Backend

## Overview of the Software Architecture
This software is made up of four main elements which communicate through the central element which is the backend. 
They are :
* Frontend : interface that facilitates communication between the user and the application.
* Backend : component for information and request management. It receives, processes and sends back the requests.
* Database : is in charge of storing the information that is used in the system.
* Lissi API : used for communication with lissi wallet.
 
![Software_Architecture_Classdiagram drawio](https://user-images.githubusercontent.com/88513912/172233839-b3ee31eb-0c48-41f9-a1c2-7d340270e774.png)

***

# Code Description
## Summary
The current product consists of 3 modules and 11 components
![FireShot Webpage Screenshot #056 - 'digital-identity documentation' - http](https://user-images.githubusercontent.com/88513912/172239151-5dc23c1a-c8e1-4639-af20-ee8835666177.png)

## Modules

* AppModule: used to import other modules

* AppRoutingModule: routing via links is defined there

* MaterialModule: used to import material library

![Screenshot 2022-06-06 221651](https://user-images.githubusercontent.com/88513912/172241382-580c2284-6ca2-49d9-8590-18ca0699d9dd.png)

## Routes
![Screenshot 2022-06-06 222909](https://user-images.githubusercontent.com/88513912/172243388-b138ffb9-6882-4ebd-8b26-9ed945f2a95f.png)

