[Official Word Document](https://github.com/Bathlamos/RTDC/blob/master/wiki/doc/iteration1/RTDC%20-%20Iteration%201.docx?raw=true)

## Additions / Modifications

* Problem statement
* Development process: SCRUM
* Explain how you plan to evaluate your work: metrics, procedures
* **Objectives:** Describe RTDC
* **System:** Actors are Nurse and Unit Manager.
* **System:** Add "Create account" use case for Unit Manager.
* **System:** Describe scenarios also (not just use case diagram)
* **System:** Add activity diagram
* Describe Asterisk
* Describe Publish & Subscribe mechanism
* Add QA objectives _(Keep in mind What's in scope vs out of scope)_
 * Functionality (High-level)
 * Performance (normal, stress)
 * Scalability
 * Availability
 * Security
* **Architecture:** 1 database _(important!)_
* **Impact Assessment:** SITE will be responsible for the hardware
* **Impact Assessment:** No distribution yet (iOS paragraph)
* **Project Plan:** Phase 1 only
* **Project Plan:** Gantt chart
* **Project Plan:** Milestones vs Deliverables
* **Project Plan:** Themes for each Sprint

## Comments

* Difference between project plan (milestone) and deliverables
* Read SCRUM
* Read papers on RTDC!!!
* Read PHIPA
* Just 1 Phase - No integration with Hospital Management System
* Focus on learning S/W Development process
* Review Project Plan to better fit the scrum approach?
* _**Use Eclipse for server component**_

## Prof. Peyton Comments:

**Objectives** 

OK .. but sound more like requirements for the system (what) from the customer perspective.
I want to know WHY the customer thinks having your team work on the problem is a good idea.
And I want to know WHY you want to do the project.
e.g. Does the customer lack human resources and/or money to get it done professionally?  Is the customer expecting you to deliver production code or a pilot or a proof of concept?
E.g. are you motivated by the thought of patients flowing better .. or is there cool technology you are interested in ... or what?


Finally, your criteria for success are either very ambitious or not clearly stated.  I suggest you either scale back the list of what the system will allow users to do to focus in on delivering something into the hospital .. or scale back the commitment to get it into the hands of users.  Might I suggest this slight but significant rewording (as an example of what I mean you need to think about ... please do discuss with your customer and come up with your own more specific wording that you all agree to):
"The project shall be deemed successful it it demonstrates that a hospital should be able to use it to help assess capacity, estimate demand, build and deploy plans, and evaluate plan execution for one or more patient flows within a hospital."  i.e. you are going to build a prototype or proof of concept and have a hospital try it out in a limited controlled fashion to see if it is viable.  

**System**

I just want to see a simple overview use case diagram that defines the context.  By all means do a full detailed diagram for yourselves... But I do not want to see inherits or extends.  Please have a one sentence definition of each use case and actor.  If your one sentence description mentions that employees can be contacted individually or in groups by message, voice or videa .. then you do not need use case bubbles on  the diagram from Contact Group, Message, Voice Call etc or similarly Create, Assign, or Clear.  Dont clutter up the diagram with details at this point.   And the arrow between Manager and Employee inhibits an understanding of the difference between the roles rather than clarifying things (in my opinion :-)

Once that is done .. I am left to wonder:
What is a task?  What is a unit?  What is a capacity?
And should it be manage Action Plans rather than Manage Tasks?
And the system does not align with your objectives ...  I dont see how you are assessing, estimating or evaluating...  You seem to simply to be setting/creating and completing/clearing.  I think you are missing some functionality ... or were too ambitious in your objectives
What does it mean to clear a task?

Finally .. is this a completely standalone system?  Fine if it is.  But I think you have at least one "system" actor .. a database.

Screen shots ... were excellent!
I think I see another use case:  notify user?
Actually maybe your 4 tabs correspond to 4 use cases for employee?
And is it really as generic as employee?  I am guessing it is nurses that are using this?
What are the tabs for Manager?  I am ok if you do not mock them up in the user interface ... I mention it as feedback on your use case diagram.

I assume that DC means discharge.
Note that rooms typically have more than one bed and more than one patient.

**Architecture**

Excellent detailed diagram!
You need to give me just a sentence or two explanation of why you are using asterisk and how.  Especially since you show it connecting to the client separately.  Does this mean you have two clients running on your device (which is fine)?  does this mean you are not using it in the Web Browser... or it has REST interface as well as SIP (otherwise I would expect the Java server to be connecting to Asterisk.
Are you talking REST/JSON over HTTP or SOAP?
Why have a Browser application ... if you have a native android and iOS?


Finally, your application seems very structured.  I do not understand why you would use Couchbase ... mysql would seem more appropriate ... especially when its already used for communications.  Having a single database would be more useful for integrated reports.  


**Risk Assessment**

Cross Platform Support - Why go cross platform?  Deliver one and worry about the others later.  If you really need all three .. then why not go browser ... and generate the app using Cordova.  I also do not understand why it needs to run on a variety of screen sizes ... eventually maybe .. but not for this project.  Most hospitals standardize ... especially for nurses.  Anyways:  if you insist on going multi-device, multi-screen size, multi-os/browser version.  I will require you to explicitly list all devices, screen sizes, oses, browsers and operating systems that you will explicitly test and certify your application on.  (and ask you if this is a software development project or a software testing project...)


Network Operations - very ambitious ... I do not understand why your application, as described needs to be accessible from everywhere in the hospital.  Why add synching to your problems?


Ease of Use - yes that is all true ... otherwise there is the risk that users will not use it or reject it or it interfere with their work and cause unintentional side effects ... unintentional side effects in a hospital means patient safety and health could be compromised.  Very serious issue and an important risk to be managed throughout.


Communication Framework Integration - I do not understand the risk here. Unless you are saying this is new technology you have never used before .. and you will need to learn how to use it ... and will likely meet unexpected issues .. Very True!


Deployment Challenges
Define "outside"  I assume you mean that the application needs to be accessible on a server accessible from within the hospital .. and that you will have to go through hospital IT security etc. in order to get permission to do so.


Mobile App installation:  Prof. Lethbridge has developer licenses that you can use for uOttawa projects.  Contact him.


Integration with Existing Systems!!!!
This is important .. and not identified in your architecture diagram or Use case map!!!



**Impact Assessment**

A clearer discussion of responsibilities and liabilities between you and the customer needs to be defined.  I suggest you deliver the code to the customer "as-is" and have them bear responsibility for liabilities associated not only with health information but also patient safety.


Financial Impact
What resources (Financial and human) will the customer need to maintain and run the system when it is completed and deployed ... without you .. versus ... with you.  Estimate on an ongoing annual or monthly basis.


What is the expected ROI on the system?  How much money could hospitals save?  (just a rough estimate .. e.g if your system resulted in only a 1% improvement in bed allocation .. how much money does the hospital save)


**Project Plan**

Business Analyst is a very very important role this semester.
You must put a name there other than Philippe.
I put no restriction on how much work Philippe does for you, nor on how much interaction he has with the customer.  But someone who is going to receive a grade for the project this semester .. must have their name their as taking responsibility.  (I am fine if you put two names like you did for Server Component Developers).


It is a big conflict of interest for Oliver to be test manager and lead developer ...
You have three clients and two servers and two databases ... so arguably you need to identify 7 lead developers (it is not a conflict for someone to be lead developer on more than one component.

Good Plan across iterations.

-----

Iteration 0 consists of a first draft of the project definition, as described below. 

# Project Definition Template

Fill in the following sections, answering the questions as best you can. It is not expected that you will have definitive answers to all questions at this point. Certainly they will not be detailed answers. Please do not exceed the guidelines on how much should be written for each section. Your proposal should be about two pages in length, no more than three.

## Title

Provide a short name that will be used to identify and refer to your project and your team.

## Team Members

For each member of your team, list their full name, student number, and email address.

## Customer (1 paragraph):

What person or organization wants the system built. What "business" are they in?

Identify a single person who will be filling out and signing your customer evaluation form. Include a phone number or email address where they can be reached and provide a brief justification of why they are suitable for this role.

## Objectives (1 paragraph):

Why is this project important or useful to your customer? What benefits will result?

What are the key criteria the project must meet to be considered a success for the customer and for the team?

This is the most critical aspect of your project to grasp right now ... and it is something you should keep in mind every time you face a critical decision or issue as you go through your project. In a single paragraph you are defining the guiding vision for what you want to achieve and how you want to work together as a team and with your customer. In addition to the paragraph, you may decide to create either a Project Charter or a Project Mission statement (but it is not required). If you do, and you would like me to review it, you can attach it as an appendix.

## System (2-3 paragraphs, use case model diagram, storyboard or system mockup example)

Draw a simple use case diagram that identifies the key actors which will interact with the system and identifies the main functionality the system will provide. Keep it simple, you will undoubtedly update and go into more detail later on in your analysis report.

Illustrate what it will be like to interact with the system, by mocking up a storyboard or sequence of user interface screen shots for one or two key scenarios. What will the system do? (Illustrate with an example or two). Again, keep it simple, but make sure it reflects what the customer thinks is the essence of the system.

Write a paragraph or two of documentation so that the use case diagram and mockup are understandable.

## Architecture Description (1 paragraph, and a deployment diagram)

What type of system will this be (client-server, device driver, web server...)? What are the key components of the system and how will they be deployed? Illustrate with a deployment diagram that shows what processes and/or components will run on what machines and how they will be connected. Keep it simple, you will go into much more detail later on in your design report, but make sure it reflects what the customer thinks is the essence of the system.

## Risk Assessment (3 short paragraphs)

The items you identify here should be listed and tracked in your project status reports.

What engineering challenges will need to be solved , addressed, or managed in building the system?

What organizational challenges, in terms of your group and working environment will need to be solved, addressed, or managed in order to build the system?

What deployment challenges will need to be solved, addressed, or managed in order to demonstrate progress and deploy the system to your customer?

## Impact Assessment (3 short paragraphs)

The items you identify here show that you have taken into account the potential impact of the system you are building in a manner that would be expected of someone who has been licensed as a professional engineer (P. Eng.).  As graduates of a certified software engineering program you will be eligible to apply for the P. Eng. designation (see http://www.peo.on.ca for details). Consider each of the following and identify what is relevant to your project briefly (you will go into much more detail in your final report).

Legal Issues – Are there any applicable laws or legislation that will be relevant to the use and/or the construction of the system you are building? 

Standards – What technical standards are relevant to the software system you will build?  These could be government standards, industry standards, or even just conventions that are followed in the market for your system.  Be sure to clearly identify what type of standard you are talking about and who is the relevant authority for the standard.

Liability Issues – What is the potential for liability either to yourself or your customer or users of the system, if it is misused or has flaws?

Societal Issues – What is the potential for this system to be beneficial or detrimental to society as a whole? 

User Community – What impact will this system have on the intended user community? 

Financial Impact – What are the financial costs of deploying and supporting the system for yourself, the customer, users, and society as a whole?

## Project Plan (7 short paragraphs. One for roles, one each for the six iteration definitions.)

Assign each team member a primary role or responsibility from the following list. Each role below can be assigned to only one person (you may have several lead developers, each responsible for a different component). However, a single person may be responsible for more than one role. All roles must be assigned.

* **Project Manager** : Manages project plan, risks, and assignment of tasks to individuals. Primary contact with instructor.

* **Business Analyst** : Manages customer environment, requirements, and traceability. Primary contact with customer.

* **Test Manager** : Manages test plan, test environment, and overall quality assurance, defect tracking and release stabilization.

* **Build Manager** : Manages configuration management, system and developer builds, automated build and test , installation script.

* **Architect** : Manages system architecture, component interfaces, key mechanisms, coding guidelines and technology choices.

* **Lead Developer for Component X** : Manages design choices, algorithms, implementation details for a particular component.

Briefly in a sentence or two identify the expected state of your project at each milestone in terms of:

* What development or deployment environment will be set up.
* What aspects of your system can be demonstrated or tested.
* Who has responsibility for deliverables associated with the milestone.