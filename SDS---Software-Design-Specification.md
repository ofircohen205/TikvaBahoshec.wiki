# SDS - Software Design Specification

***

## 1. Main Product Features & Use Cases

***
### Introduction Document Goals
According to the use cases we described on the Use Case page before, we'll build a guideline scheme for our project.

This Document will describe the system architecture.

The goal of design page are:

* Preparation for the realization of our software.
* Help us to split the tasks of the implementation between team members.
* Checking correctness of software design.
* Save coding cumbersome
* Realizing preparation clearly code
* Focus on the developments we should think about in advance, before we start coding.

### Use Cases
| | Use Case | Description |
| - | -------- | ----------- |
| 1 | Chatting | This use case (chatting) is the conversation between the client (a victim) and the support rep or admin. |
| 2 | Login | This use case describes how the admin logs into the website. |
| 3 | View Profile | View profile describes what the actor can do in his profile. |
| 4 | Web Entrance | This use case describes the option to get in the website. |
| 5 | Chat Entrance | This use case describes the option to get in the chat of the website. |
| 6 | Tell your story | This use case describes the option to get the "Information about the association" page. |
| 7 | Information about the association and the phenomenon | This use case describes how does a client can share hers/his story with other people through the website. |

***

## 2. Architecture Diagrams

![](https://i.imgur.com/pM7Oumm.jpg)

***

## 3. Class/Object Diagrams

![](https://i.imgur.com/yxpbfnQ.jpg)

***

## 4. Persistence

All the data will be saved on Firebase Database. Data store structure:
* /ChatRooms/ will store the SupportRep ID, ChatRoomID and a collection of the messages.
* /SupportReps/ will store the SupportRep ID of all SupportRep.
* /Calender/ will store the calender that will be presented in the events page to let the admin modify them.
* /Stories/ will store the stories that will be presented in the stories page to let the admin modify them.

All the files will be saved on Firebase Storage. Files store structure:
* /assets/picutres will store the pictures that will be presented in the home page to let the admin modify them.

Firebase Auth will store any connection between a user and a possible nickname for it.

***

## 5. Risk Management

***

| Sort by priority | Description of risk | Owner | Possible Impact | (%) Prob | Impact (L,M,H,VH) | Risk Code | Mitigation Plan / Contingency Plan |
| ---------------- | ------------------- | ----- | --------------- | -------- | ----------------- | --------- | --------------------------------- |
| 1 |  All the programmers are not familiar with the framework | All Programmers | Before working, all the developers will have to learn the framework which will be used. That may take some time and will cause a delay with some tasks | 90% | VH | ![](https://cdn11.bigcommerce.com/s-hfhomm5/images/stencil/1280x1280/products/180/451/Solid_Red_Sized__25214.1507754519.jpg?c=2&imbypass=on) | All programmers will learn the framework by themselves and use the framework`s documentation |
| 2 |  The client will want to add some features during the code writing | Saar Weitzman (PO) | Depending on the number of requests and their complexity - reasonable requests should not create a problem, and complicated requests may create a tight schedule and may cause a delay  | 80% | M | ![](https://vignette.wikia.nocookie.net/symbolism/images/4/43/Orange.png/revision/latest?cb=20140818120046) | Before starting the project we will ask you for all the features that the customer is interested in. |
| 3 | Disproportional requirements | All Programmers | Can cause delays,  slow and inefficient work, and frustration among developers | 60% | H | ![](https://vignette.wikia.nocookie.net/symbolism/images/4/43/Orange.png/revision/latest?cb=20140818120046) | Consider client's requierments and if needed decline. |
| 4 | The programmers have other comitments as jobs, studies etc   | All Programmers | Can cause delays,  slow and inefficient work, and frustration among developers | 55% | M | ![](https://stoffe.kawaiifabric.com/images/product_images/large_img/solid-yellow-fabric-Robert-Kaufman-USA-Citrus-179483-1.JPG) | time management, use gant charts and other methods to manage time  |
| 5 | Low performance - server dealing with lots of requests | All Programmers | Can cause bad user expiriance | 50% | H | ![](https://stoffe.kawaiifabric.com/images/product_images/large_img/solid-yellow-fabric-Robert-Kaufman-USA-Citrus-179483-1.JPG) | Using firebase service as a stable platform. |
| 6 | The project's team will not be able to create communication between the website and the database | All Programmers |    Delay or even cancel less important features | 50% | VH | ![](https://vignette.wikia.nocookie.net/symbolism/images/4/43/Orange.png/revision/latest?cb=20140818120046) | Giving maximum attention to solving the problem |
| 7 |  The absence of a worker due to personal reasons | All Programmers | The tasks that will be given to that worker will be stoped for a while. The critical tasks will be transferred to the another programmer. | 30% | M | ![](https://stoffe.kawaiifabric.com/images/product_images/large_img/solid-yellow-fabric-Robert-Kaufman-USA-Citrus-179483-1.JPG) |  Before starting the project, every programmer will report about important events on his schedule that might cause a delay with his work |
| 8 | Unsatisfied Client | All Programmers | None | 20% | M | ![](https://images-na.ssl-images-amazon.com/images/I/41FAM8Tx18L._SX466_.jpg) | Monthly meeting and monitor our progress. |
