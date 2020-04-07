# User Requirements

> _Requirements are descriptions of the services that a software system must provide and the constraints under which it must operate. Requirements can range from high-level abstract statements of services or system constraints to detailed mathematical functional specifications._

(From http://www.inf.ed.ac.uk/teaching/courses/cs2/LectureNotes/CS2Ah/SoftEng/se02.pdf)


This document lists the end-user requirements as well as individual system requirements to drive the software specification going forward.

> _User requirements are defined using natural language, tables and diagrams._

## Actors
![](https://www.dropbox.com/s/u56dla5jt8almjh/Actors.PNG?raw=1)

## User Journeys
### Planner - setting up the project
![](https://www.dropbox.com/s/qi7ulgfi0f0ohav/User%20Journey%20-%20Planner%201.PNG?raw=1)

### Planner - managing the project
![](https://www.dropbox.com/s/axzn92kqcr9zewp/User%20Journey%20-%20Planner%202.PNG?raw=1)

### Resident - Navigating the content
![](https://www.dropbox.com/s/gzvqv5nu30146yk/User%20Journey%20-%20Residents.PNG?raw=1)

## User Stories


> _As a **\<role\>**, I want **\<feature\>** so that **\<reason\>**._



### Resident

#### US1.0 - Must have
_As a **Resident**, I want to **see a landing page that tells me how do I go about in contributing** so that I know **how best to contribute towards the consultation**._

#### US1.1 - Must have
_As a **Resident**, I want to **see descriptions about the proposal** so that I can **have a good understand of the context of this project**._

#### US1.2 - Must have
_As a **Resident**, I want to **easily navigate in 3D** so that I can **freely examine the proposed development**._

#### US1.3 - Must have
_As a **Resident**, I want to **mark a location of interest** so that I can **point out my concerns**._

#### US1.4 - Must have
_As a **Resident**, I want to **be able to comment freely** so that I can **write details of my concerns**._

#### US1.5 - Must have
_As a **Resident**, I want to **see comments by others** so that I can **see whether someone else have concerns around the same area**._

#### US1.6 - Must have
_As a **Resident**, I want to **be able to vote up/down another comment** so that I can **show support or disagreement with someone else's view**._

#### US1.7 - Must have
_As a **Resident**, I want to **click on bookmarked locations** so that I **can easily go to a certain landmark**._

### Planner

#### US2.1 - Must have
_As a **Planner**, I want to **show Residents a narrative of the project** so that I can **give them a better understanding of the benefits and reasons behind this proposal before they form an opinion**._

#### US2.2 - Must have
_As a **Planner**, I want to **setup a set of questions for the Residents to answer** so that I can **collect quantiative feedback**._

#### US2.3 - Must have
_As a **Planner**, I want to **display 3D models of the project** so that I can **allow the Residents to visualise the concept better**._

#### US2.4 - Must have
_As a **Planner**, I want to **collect comments from Residents** so that I can **see what additional feedback they may have**._

#### US2.5 - Must have
_As a **Planner**, I want to **let users select a type for their comments (Health, Transport, Well being etc)** so that I can **divide up the comments into different categories**._

#### US2.6 - Must have
_As a **Planner**, I want to **set a project to active or inactive** so that I can **manage access of the Residents to the system**._

#### US2.7 - Must have
_As a **Planner**, I want to **collect email addresses from Residents** so that I can **reach out to them later on**._

#### US2.8 - Must have
_As a **Planner**, I want to **collect post code from Residents** so that I can **filter out responses**._

#### US2.9 - Must have
_As a **Planner**, I want to **moderate comments from Residents** so that I can **remove unsuitable language and spam from the system**._

#### US2.10 - Must have
_As a **Planner**, I want to **export collected data in a raw format** so that I can **make use of them in other software such as Excel**._

#### US2.11 - Must have
_As a **Planner**, I want to **export collected data in a raw format** so that I can **make use of them in other software such as Excel**._

#### US2.12 - Nice to have
_As a **Planner**, I want to **direct Residents to a survey once they have finished their contributions** so that I can **gather further statistics of the demographic**._

### Admin

#### US3.1 
_As an **Admin**, I want to **manage user permissions** so that I can **give access to Planners and/or Developers/Consultants to create their project on PlanBase**._




## Functional Requirements

> _Statements of services that the system should provide, how the system should react to particular inputs and how the system should behave in particular situation._

* Ability to run the portal as a stand-alone application or embedded within other third-party websites 
* Ability to visualise 3D models (project plans) in an interactive application via a web browser
* Ability to comment directly in 3D environment based on predefined set of topics (such as Transport, Environment, Leisure, etc)
* Ability to up or down vote comments already posted by other users
* Ability to follow a predefined narrative.
* Ability to visualise the interface in immersive VR environment Mission Room
* Ability to use the application as stand-alone portal or embedded within other websites
* Ability to connect to the system via a REST API
* Ability to process and analyse data via PowerBI 
* Ability to present City-scale view, Area-view and Street-level view in 3D
* Ability to visualise changes in 3D models via 3D Diff
* Ability to collect email and postcode information from residents
* Ability to collect optional demographic information from residents such as gender, ethnicity, employment status, etc.

## Non-functional Requirements

> _Constraints on the services or functions offered by the system such as timing constraints, constraints on the development process, standards, etc._

* Compliance with Gov Service Standard incl. testing for visually impaired users
* Score A on the System Usability Scale questionnaire
* Released under open source licence AGPL v3
* Ability to support 1,000 concurrent users at any given time



## Domain Requirements

> _Requirements that come from the application domain of the system that reflect the characteristics of that domain_

* Custom portal developed on top of 3drepo.io to display 3D plans and collect comments from the public









### Side Effects
> Results that are not necessarily functional requirements but would be the expected side effects of the project implementation.

# Software Specification

> _A detailed software description which can serve as a basis for a design or implementation._

# Test Cases Specification 


