Iteration 0 consists of a first draft of the project definition, as described below. 

# Project Definition Template

Fill in the following sections, answering the questions as best you can. It is not expected that you will have definitive answers to all questions at this point. Certainly they will not be detailed answers. Please do not exceed the guidelines on how much should be written for each section. Your proposal should be about two pages in length, no more than three.

## Title

>Provide a short name that will be used to identify and refer to your project and your team.

RTDC Project.

## Team Members

>For each member of your team, list their full name, student number, and email address.

* Philippe Legault - 6376254 - plega060@uottawa.ca
* Nicolas Ménard - 6357275 - nmena080@uottawa.ca
* Olivier Clermont - 6445938 - ocler043@uottawa.ca
* Jonathan Ermel - 6408238 - jerme043@uottawa.ca
* Mathieu Fortin-Boulay - 6571541 - mfort059@uottawa.ca

## Customer (1 paragraph):

>What person or organization wants the system built. What "business" are they in?

>Identify a single person who will be filling out and signing your customer evaluation form. Include a phone number or email address where they can be reached and provide a brief justification of why they are suitable for this role.

The system will be developed for the Queensway Carleton Hospital. Being in the healthcare business, it is their mission to provide excellent care and support to every patient. All this must be done in a timely fashion in order to encourage quick recoveries all while cutting down on operation costs. 

Throughout the project, we will be interacting with Mr. Alain Mouttham (amouttham@rogers.com), an employee of the Queensway Carleton Hospital. Mr. Mouttham holds a Master’s in Computer Science, and is co-founder of startups imGenie and FirstHand Technologies. He also co-authored several healthcare studies, and is now focusing on improving Patient Flow Management. His knowledge of the healthcare system, as well as his technical and management skills makes Mr. Mouttham more than qualified to fill the role of the customer. 

## Objectives (1 paragraph):

>Why is this project important or useful to your customer? What benefits will result?

>What are the key criteria the project must meet to be considered a success for the customer and for the team?

>This is the most critical aspect of your project to grasp right now ... and it is something you should keep in mind every time you face a critical decision or issue as you go through your project. In a single paragraph you are defining the guiding vision for what you want to achieve and how you want to work together as a team and with your customer. In addition to the paragraph, you may decide to create either a Project Charter or a Project Mission statement (but it is not required). If you do, and you would like me to review it, you can attach it as an appendix.

Bed overflow is an increasing problem in hospitals across Canada.  However, studies suggest that patient flow can be improved by assessing capacity and demand in real-time. Therefore, our team has been given the task of developing a cross-platform tool that helps hospital staff implement the Real-Time Demand Capacity (RTDC) method. The application will help staff monitor bed availability and execute plans to free up beds. In addition to presenting real-time information concerning demand and capacity, the tool will provide unified communications. Once integrated with their system, the Queensway Carleton Hospital will be able to judge the efficiency of the RTDC method. The project shall be deemed successful if it allows users to assess capacity, estimate demand, build and implement plans, evaluate plan execution, and communicate between each other.

## System (2-3 paragraphs, use case model diagram, storyboard or system mockup example)

> Draw a simple use case diagram that identifies the key actors which will interact with the system and identifies the main functionality the system will provide. Keep it simple, you will undoubtedly update and go into more detail later on in your analysis report.

> Illustrate what it will be like to interact with the system, by mocking up a storyboard or sequence of user interface screen shots for one or two key scenarios. What will the system do? (Illustrate with an example or two). Again, keep it simple, but make sure it reflects what the customer thinks is the essence of the system.

> Write a paragraph or two of documentation so that the use case diagram and mockup are understandable.

There are two main actors in the application. The first is a manager who is responsible for overseeing the capacity and demand of each hospital unit. It is the user that creates action plans, each of which contains a set tasks to execute in order for patients to be discharged. 

The second actor is an employee. Employees work toward completing tasks which were assigned to them or their group by a manager. An employee may require the assistance of another employee in order to complete his/her task. Therefore, the application will provide employees with a method of communicating between each other via messages, voice calls and video calls. 

## Architecture Description (1 paragraph, and a deployment diagram)

What type of system will this be (client-server, device driver, web server...)? What are the key components of the system and how will they be deployed? Illustrate with a deployment diagram that shows what processes and/or components will run on what machines and how they will be connected. Keep it simple, you will go into much more detail later on in your design report, but make sure it reflects what the customer thinks is the essence of the system.

## Risk Assessment (3 short paragraphs)

> The items you identify here should be listed and tracked in your project status reports.

> What engineering challenges will need to be solved , addressed, or managed in building the system?

> What organizational challenges, in terms of your group and working environment will need to be solved, addressed, or managed in order to build the system?

> What deployment challenges will need to be solved, addressed, or managed in order to demonstrate progress and deploy the system to your customer?

_**Engineering Challenges**_

Multiple engineering challenges will need be solved throughout the development of the RTDC project:
* **Cross-platform Support:** Developing a web interface and native apps for Android and iOS implies the use a variety of languages. It also extends the number of software versions to test against.  Finally, the interface of the application will need to be adapted for touch input on a variety of screen sizes.
* **Network Operations:** There is no guarantee that the hospital network will be accessible from all rooms in the building. Therefore, connection lost needs to be taken into account. On the other hand, conflicting changes will need to be resolved when synching data with the database. 
* **Ease of Use & Sturdiness:** The interface needs to be easy to use for users with no technical background. Furthermore, the application will need to be responsive, especially for network operations. Lastly, exceptions will have to be handled gracefully as the application should always be accessible.
* **Communication Framework Integration:** Taking advantage of Asterisk will require libraries which can communicate and exchange data with the framework. 

_**Organizational Challenges**_

Undertaking a project of this size presents two major organizational challenges, as described below:
* Schedule Management: The customer, Prof. Peyton, and team members all have different availability. Thus, meetings and on-site visits to the Queensway Carleton Hospital will have to be well planned to take efficient use of everyone’s time. 
* Centralization of Information: Information pertinent to the project is spread out to a variety of sources such as websites, emails, text messages, etc. Presentations, documents, code and all other information should be accessible in one place. 

_**Deployment Challenges**_

Demonstrating the progress of the application to the customer presents a few challenges:
* **Hosting:** The web interface of the application will need to be hosted on a server accessible from the outside. Asterisk will also require hosting for the communications feature to work.
* **Mobile App Installation:** While Android offers a variety of options for distributing apps for free, iOS requires a paid license. For private distribution (outside the App Store), an Enterprise developer license is necessary.  However, project files can be packaged and shared for demonstration using a Mac and the iOS Simulator (free of charge). 
* **Integration with Existing System:** The RTDC project is a component of bigger platform known as the Next-generation Patient Flow Management System. Integration with the existing platform may prove difficult. However, it opens the possibility of adding new features such as automatic data input.

## Impact Assessment (3 short paragraphs)

> The items you identify here show that you have taken into account the potential impact of the system you are building in a manner that would be expected of someone who has been licensed as a professional engineer (P. Eng.).  As graduates of a certified software engineering program you will be eligible to apply for the P. Eng. designation (see http://www.peo.on.ca for details). Consider each of the following and identify what is relevant to your project briefly (you will go into much more detail in your final report).

> Legal Issues – Are there any applicable laws or legislation that will be relevant to the use and/or the construction of the system you are building? 

> Standards – What technical standards are relevant to the software system you will build?  These could be government standards, industry standards, or even just conventions that are followed in the market for your system.  Be sure to clearly identify what type of standard you are talking about and who is the relevant authority for the standard.

> Liability Issues – What is the potential for liability either to yourself or your customer or users of the system, if it is misused or has flaws?

> Societal Issues – What is the potential for this system to be beneficial or detrimental to society as a whole? 

> User Community – What impact will this system have on the intended user community? 

> Financial Impact – What are the financial costs of deploying and supporting the system for yourself, the customer, users, and society as a whole?

_**Legal Issues**_

The use of the application falls under Ontario’s Personal Health Information Protection Act of 2004 (PHIPA). In short, the collection of personal information requires consent and shall be limited to the strict minimum necessary. Furthermore, security safeguards need to be put in place to protect the information. 

While the RTDC tool facilitates the execution of tasks towards a patient’s discharge, a discharge order is still required as per regulation 965, section 16 of Ontario’s Public Hospitals Act of 1990 (PHA).

The RTDC project source code will be the intellectual property of the student team listed in the Project Title & Team section of this document. The students retain the right to reuse any code as they please, and continue the development of the application once collaboration with the customer is over. Nevertheless, the customer will have access to the code to continue developing the system for production use. The customer may share the code with partners OpenFace / HealthNow for that purpose.

_**Liability Issues**_

Offences to the Personal Health Information Protection Act can result in fines of up to $50,000 for a convicted individual, or $250,000 for corporations. Similarly, offences to the Public Hospitals Act can result in fines between $50 and $1,000 for a convicted individual.

_**Societal Issues**_

The RTDC project has the potential to be very beneficial to society as it may help hospitals increase bed availability. Consequently, hospitals could see reduced wait times, and patients will have a lower risks of health complications while waiting to be discharged. 

_**User Community**_

The intended user community, the hospital staff, may see an increase in productivity and efficiency in their work. 

_**Financial Impact**_

The design and development of the RTDC project will be done free of charge before the end of 2015. Afterwards, support, maintenance and updates through the RTDC team may be done at a fee (to be negotiated).
The customer or its partners OpenFace / HealthNow are responsible for providing the hardware on which the application will be deployed. This includes servers capable of running Asterisk and the RTDC application, as well as tablets. They are also responsible for the cost of an iOS Developer membership.

As previously mentioned, deployment to iOS devices requires a paid membership to the iOS Developer Program. A personal subscription for distribution through Apple’s App Store can be obtained for $99/year. However, private distribution requires an iOS Developer Enterprise subscription, available for $299/year.

## Project Plan (7 short paragraphs. One for roles, one each for the six iteration definitions.)

> Assign each team member a primary role or responsibility from the following list. Each role below can be assigned to only one person (you may have several lead developers, each responsible for a different component). However, a single person may be responsible for more than one role. All roles must be assigned.

> * **Project Manager** : Manages project plan, risks, and assignment of tasks to individuals. Primary contact with instructor.

> * **Business Analyst** : Manages customer environment, requirements, and traceability. Primary contact with customer.

> * **Test Manager** : Manages test plan, test environment, and overall quality assurance, defect tracking and release stabilization.

> * **Build Manager** : Manages configuration management, system and developer builds, automated build and test , installation script.

> * **Architect** : Manages system architecture, component interfaces, key mechanisms, coding guidelines and technology choices.

> * **Lead Developer for Component X** : Manages design choices, algorithms, implementation details for a particular component.

> Briefly in a sentence or two identify the expected state of your project at each milestone in terms of:

> * What development or deployment environment will be set up.
> * What aspects of your system can be demonstrated or tested.
> * Who has responsibility for deliverables associated with the milestone.

The project roles have been distributed as follow:

* **Project Manager**: Nicolas Ménard
* **Business Analyst**: Philippe Legault
* **Test Manager**: Olivier Clermont
* **Build Manager**: Jonathan Ermel
* **Architect**: Mathieu Fortin-Boulay
* **Lead Developer for Client Component**: Olivier Clermont
 * **Client Application Developer**: Nicolas Ménard
* **Lead Developer for Server Component**: Mathieu Fortin-Boulay
 * **Server Component Developers**: Philippe Legault, Jonathan Ermel

The project will take place over a period of 8 months. In the first phase (winter semester), the goal will be to develop the application itself. In second phase (fall semester), the application will be integrated with the Next-Generation Patient Flow Management System and the collection of data will be automated. The project manager will oversee the progress of the project and write the various project status reports. Here is a detailed overview of the progress planned for each iteration:

_**Iteration 1 - Project Definition**_

The project definition is established, and the foundation for the project has been laid. In other words, Asterisk has been installed on a server, the basic code files have been created and the cross-compiling system has been configured. Moreover, the development of the web client and one tablet client has begun. The project manager is responsible for the project definition document.

_**Iteration 2 - Requirements Analysis**_

The interface of two platforms (Web & Android) is complete and mostly functional. Server components behind the functionality of the interface have been implemented. The integration of Asterisk has begun and is well-off. The business analyst is responsible for the analysis report.

_**Iteration 3 - Demo & Quality Assurance Plan**_

The interface of the remaining tablet client has been implemented. The notification feature has been added to the application and Asterisk is fully integrated into the system. A demonstration is made to the client. The build manager is responsible for the quality assurance presentation.

_**Iteration 4 - Alpha & Architecture Design Report**_

Server component fully supports the Clinical Operations Object Model. The application is integrated into the Next-Generation Patient Flow Management System. The architect is responsible for the design report.

_**Iteration 5 - Beta & Quality Assurance Report**_

The project is almost complete and automatic data input is implemented. This includes the capacity data from the Capacity Management Decision Support System and the demand data from the Demand Management Decision Support System. The test manager is responsible for the quality assurance presentation.

_**Iteration 6 - Deployed & Final Report**_

The project is complete. The application has been packaged and deployed to the customer. The project manager is responsible for the final report.