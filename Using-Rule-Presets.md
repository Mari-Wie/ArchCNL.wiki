# General Information

In order to use predefined architecture rules and mappings for architectural styles there is an sub-option in ArchCNLs UI calles "Import Rules from Presets".

![Rule Presets Option in the menu](https://user-images.githubusercontent.com/27962057/161595785-e1dc8c5e-b52c-408a-b55f-376b01d6dee5.png)

Clicking this option opens up a three step process which can be used to import predefined architecture rules and mappings for a certain architectural style that will be customized to the application for which the architecture conformance should be checked.

## Step 1: Choosing the architectural style

In the first step the user has to choose the architectural style that the conformance of the architecture should be checked for.

Currently, as of 04-04-2022, ArchCNL supports the following options:

* Microservice Architecture
* Layered Architecture (still work in progress, no architecture rules and mappings are defined yet)

![Selecting the architectural style](https://user-images.githubusercontent.com/27962057/161596868-5fba8def-f2ae-4648-8ec6-ddf3d0e6d901.png)

## Step 2: Selecting the architecture rules

In the next step the user has to select the architecture rules that should be checked by ArchCNL. An architecture rule can either be activated or deactivated by clicking the checkbox next to it.

![image](https://user-images.githubusercontent.com/27962057/161597137-5497d4dc-b828-4e52-84ff-97a2466a5819.png)

## Step 3: Entering the custom information for you application

In order to customize the rules and templates to a specific application the user has to enter certain information.
In the following the options that can be entered by a user are described per architectural style.

**Please note that depending on how many architecture rules have been chosen in step 2 there might not be all options available.**

### Microservice Architecture

![image](https://user-images.githubusercontent.com/27962057/161598717-ef69fccb-cf0b-4093-b1c9-930d6a6e1d59.png)


These to fields are used in order to define the microservices for your microservice application. **After entering both, please make sure to add the microservice-information to the list by clicking the +-Button on the right.**

* Microservice Name: The name of your microservice
* Microservice Main Class Ending: The ending of the class name that is the main class for that microservice. In Java and Kotlin Applications, which can currently be checked with ArchCNL, this is the class that contains the main-method of the microservice.

![image](https://user-images.githubusercontent.com/27962057/161599683-8c0d8063-a5e0-45f1-b0bf-5dbd8023d802.png)

These fields are used to make sure that every microservice manages it's own data (decentralized persistence).

* DB-Access Mechanism: The name of the mechanism that is used within your microservices to manage the communication with any kind of database. This can for example be a spring data repository or a DAO. In general any class that manages the access to any database should be listed here.
* DB-Access Mechanism Ending: For each DB-Access Mechanism the user needs to enter the ending of the classes that represent such a mechanism. For spring data repositories this could for example be _Repository_.














