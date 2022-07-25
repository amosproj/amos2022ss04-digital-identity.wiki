# Introduction
This document helps the user(HR Employe) to use the Digital Identity Software and understand the main implemented feature. Hoping that the application itself is intuitive.

# User Guide
The following views can be found on our application.

* [Login Page](#Login-Page)
* [Home (Landing Page)](#Home(Landing-Page))
* [Overview of Digital Identities](#Overview-of-Digital-Identities)
* [Create new Digital Identity](#Create-new-Digital-Identity)
* [Overview of Schemas](#Overview-of-Schemas)
* [Create new Schemas](#Create-new-Schema)
* [Overview of Credential Definition](#Overview-of-Credential-Definition)
* [Create new Credential Definition](#Create-new-Credential-Definition)
* [Overview of Proof Template](#Overview-of-Proof-Template)
* [Create new Proof Template](#Create-new-Proof-Template)

## Login Page
The login page is used to log into the software by entring the email and the password. It is the first page that appears after you have launched the application.

![Capture d’écran 2022-07-24 190116](https://user-images.githubusercontent.com/88513912/180660286-38281612-4ed7-470d-825b-5e3db9c4aa59.png)

* To have access to the different views and functionalities of the application, the user must be registered beforehand and have obtained an initial password which will allow him to make his first connection.
* On the login page the user has the possibility of displaying his password in plain text by clicking on the following icon 
![Capture d’écran 2022-07-24 020228](https://user-images.githubusercontent.com/88513912/180627891-398ff8aa-b19d-4a81-801a-06e9b00057c3.png).
* In case the user has forgotten his password, he can click on "**Forgot password?**" to obtain a new password by email after entering his email address with which he registered. After clicking on it the user gets this pop up:
![Capture d’écran 2022-07-25 075823](https://user-images.githubusercontent.com/88513912/180717188-a2d633f4-3df9-4528-ad96-95222af785d2.png)
* when the user clicks on login after having filled in the correct login data, he is redirected to the landing page of the application.
***

### Creation of first user:

For that click on 'Forgot Password?' and enter the mail of the first HR employee. He gets then a mail with a start password. (That works only once on new, fresh instances)

##  Home (Landing Page)
After you are logged into the software, you are redirected to a _landing page_ that is also the **Home** view of the application where you can see cards that allow quick access to overview pages of the application. On this view you can also see a navigation menu that allows you to access other views.

![Capture d’écran 2022-07-24 190214](https://user-images.githubusercontent.com/88513912/180660304-f8b03054-0e45-4b16-b966-30ea4251deb8.png)

* ![Capture d’écran 2022-07-24 023220](https://user-images.githubusercontent.com/88513912/180628584-71b4473c-03d1-4ca5-a9d7-552348e6c5e9.png)
implements the change password functionality. After clicking on it the user is redirected to this view:

![Capture d’écran 2022-07-25 075741](https://user-images.githubusercontent.com/88513912/180717805-efd80593-4d3c-4ad5-8fb1-6503693b48cf.png)

* ![Capture d’écran 2022-07-24 023202](https://user-images.githubusercontent.com/88513912/180628644-bd5b39e0-f28a-4096-95c2-6599630eaac7.png) is used to log the user out.

***

## Overview of Digital Identities
On this view you can have an overview of all the created digital identities and open processes. It is also possible here to perform some actions on the existing digital identities like edit or delete them.

![Capture d’écran 2022-07-25 190503](https://user-images.githubusercontent.com/88513912/180845397-a20c12cb-289e-4a70-98fb-722419a95f2e.png)

* ![Capture d’écran 2022-07-24 192844](https://user-images.githubusercontent.com/88513912/180661045-9214e703-bddc-45cc-80be-5e0e3fdb29eb.png) implements the edit functionality. By clicking on this icon a pop-up opens and allows the user to modify the information concerning the Digital Identity/Connection.
![Capture d’écran 2022-07-25 185818](https://user-images.githubusercontent.com/88513912/180844345-395ff974-a7e7-45f6-8490-17384f71fe6f.png)

* ![Capture d’écran 2022-07-24 192905](https://user-images.githubusercontent.com/88513912/180661172-0c338cf4-c80c-4663-b535-880c24be16d0.png) by clicking on this icon, a pop-up windows opens which displays table showing credentials offered and issued, but also a table showing the proofs requested and received from connections. The credential table has columns that indicate the name of the credential, whether the credential has been issued or created and the time associated with this operation. That for the proof is the same but what is indicated is whether the proof was requested or received by the connection.

  ![image](https://user-images.githubusercontent.com/88513912/180844942-ba691622-5b40-42f1-bac4-b469c8368ef7.png)


* ![Capture d’écran 2022-07-24 192918](https://user-images.githubusercontent.com/88513912/180661248-12aaed19-34fd-4c27-9975-5478a7427fe6.png) uses to delete the Digital Identity/Connection.

   ![Capture d’écran 2022-07-25 185921](https://user-images.githubusercontent.com/88513912/180845699-625dcde6-9d73-4438-89d5-497000fe4006.png)


* The user can make use of the filter to filter the list of Digital identity. He can choose the column of the table on which he would like to filter and use the search bar to add the filters.
![Capture d’écran 2022-07-25 190220](https://user-images.githubusercontent.com/88513912/180845549-46d4b8e4-74d3-4a94-aa6f-709343674d4f.png)


***

## Create new Digital Identity
To create a new digital identity the user just have to fill in the different fields on the Create New Identity view with the valid information. The required informations are name, surname and email of the employee whose digital information is to be created. This information gets stored and will be used later for identity verification.

![Capture d’écran 2022-07-24 190410](https://user-images.githubusercontent.com/88513912/180660352-40fcb2fb-d3f1-4876-9c70-4cb59c9725ea.png)
During the creation of a Digital Identity/Connection the user can specify if the Digital Identity/Connection created is that of an HR employee by clicking in the checkbox next to HR employee on the view and in this case the employee who has this Digital Identity will receive by email in addition to a qrcode, a password which will allow him to use the DIdentity software as an HR employe and to be able to manage the Digital identities.
***

##  Overview of Schemas
This view shows all the schemas with their version and status that have already been created.

![Capture d’écran 2022-07-24 190515](https://user-images.githubusercontent.com/88513912/180660378-aaeda358-ec8f-45b5-80e5-aa5bf39014e9.png)
* To get more detail about a schema the user can click on ![Capture d’écran 2022-07-24 200138](https://user-images.githubusercontent.com/88513912/180662075-12faa8dd-9247-4eab-833b-ba87dc0ad9a7.png).

  ![image](https://user-images.githubusercontent.com/88513912/180851626-825555bf-abf9-437d-9551-f12f3a2c4dbc.png)

* It is also possible to filter the list of schema.

***

## Create new Schema
The _addition of schema_ is possible thanks to the **create schema** view. To create a schema the user must fill in the following information: the name of the schema, the version and the image associated with this schema (_unfortunately this is not yet supported_), but there is also the possibility to add attributes while choosing their type among the existing types such as _String_, _number_, _date_ and _email_.

![Capture d’écran 2022-07-24 190437](https://user-images.githubusercontent.com/88513912/180660393-e5217d09-4c87-4925-ac02-766164e6ef09.png)
***

##  Overview of Credential Definition
This view shows all the Credential Definition that have already been created and are stored.
![Capture d’écran 2022-07-24 190618](https://user-images.githubusercontent.com/88513912/180660504-01b615ce-7a2e-44e0-a51b-664fed4c0ea1.png)
* On this view the user can send a credential to a digital identity by clicking on the "**Send to DI**" button and choosing the digital identity to which he would like to send a credential and by filling in the attributes requested.

  ![image](https://user-images.githubusercontent.com/88513912/180852771-af09fca4-b425-4472-a235-1ba255ce9bad.png)

* The user can also thanks to this view by clicking on this icon ![Capture d’écran 2022-07-24 192905](https://user-images.githubusercontent.com/88513912/180662648-6aa86056-d5c5-41cd-b086-f30d5b82bc55.png) have a detailed overview of all the digital identities to which the credential has been sent and also the activities that have been carried out.
  
  ![image](https://user-images.githubusercontent.com/88513912/180852544-18fa5df3-d6c6-4fdb-8d93-52bfddf1eb5f.png)


* Filtering is also possible on this list of credential definition.
***

## Create new Credential Definition
To create a credential definition the user can use the create credential definition button on the credential definition overview page or simply use the navigation bar.

![Capture d’écran 2022-07-25 184920](https://user-images.githubusercontent.com/88513912/180853082-bc44f720-e388-46b0-b982-0214c1bc0964.png)
The user must enter a name for the credential definition to be created, optionally enter a comment, specify whether the credential definition is revocable using the checkbox (_unfortunately it is not supported by lissi yet_) and finally associate a schema with the new credential definition.
***

##  Overview of Proof Template
This view presents all the proof templates that have already been created and stored.

![Capture d’écran 2022-07-24 190812](https://user-images.githubusercontent.com/88513912/180660524-40f30d0f-ffd5-47ed-bda5-d9fdf794401c.png)
* On this view the user can send a proof to a digital identity by clicking on the "**Send to DI**" button and choosing the digital identity to which he would like to send a proof.

  ![image](https://user-images.githubusercontent.com/88513912/180853661-fac19e78-36ee-4991-85e6-4d9df9743d74.png)


* The user can also thanks to this view by clicking on this icon ![Capture d’écran 2022-07-24 192905](https://user-images.githubusercontent.com/88513912/180662648-6aa86056-d5c5-41cd-b086-f30d5b82bc55.png) have a detailed overview of all the digital identities to which the proof has been sent and also the activities that have been carried out.

  ![image](https://user-images.githubusercontent.com/88513912/180853903-aea5349b-1267-4ec5-bdd7-aace31271264.png)


* Filtering is also possible on this list of proof template.
***

## Create new Proof Template

This page allows the user to create a new proof template. To create a new proof template the user must follow 4 steps.

![Capture d’écran 2022-07-24 190738](https://user-images.githubusercontent.com/88513912/180660528-4bd77ca2-0df0-4bf0-a315-69ddc5f91cd7.png)

* For the first step the HE employee should enter the name and the version of the proof template that he would like to create. If the formats of the different fields are respected the button "**Next**" will be activated and by clicking on it we will be directed to the next step (Select Cred. Defs).

  ![image](https://user-images.githubusercontent.com/88513912/180854393-1d244387-df80-489c-8c8d-b5d7ed3aa1b5.png)


* Being in the second step it is possible to return to the previous step by clicking on **Back**. In step two it is possible to select the credential definitions needed for the creation of the proof template. If no credential definition is selected, the HE employee cannot go to the next step but if at least one credential definition is selected he can continue the creation process.

  ![image](https://user-images.githubusercontent.com/88513912/180854616-02f25f8a-74ee-45b9-94a2-5e84e1da4912.png)


* The third allows the user to specify the action to be automated. It is only possible here to specify to automatically issue the credential and this will only be done when the proof request has been answered in the lissi wallet application when the created proof will be in use. To use this option you must have selected in the previous step just a credential definition. unfortunately this option is not yet possible for several credential definitions. When the automatic issuance feature is activated, there is an additional step which is added and which consists in configuring the credential which will be automatically issued each time the proof is presented. This process has a parameter called the timeout which is defined by default at 1 minute but which can be modified by the HR employee and when this time has elapsed the automation process is stopped.
  ![image](https://user-images.githubusercontent.com/88513912/180854770-f428f1d0-9f68-4c52-b925-054966ce4af1.png)

  
  ![image](https://user-images.githubusercontent.com/88513912/180855290-36793b07-afa4-4c0d-80f0-8d66c49b50c2.png)

* At the last step we have a general overview of all the data that have been entered for the creation of the proof, in addition to this the user has the possibility of adding selft-attested attributes and click on the **Create Proof Template** button to complete the creation process.

  ![image](https://user-images.githubusercontent.com/88513912/180855434-767b4b3c-2bb1-4481-a02e-4c8472daceee.png)

***
