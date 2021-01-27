A well defined development process make it possible to improve communication inside and outside the teams, by clarifying what stages must be followed and what are the expected generated artifacts on each stage.

Agile environments demands for simple and easy to follow processes, but still necessary having clear processes so that it is possible to get predictable results in the end of the development cycle and with the desired quality attributes.

This space is aimed to provide the current development process, serving as a guide during the software development lifecycle.

The Development Process is intrinsically connected to the [Secure Software Development Lifecycle](https://github.com/golangspell/architecture/wiki/Secure-Software-Development-Lifecycle), so that is mandatory to apply the concepts contained in both to ensure that the delivered software will be in accordance with the desired functional and non-functional requirements.

The development process is composed by the following phases:
* [Analysis](https://github.com/golangspell/architecture/wiki/Development-Process#analysis) 
* [Grooming](https://github.com/golangspell/architecture/wiki/Development-Process#grooming) 
* [Estimate](https://github.com/golangspell/architecture/wiki/Development-Process#estimate)
* [Project Blueprint](https://github.com/golangspell/architecture/wiki/Development-Process#project-blueprint) 
* [Development](https://github.com/golangspell/architecture/wiki/Development-Process#development) - [DevOps](https://github.com/golangspell/architecture/wiki/Development-Process#devops) - [Q.A.](https://github.com/golangspell/architecture/wiki/Development-Process#qa) 
* [Production](https://github.com/golangspell/architecture/wiki/Development-Process#production)

In the next picture can be observed the development process phases with the respective connections and responsible specialists.

![Development Process](https://github.com/golangspell/architecture/blob/master/img/DevelopmentProcess.png?raw=true)

# Sprints Timeline
In the next picture can be observed how the planning phases are distributed in the Sprints timeline.

![Sprint Timeline](https://github.com/golangspell/architecture/blob/master/img/SprintTimeline.png?raw=true)

# Analysis
## Responsible: 
Product Specialists 
## Description:
In this phase, the product specialists analyzes a business demand to define clearly what is the problem that must be solved, who are the main interested actors (demanding the new
solution), how the feature would work (high level business rules) and why the solution delivers real value to the business.
## When: 
The time limit to finish the Analysis is the middle of the former Sprint, so that there will be enough time to finish the Grooming before the Sprint starts.
## Output:
The desired output artifacts of this phase are:
* Macro description of the business need that motivated the solution;
* User Stories describing what features must be delivered by the provided solution. The
feature meaning here is related to the business need that must be fulfilled, not related to the technical solution. One example of Use Story title could be "Register Customer" (not "Save a Customer in the Database" or something similar). A Use Story must contain what feature must be delivered, to whom, with what purpose, how (specific business rules) and why. The User Stories can be structured like this:
* **As a** user of my e-commerce,
* **I want to** be able to register myself by inputing my personal data, my address and
my financial data,
* **So that** I can receive information about campaigns and I can buy products with one click.
 
**As a** fragment identifies who is the actor interested in the solution.
**I want to** fragment shows what is the feature to deliver and how must be the behavior ("by inputing my personal data, my address and my financial data"). This is the place to put all relevant business rules information.
**So that** fragment is used to make it explicit why the solution delivers value to the business.

# Grooming
## Responsible: 
Product Specialists, Development Specialists, Q.A. Specialists 
## Description:
In this phase, the Product Specialists presents the new business demand to the Development and Q.A. specialists. The main goal here is to understand the details of what must be built (what, how, who, and why, discovered in the Analysis phase). This is an opportunity to not only get known about the solution but also to find eventual gaps in the Analysis that must be fulfilled before start the development.
## When: 
The time limit to finish the Grooming is the end of the former Sprint. 
## Output:
* The improved User Stories, with the new information gathered during the Grooming;
* A primitive work plan made by Development and Q.A. specialists:
1. Development:
    1. What will be the technologies used in the project;
    1. What services must be built;
    1. What existent features can be reused;
    1. What will be the basic systems interactions;
1. Q.A.
    1. What aspects must be tested in the new artifacts;
    1. What possible impacts must be checked in the existent features;
    1. What regression testing must be prepared;
    1. What kind of monitoring is needed;
  
# Estimate
## Responsible: 
Development Specialists, Q.A. Specialists 
## Description:
In this phase, based in the artifacts generated through the previous phases, the Development and Q.A. specialists estimate the effort needed to deliver the complete solution.
The effort measure here is abstract, based on Story Points. The Sprints history will help the Product Specialists to have an approximated idea of how many hours are equivalent to the estimated Story Points. With this, it is possible to get the Average Story Points capacity that fits a single Sprint.
The best approach to obtain the Story Points is to run Scrum Poker rounds for each feature, discussing any judgment differences until get a common number accepted from everyone.
## When: 
Sprint Planning 
## Output:
The effort estimated to deliver each User Story and each Security Story, considering all activities (Development, DevOps, Q.A.)

# Project Blueprint
## Responsible: 
Development Specialists 
## Description:
In this phase the Development Specialists work out a high level design of the solution. The main goal is to represent the main solution components, the component interactions and the basic topology.
If there are complex processes delivered by the solution, can be added to the Project Blueprint some details about these complex processes.
After defining the solution core design, it's important to answer the Security Survey in order to find out what are the aspects needed to take care of, from the security point of view. The answers to the Security Survey will be the basis to create the Security Stories, that contains the security non-functional requirements.
## When: 
First Sprint activity (all team members participate) 
## Output:
* Project description - link to the Macro description provided in the Analysis phase;
* Component diagram;
* Sequence and / or Activity diagrams (only if there are complex processes that worth to be represented);
* Links to the User Stories provided in the Analysis phase;
* Security Survey;
* Security Stories;

# Development
## Responsible: 
Development Specialists 
## Description:
In this phase the Development Specialists work on the activities (User Stories and Security Stories) estimated and selected to the sprint. The tasks are not assigned to specific team members, they are picked up by the team members in order of priority (the activities are ordered from the ones that deliver more value to business to the ones that deliver less value. After finishing a task, a Code Review activity take place, in which another team member(s) do a revision in the software delivered in order to improve the code, if possible, and to avoid potential security issues (Security Good Practices).
## When: 
Must be finished (along with Q.A. and DevOps) before the Spring ends. 
## Output:
**Working software**. The meaning of Working Software here is software built, tested and with the required automation. The software must be ready to be delivered in production.
    
# DevOps
## Responsible: 
Development Specialists, Infrastructure Specialists
## Description:
In this phase the Development Specialists work together with the Infrastructure Specialists to provide the solution's infrastructure as code, so that the artifacts delivery can be done using a repeatable process, avoiding manual (error prone) activities. This phase occurs in parallel with the Development phase and the DevOps code related to the solution under development must be stored in the same repository than the business code, as a unit.
## When: 
Must be finished (along with Q.A. and Development) before the Spring ends. 
## Output:
All the Automation code needed to maintain the solution throughout its lifecycle.

# Q.A.
## Responsible: 
Q.A. Specialists, Development Specialists, Infrastructure Specialists, Product Specialists 
## Description:
In this phase, all the artifacts delivered by the Development Specialists are tested. The activities of this phase occurs in parallel with the Development phase and the DevOps phase.
Whenever is possible it's a good idea to automate the testing, making it easier to test the current artifact and to maintain the regression testing scenarios.
## When: 
Must be finished (along with Development and DevOps) before the Spring ends.

## Output:
All the Automated tests, the Manual Test Plan and the Test Execution Report showing that all the verifications were well succeeded. This phase is aimed to check if the feature is working as requested in the Analysis phase.
    
# Production
## Responsible: 
Development Specialists, Infrastructure Specialists, Product Specialists, Q.A. Specialists
## Description:
This phase starts when the solution is deployed in production and keep active through all the solution lifecycle. When it is needed to evolve or fix the solution, it's triggered the iterative development process and the previous phases are repeated until the solution state turn back to Production.
## When: 
From the solution delivery on. 
## Output:
Business value delivered
 




