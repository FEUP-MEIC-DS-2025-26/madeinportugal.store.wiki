
# Sprint #1
## NOTE: please include your text here, not in a linked page, to make all text easier to reach...

**T1.2.**
* **What went well**

  - Successfully developed and deployed a functional demo of the landing page to GCP.

  - All sprint backlog items were completed and accepted.

  - Implemented a slide carousel to help visitors quickly understand key offerings.

  - Improved the initial design by leveraging Jumpseller CSS, resulting in a more polished look.

  - Completed a CSS audit of the Jumpseller theme and applied enhancements to the landing page.

  - Configured a static domain/public IP, allowing stable access to the deployed demo.

* **What needs to be improved**

  - Improve coordination around design work to ensure consistency and reduce rework.

  - Enhance deployment automation to make updates faster and reduce manual steps.

  - Expand functionality beyond barebones features.

**T1.4.**

* **What Went Well**

  - **Vendor Registration Integration Completed** <br>
Successfully connected the registration flow with the external admin approval service, enabling a fully functional end-to-end onboarding path.

  - **Vendor Dashboard Data Sync Established** <br>
Integration with Jumpseller worked smoothly, allowing reliable vendor data retrieval and laying the foundation for future analytics features.

  - **Environment Configuration Improved** <br>
Added support for VITE_API_URL in Docker builds, making environment-specific configuration simpler and reducing deployment friction.

  - **Infrastructure, Monitoring & Security Enhanced** <br>
Early robustness work paid off — basic monitoring, logging, and security improvements increased confidence in the system’s reliability.

  - **Strong Team Collaboration** <br>
Cross-team communication around the initial integrations (admin service, Jumpseller, Docker) was effective and helped resolve uncertainties quickly.

  - **Strong SM–Developer Collaboration** <br>
The Scrum Master and development team worked together effectively, helping maintain focus and ensuring the sprint stayed aligned with the expected goals.

* **What Needs Improvement**

  - **Better Refinement** <br>
We need to integrate with the main repository


**T2.1.**
* **What Went Well**
  - **Team organization and work division** <br>
Tasks were divided clearly among team members, which helped avoid overlaps, reduced blockers, and made it easier for everyone to focus on their responsibilities and deliver on time.

  - **Exploring different implementations** <br>
The team experimented with multiple technical approaches before deciding on the final solution, which improved understanding of the problem space and increased confidence in the chosen implementation.

  - **Communication with team members** <br>
Day‑to‑day communication between team members worked smoothly, with people being responsive on chat and in meetings, which helped resolve doubts quickly and kept work aligned.

* **What could be improved**
  - **Communication with other teams** <br>
Alignment with other teams was sometimes late or unclear, which caused delays and rework; next sprint, more proactive syncs and earlier clarification of dependencies are needed.

  - **Meet more times with team members** <br>
While communication was good, the team could benefit from more frequent short check‑ins to surface issues earlier and adjust priorities before the end of the sprint.

**T2.2**
* **What Went Well**
  - Jumpseller integration is now fully operational.  
  - The frontend migration to React was completed successfully.  
  - Development pipelines were built and are functioning as intended.  

* **What to improve**
  - Automated tests stopped working after Jumpseller integration and need to be readjusted in the next sprint.  
  - The Google Cloud deployment could not be completed before the end of the sprint and must be finalized in the next one.

* **Others**
  - The information regarding Jumpseller was not publicly available, which meant we had to rely on another group and this caused delays.  
  - Furthermore, we only gained access to the assessment parameters very close to the end of the sprint, as they were not communicated during lectures or practical sessions, and we only noticed their publication on Moodle at the last minute. For the next sprint, it will be essential to ask the lecturers to align their expectations with us more clearly, in order to avoid delays and ensure greater transparency and efficiency in teamwork. 

**T3.1**

* **What Went Well**
  - **Jumpseller Connection**: the connection itself went smoothly, however, we encountered issues when retrieving product reviews: the response data contained inconsistent content, making it incompatible with our database structure and preventing proper population, as a result, our database and populate had to be corrected and updated manually.
  - **Surprise ML Models**: integrating the Surprise service was straightforward, however, because the Jumpseller database contains very few products, we were required to create mock data in order to provide the ML models with a sufficient dataset for training and evaluation. The job trigger was also created and verified that runs every night at 2am, ensuring fresh recommendations to users.
  - **Frontend**: the CSS and overall frontend development progressed well, and we now have several ideas for future sprints to further enhance and optimize the interface; during the integration between the frontend and the API, we faced a few unexpected errors, but we managed to identify and resolve them successfully.

* **What Went Wrong**
  - **Inter Group Communication**: if the Surprise ML Models give no recommended products, then the recommendations fallback to the most popular products. Another group was working on this (Best-Selling Products), so we reached out to them to understand how they were implementing it and how we could integrate their service with our own. We found out that they weren't going to do the most popular/best-selling products overall, but rather the best-selling products by category, so we would have to work on it ourselves. However, later on, mid our implementation, they corrected themselves, telling us they would implement the overall best-selling products after all, but would only finish at the end of the sprint or later, making us unable to complete one of the issues we initially committed to.

* **What is Still a Problem**
  - **Lack of Users/Authentication**: the lack of an authentication service will provide some issues for the future, for example, we are still unsure on how to implement the follower/followee logic for the recommendation algorithm.

* **Strategy for Improvement**
  - More organization.
  - More and better communication with other groups.

* **Project Board**
  - **Beginning of Sprint**:
    <img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/6c9392c7-af8f-40f7-ae90-4e12adfbac1a" />
  - **End of Sprint**: During the sprint, we had to refine the board and remove the issue [#323](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/323), since we were dependent on the work of another team in order to finalize it. Besides [#323](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/323), which we are waiting for the other team input, we were able to finish all the planned issues.
    <img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/cc5d855c-d188-4d67-98be-aaf144e6adfc" />

**T3.4**

**What went well?**
- The sprint backlog items were all finished.
- The team responded effectively to challenges that arose mid‑sprint, particularly the need to integrate with the Jumpseller API.
- The team maintained effective communication with other teams to support the integration of our service with the external services it depends on.

**What should we do differently?**
- The team should engage with other teams earlier in the sprint, as communication during this sprint only began after the first third had passed.

**What still puzzles me?**
- Other teams are not communicating effectively, which makes the development and integration process more difficult and less efficient.
- The overall organization of the project across all teams has been challenging, with difficulties in aligning technology choices and ensuring smooth integration.

**Project Board**

**Beginning of the sprint**

<img  alt="backlog beg" src="https://github.com/user-attachments/assets/39a468a9-0720-43cb-a22f-4ae7f54ee765" />


**End of the sprint**

The board was refined during the sprint, which resulted in an increased number of SBIs by the end.

<img  alt="backlog beg" src="https://github.com/user-attachments/assets/9fd98f83-90a8-4d33-ab45-c270bdec32ad" /> 

**T5.1**
* **Positive points**
  - Good expertise by the whole team of the technologies used;
  - Good velocity on the resolution of problems;
  - A quick meeting on Saturday before the end of the sprint proves being useful to replan sprints and update everyone on the status of the work.

* **Process suggestions and improvements**
  - More focus on the team deliverables, instead of the project needs as a whole (within reason);
  - More focus on new features, instead of perfecting existing ones (within reason).

* **Blockers**
  - Communication with other teams has been really inefficient and the source of a lot of bottlenecks, especially with integration tasks;
  - The missing production architecture does not allow us to deploy with confidence the features integrated with the entire product;
  - The missing delegation of tasks outside the singular teams makes important tasks (like the definition and deployment of the production architecture) impossible to be done;
  - The needed work outside the user stories of our team meant that this sprint required too much effort for us, while not delivering as we expected.

---

**T5.3**

## Planned PBIs
- Pub/Sub integration for shopping cart operations

- Event-driven cart updates and messaging flow

- Terraform configuration to deploy cart service into the main store project

- Initial Google Cloud infrastructure alignment (topics, subscriptions, IAM)

## Status: 

Core Pub/Sub functionality and infrastructure definitions were implemented and validated locally. The deployement of the cart was not completed.


## What Went Well

**1. Solid Technical Progress**

The team successfully integrated Pub/Sub into core shopping cart operations, enabling event-driven communication and decoupling cart logic from downstream consumers.

**2. Successful Prototype-to-Production Transition**

The cart prototype was effectively refactored to align with the main store project standards. 

**3. Great communication between team members**

Team members communicated efficiently during development.

## What Didn’t Go Well

**1. Deployment and Environment Blockers**

Despite having working code and infrastructure definitions, deployment was blocked due to:
- Unclear ownership of Google Cloud project-level resources
- Limited access to apply Terraform in shared environments

## What Is Still a Problem

**1. Undefined Deployment Ownership**

It remains unclear:
- Who is responsible for applying Terraform changes
- Who approves infrastructure changes in the main store project
- How application teams should coordinate infra deployments

**2. Limited Access to Shared Environments**

The team lacks consistent access to staging or shared environments, making it difficult to:
- Validate Pub/Sub behavior end-to-end
- Test integration with other services
- Detect environment-specific issues early

## Lessons Learned

**Infrastructure and Deployment Must Be Planned Early**

Infrastructure and deployment dependencies can become critical blockers. Ownership, access, and approval paths must be clarified at the start of the sprint.

## Overall Summary

This sprint demonstrated the challenges that come with integrating Pub/Sub and event-driven architectures within a large, multi-team environment. Despite strong technical execution, high code quality, and successful local validation of both application and infrastructure changes, the team faced limitations in achieving full end-to-end delivery due to deployment and coordination constraints. Nevertheless, the sprint established a solid foundation for an event-driven shopping cart service and highlighted key process improvements needed to ensure future sprints can more effectively translate development progress into deployed, production-ready outcomes.

---

**T5.4**

**Planned PBIs**
- Delivery options integration  
- Pickup point selection logic  
- Shipping address management improvements  
- Initial deployment setup for delivery-related features  

**Status:**  
Core features were fully implemented and tested locally, but deployment to shared/staging environments was not completed.


**What Went Well**

**1. Strong Development Pace**
The team implemented and validated assigned features quickly. Local development went smoothly thanks to prior groundwork and clear internal division of tasks.

**2. High Code Quality**
- Stable local builds  
- Good testing discipline before handoff  

**3. Good Internal Communication**
Team communication during development was effective, with rapid alignment on technical decisions and quick resolution of internal blockers.

**4. Smooth Feature Integration (Locally)**
Delivery methods, pickup point logic, and address management were integrated cleanly in the local environment, with minimal merge conflicts.


**What Didn’t Go Well**

**1. Deployment Bottlenecks**
Although development was completed quickly, the team was **unable to properly deploy** due to:
- unclear ownership of the deployment pipeline  
- limited access to required environments  
- dependency on other teams to trigger or review deployment steps  

**2. Cross-Team Communication Gaps**
Coordination with other teams (responsible for infra, API, or deployment review) was slow, resulting in:
- waiting times for responses  
- uncertainty about who was responsible for what  
- misalignment between development readiness and deployment scheduling  


**What Is Still a Problem**

**1. Unclear Deployment Responsibilities**
It is still not fully defined who triggers deployments, who approves them, and how teams should coordinate them.

**2. Staging Environment Synchronization**
Staging is not consistently aligned with the state of development, causing uncertainty about when features can be tested collaboratively.

**4. Limited Feature Depth**
Although the work delivered this sprint is **high quality and stable**, some features could have been expanded further in depth and completeness.  
With smoother cross-team coordination, we would have had the opportunity to refine and enhance these features beyond their initial functional scope.


**Lessons Learned**

**Early Coordination Is Critical**
Even if development goes smoothly, late-stage blockers can prevent delivery. Dependencies and contact points must be identified earlier in the sprint.


**Overall Summary**
This sprint demonstrated excellent delivery capability from the team, with rapid and high-quality development of planned features.  
However, deployment readiness was significantly impacted by communication gaps and unclear responsibilities across teams, which also limited our ability to deepen certain features.

By improving documentation, coordination, and cross-team communication, the team will be better positioned to deliver work predictably and reduce friction in future sprints. This will allow the team’s strong development performance to translate into successful, end-to-end delivery.

--- 
**T7.1**

- **What Went Well**
  - Great team collaboration and proactivity.
  - Effective resolution of issues and blockers throughout the sprint.
  - Collaboration with other teams for service integration.
  - Good adherence to the project's guidelines and best practices.
  - Consistent progress towards sprint goals and timely completion of tasks.

- **What Went Wrong**
  - Communication between some team members was a bit lacking, leading to uncertainty about task progress.

- **What is Still a Problem**
  - Some problems that ended unresolved with the delivery of the prototype (namely, resolution of some quirks of the AI integration) were still not completely addressed (mainly due to not being an objective for this sprint).

---

**T7.4.**
* **What Went Well**
  - Tasks were more evenly spread between group members, leading to more productivity as a whole;
  - Finished polishing prototype to allow for easier development in the future;
  - Good adherence to the project's guidelines and best practices.

* **What Went Wrong**
  - Communication with other teams was slow, leading to work being pushed to the next sprint;
  - Communication between some team members was a bit lacking, leading to uncertainty about progress;
  - Project components were merged late, leading to errors having to be fixed right before deployment;

* **What are we going to do to improve?**
  - Schedule integrations with other teams' microservices right off the bat;
  - Improve our communication by relaying constant updates to the team members;

**T2.1.**

### Sprint 1

This sprint focused on establishing the core logic of the system, moving from a prototype to a defined product.

#### Sprint Overview
In this sprint, our team focused on the following issues from our GitHub Project Board:

[336](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/336) - Optimize AI integration.

[287](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/287) - Integrate the spam filtering with JumpSeller

[290](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/290) - Admin Page review detection integration.

What Went Well: We managed to improve from the prototype resulting in a product that successfully retrieves reviews and correctly evaluates them using the AI model.

What Went Wrong: 

- Time Management: The team struggeled with time management for the tasks.
- Communication: The team could've communicated more.

# Sprint #2

**T1.2**
* **What Went Well**

  - Continued steady progress on the landing page and expanded its functionality.

  - Added the “Recommended For You” section.

  - Implemented lots of linking to the different services from the landing page.

* **What needs to be improved**

  - Improve communication with other teams, as delays in obtaining necessary information slowed progress.

  - Strengthen our approach to micro-frontend integration, as this presented significant challenges.

  - Increase early testing coverage to catch integration issues sooner.

**T1.4.**

* **What Went Well**

  - **Sales Analytics Integration** <br>
Successfully integrated sales analytics into the vendor dashboard.

  - **Graphical Interface** <br>
Sales and Performance graphs were added and provide positive value.

  - **Architecture Refinement** <br>
Pub/Sub architecture was introduced with minimal friction and strong backend collaboration.

  - **Accessibility** <br>
Accessibility improvements (hotkeys + alt text) were implemented consistently.

  - **Python + Selenium** <br>
Test coverage improved across UI components and backend integrations.


* **What Needs Improvement**

  - **Teamwork** <br>
Communication was proactive, but task delegation was not as effective as last sprint.

  - **Architecture** <br>
Backend gateway needs integration.


**T2.1.**
* **What Went Well**
  - **Improved collaboration with other teams** <br>
Communication with the platform and infrastructure teams was smoother compared to Sprint 1, which helped align expectations and clarify integration points.

  - **GitHub Actions and automation progress** <br>
Advanced the CI/CD process, improving the reliability of deployments and reducing manual steps.

  - **Stable pub/sub workflow** <br>
Internal pub/sub mechanisms and asynchronous communication tools worked reliably throughout the sprint, making deployments, logs and coordination smoother.

  - **Independent microfrontend integration** <br>
Success in deploying the microfrontend independently on MadeInPortugal.store

* **What could be improved**
  - **Coordination for Product Page integration** <br>
Although the microfrontend is deployed on the platform, lack of synchronised timing with the Product Page prevented the component from being mounted on the actual page during the sprint.

  - **Product data consistency** <br>
Inconsistent handling of the shared product catalog caused unexpected issues in our microfrontend when products were removed or replaced without a clear standard. Defining a simple product-creation standard would help avoid similar problems in future sprints.

**T2.2**

* **What Went Well**
  - We successfully reviewed the [Infrastructure Wiki](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/Infrastructure#how-to-integrate) and identified the necessary repositories for the integration with the main website.
  - We updated the routes.json file to successfully connect our deployment to the main site ([View File](https://github.com/FEUP-MEIC-DS-2025-26/MIPS-Gateway-Routes/blob/main/routes.json)).
  - We cloned the frontend repository (https://github.com/FEUP-MEIC-DS-2025-26/MIPS-Frontend-Host-Module-Federation) and created the feat/product-page branch to add our frontend, as seen in the commit history (https://github.com/FEUP-MEIC-DS-2025-26/MIPS-Frontend-Host-Module-Federation/commits/feat/product-page/).
  - Despite challenges, we managed to also work on the Pub/Sub and integrate the reviews microservice.

* **What to improve**
  - We faced some external communication issues and there was a lack of clarity regarding specific details on how the integration with the main website should proceed, leading to unnecessary frustration.
  - We need to streamline the integration process to avoid the "headaches" encountered during this iteration.

* **Others**
  - We encountered technical setbacks beyond our control, including a GitHub Actions outage and unexpected modifications by others to the dummy products in the Jumpseller database.
  - We are preparing for the next phase, where we expect to perform further integrations with additional microservices of other teams.

**T3.1**

* **What Went Well**
  - **Jumpseller connection**: the API was successfully implemented, with some alterations, due to third alterations.
  - **Surprise ML Models**: all the models implemented with no difficulties.
  - **Pub/Sub connection**: the connection was easily done. Already connected to the reviews, only missing the orders (waiting for others to create the topic).
  - **Frontend**: recommendations section created in the landing page. A carousel that leads to the recommendations page when clicking "See more".

* **What Went Wrong**
  - Since the group that was dealing with the most bought products implemented their part to the landing page, it would be redundant if we also add the most popular products at the landing page. Therefore we had to scrap what we planned and instead, when there is no enough data for recommended products' generation, we will display a message.

* **What is Still a Problem**
  - In our perception, this sprint went flawlessly, implementing all the issues for this stage.

* **Strategy for Improvement**
  - The strategy will be to maintain our rhythm and communication, stating all the alterations and communicating with the other groups.

* **Project Board**
  - **End of Sprint**:

    <img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/99737768-55a9-44d7-a144-13c38b3514bc" />

**T3.4**

**What went well?**
- The sprint backlog items were all finished.
- The team responded effectively to the challenges, particularly in integrating with other teams’ services and managing the overall MIPS infrastructure.
- The team maintained effective communication with other teams to support the integration of our service with the external services it depends on.

**What should we do differently?**
- The team should begin working on user stories earlier. However, since the TP class is only held on Fridays, this makes the process more difficult.

**What still puzzles me?**
- The problems are the same as in the last sprint: 
   - Other teams are not communicating effectively, which makes the development and integration process more difficult and less efficient.
   - The overall organization of the project across all teams has been challenging, with difficulties in aligning technology choices and ensuring smooth integration.

**Project Board**

**Beginning of the sprint**

<img alt="sprint2-planning" src="https://github.com/user-attachments/assets/4c81b599-6450-4ff9-b99e-50d4e0fbd7f7" />

<img alt="sprint2-planning2" src="https://github.com/user-attachments/assets/fd7533c7-e2dd-400f-84c6-955d866a7e24" />

**End of the sprint**

<img alt="board1" src="https://github.com/user-attachments/assets/df932f59-47f0-4e6e-9ce6-b453ebdb62c8" />

<img alt="board2" src="https://github.com/user-attachments/assets/eac2e4a4-d392-4d12-8e71-e3026b74fcc9" />

**T5.1**
* **Positive points**
  - Most of the promised tasks for this sprint were done without impediments or mocks;
  - The integration with the production infrastructure is done, even after a lot of problems.

* **Process suggestions and improvements**
  - Make more decisions for the teams and communicate with them as quickly as possible to Teams.

* **Blockers**
  - Scrum Master was sick during the weekend;
  - Being one of the first groups that integrated with the production infrastructure meant that we faced more issues by ourselves;
  - Asynchronous communication between teams is really inefficient via Teams;
  - Infrastructure-related components were not ready in time to be fully integrated (e.g., authentication).

---

**T5.3**

## Planned PBIs
- Implementation of core shopping cart features

- Integration of cart page with main application pages

- Enable navigation to the cart page from the home page

## Status: 

Some core cart logic was completed, but several planned features were deferred to Sprint 3 due to technical issues and dependencies on other teams. Deployment and page reachability were not successfully completed.

## What Went Well 

**1. Improved Sprint Focus**
    
Sprint goals were better defined compared to the previous sprint, which helped the team maintain clearer priorities and align development efforts more effectively.

**2. Better Cross-Team Communication**
    
Communication with other teams improved, especially when addressing blockers and integration issues. The team was more proactive in reaching out, which helped clarify constraints and surface problems earlier.

**3. Successful Completion of Core Cart Logic**
    
Despite broader challenges, the team fully implemented and validated key cart functionalities:
- Item quantity modification

- Price calculation logic

- Adding and removing items (locally)

## What Didn’t Go Well 

**1. Dependency-Related Delays**
    
Several planned cart features could not be completed and had to be postponed to Sprint 3 due to unresolved dependencies on other teams and unclear integration points with the main application pages.

**2. Deployment and Navigation Issues**
    
The team faced significant challenges in:

- Deploying changes to shared environments

- Making the cart page reachable from the home page

These issues prevented full end-to-end validation of the work completed during the sprint.

**3. Integration Uncertainty**

There was ongoing confusion regarding how the cart functionality should integrate with the main pages, including ownership of routing and page-level responsibilities. This led to slower progress and some rework.

**4. Technical Problems Impacting Velocity**

Various technical issues, particularly related to environment setup and integration, slowed development and reduced overall sprint throughput.

## What Is Still a Problem 

**1. Unclear Integration Responsibilities**
    
It remains unclear how cart-related changes should be coordinated with main page development, including routing, navigation, and shared components.

**2. Deployment Constraints**
    
Limited access and unclear processes for deploying to shared environments continue to block validation and increase the risk of late-stage issues.

**3. Carryover Work Between Sprints**
Due to unresolved dependencies, multiple features had to be carried over to Sprint 3, increasing pressure on future sprint planning.

## Lessons Learned 

Cart functionality cannot be developed in isolation. Integration contracts, ownership, and dependencies with other teams must be clarified early to avoid delays and rework.

## Overall Summary 

This sprint showed improvement in goal definition and cross-team communication, and successfully delivered core shopping cart logic.

However, technical issues, unresolved dependencies, and deployment challenges prevented completion of several planned features and blocked end-to-end validation. Addressing integration clarity, deployment ownership, and task breakdown earlier in future sprints will be key to improving predictability and reducing carryover work.

---

**T5.4**

**Status:**

Core features were fully implemented and tested. The team successfully overcame the process blockers from Sprint 1, but the **deployment to production was blocked** at the end of the cycle due to infrastructure/cost limits, and some delivered features still require refinement.


**What Went Well**

**1. Improved Deployment Coordination (Process)**
    
The team proactively identified and engaged the process-owning team earlier, allowing code integration into the pipeline to proceed more clearly and with monitoring access.

**2. Sustained Development Quality**
    
Code quality remained high, with stable builds and good local testing practices maintained throughout the sprint.

**3. Delivery Readiness (Code Perspective)**
    
The team successfully developed code that was ready for deployment, confirming the strong internal development capacity.


**What Didn’t Go Well**

**1. Deployment Blocked by GitHub Credit Limit**
    
The final deployment to production was prevented because the GitHub account **ran out of minutes/credits** for the GitHub Actions runners.

**2. Limited Feature Depth and Scope**
    
The intense focus on resolving deployment issues (both process and infrastructure) consumed time that should have been dedicated to feature refinement, resulting in delivered features that, while functional, lack greater depth.


**What Is Still a Problem**

**1. Feature Refinement Priority**
    
The need to deepen and refine the delivered functionalities remains critical. The focus needs to shift from "just delivering" to "delivering completely."

**2. Technical Debt Management**
    
An explicit plan is needed to address the technical debt created this sprint, ensuring it does not become a future roadblock.


**Lessons Learned**

The team resolved the communication and process barriers from Sprint 1.


**Overall Summary**

Sprint 2 demonstrated excellent progression, confirming the team's high development capability and the successful overcoming of the inter-team process challenges from the previous sprint. However, delivery was once again compromised by an external factor: the **GitHub credit limitation**.

The focus for the next sprint must be: Direct development efforts toward deepening the features already delivered** and resolving the accumulated technical debt.

--- 

**T6.1.**

### 🔄 Sprint Retrospective 6.1

### Objectives for the sprint
- Revise and optimize database structure and logic for better integration, migrating from Cloud SQL to Google's Firebase.
- Create and share ways to publish notifications to our broker with other groups' microservices.
- Create/Isolate logic for an email micro service and planning with other groups how to use them.
#### What went well ?
- The team was able to complete all the planned work for this sprint.
- Collaboration with other groups improved, clearer communication channels were established for how to publish notifications to the broker.
- Organization within the team was well organized and established alternate days meetings to keep all members up to date.
#### What went wrong ?
- Our notifications microservices' logic of communication using pub/sub had to be changed, from JSON to Protocol Buffers, as it was not very clear, this was the chosen format, making it harder to notify every group of the update.
- Coordination meetings with other groups were delayed, slowing alignment on the email microservice.
- Communication with the team developing the header was not done successfully as we weren’t able to determine which team’s interface would be used , so we had to resort to changing it directly from the MIPS Host Federation.
- We were unable to add/run GitHub Actions for continuous Integration, as our organization’s GitHub Actions quota had already been fully consumed by other groups.
#### What puzzles us ?
- Uncertainty around which teams intend to use notifications or emails.
- What level of logging and monitoring we should expose to other teams.
- Uncertainty about the expected throughput of the email microservice.
#### What are we going to do to improve?
- Define and share a unified schema for notifications and set guidelines for all groups interacting with the broker.
- Schedule recurring syncs with other groups to clarify notifications/email microservice requirements and avoid misalignment.

---

**T7.1**

- **What Went Well**
  - Successful implementation of all planned features (equivalent to good estimation).
  - Good adherence to coding standards and best practices.
  - Effective collaboration and communication within the team.
  - Good proactivity of most team members.
- **What Went Wrong**
  - The progress throughout the sprint was a lot slower at the beginning, mostly due to time unavailability of some team members.
  - Delays made by other teams could have put the website feature integration in jeopardy, but luckily everything worked out in the end.
- **What is Still a Problem**
  - There's nothing to report here.

---

**T7.4.**

- **What Went Well**
  - Tasks were more evenly spread between group members, leading to more productivity as a whole;
  - Pub/Sub was finished and integration with another team's work went smoothly;

- **What Went Wrong**
  - Deployment still prooved difficult, many errors and bugs;
  - Github actions were non functional for a period during production;
  - Changes in how front ends should be built made our "NEXT" based front end unusable;

* **What are we going to do to improve?**

- Not leave the merge of our features to the last few days, to have more time to fix issues with the deployment;

**T4.1.**

* **What Went Well**

- All planned features implemented on our Product Performance Table for this sprint
- Performed Pub/Sub implementation and also integrated with another group (The Seller/Vendor Dashboard);

* **What Went Wrong**

- Bug with the mock products does not always show after deployment
- No CI/CD Pipeline, code not tested

What are we going to do to improve?

- Add CI/CD Pipeline
- Hopefully Authentication integration according to AuthCoP
- Convert to React and integrate into MIPS-Frontend-Host-Module-Federation as described on the wiki page

**T7.3**

This sprint focused on cross-system integration and stability, specifically implementing the Pub/Sub architecture to communicate with other groups and addressing technical debt through bug fixes.

#### Sprint Overview
In this sprint, our team focused on the following key areas:

- **Pub/Sub Integration:** Successfully connected our review moderation system with the external group's environment using a Publish/Subscribe pattern. This ensures that when reviews are created externally, they are correctly ingested by our system.

- **System Stabilization:** Addressed various bugs identified during the Sprint 1 review to improve overall application reliability.

[406](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/406) - Integrate PUB-SUB on reviews moderation

[490](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/490) - Bug fix - moderation reset

What Went Well:
 - We successfully coordinated with the other group to ensure the Pub/Sub contracts were valid and the integration works as expected.

- The transition from a standalone prototype to an integrated system was successful.

What Went Wrong: 

- Dependency: Our work were sometimes conditioned by the other groups progress.

**T2.1.**

### Sprint 2

This sprint focused on cross-system integration and stability, specifically implementing the Pub/Sub architecture to communicate with other groups and addressing technical debt through bug fixes.

#### Sprint Overview
In this sprint, our team focused on the following key areas:

- **Pub/Sub Integration:** Successfully connected our review moderation system with the external group's environment using a Publish/Subscribe pattern. This ensures that when reviews are created externally, they are correctly ingested by our system.

- **System Stabilization:** Addressed various bugs identified during the Sprint 1 review to improve overall application reliability.

[406](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/406) - Integrate PUB-SUB on reviews moderation

[490](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/490) - Bug fix - moderation reset

What Went Well:
 - We successfully coordinated with the other group to ensure the Pub/Sub contracts were valid and the integration works as expected.

- The transition from a standalone prototype to an integrated system was successful.

What Went Wrong: 

- Dependency: Our work were sometimes conditioned by the other groups progress.

# Sprint #3

**T1.2.**
* **What went well**

  - Implemented and validated a test pipeline for landing page sections, strengthening quality assurance and deployment confidence.

  - All planned sprint items were completed and accepted, including several high- and critical-priority tasks.

  - Successfully redirected the micro-frontend home page (Landing Page 2) to the primary landing page, reducing duplication and improving user flow.

  - Updated micro-frontend components to use the same navbar as the landing page, resulting in a more consistent user experience.

* **What needs to be improved**

  - Cross-team and cross-component changes (especially micro-frontends) still require clearer ownership and coordination to reduce friction.

  - Test pipeline work could be started earlier in the sprint to catch integration issues sooner.

  - Asset dependencies (e.g., logos) should be finalized earlier to avoid potential blockers for implementation tasks.

**T1.4.**

* **What Went Well**

  - **Core Platform Integrations Completed** <br>
Successfully integrated the service with the MIPS Gateway, aligning it with the platform’s core infrastructure and unblocking downstream dependencies.

  - **Pub/Sub Integration Finalized** <br>
Completed the Pub/Sub integration, enabling reliable asynchronous communication and validating architectural decisions from previous sprints.

  - **Improved Microfrontend Interoperability** <br>
Updated microfrontend integration links to use the official MIPS Frontend URLs, improving interoperability and reducing integration risk.

  - **UI Consistency & Styling Improvements** <br>
Fixed multiple CSS issues and visual inconsistencies, resulting in a more cohesive UI aligned with the platform’s design system.

  - **Incremental Quality & Polish** <br>
Refined layouts and styling enhanced usability and overall user perception without compromising delivery goals.

  - **Effective Cross-Team Collaboration** <br>
Coordination with backend and frontend platform teams (Gateway, Pub/Sub, MIPS Frontend) was effective and enabled smooth completion of critical integrations.

* **What Needs Improvement**

  - **Earlier UI Validation** <br>
More frequent UI reviews and design checkpoints could help catch styling and layout issues earlier in the sprint.

  - **Integration Dependency Planning** <br>
Platform dependency timelines should be clarified earlier to reduce end-of-sprint pressure and last-minute coordination.

**T2.1**

* **What Went Well**
  - **Adaptability and delivery under constraints** <br>
Despite having to abandon one feature that was tightly coupled with another planned feature, the team successfully completed the remaining planned work, maintaining steady progress and meeting the sprint objectives.

* **What could be improved**
  - **Communication with other teams** <br>
We started implementing a feature at the beginning of Sprint 3 and completed its development. However, at a later stage, another team informed us that they were already working on the same feature, which forced us to abandon our implementation. Earlier and clearer cross-team coordination would have avoided duplicated effort and wasted development time.

**T3.3**

* **What Went Well**
  - **Frontend**: The frontend was successfully integrated into the host page. All identified bugs were detected and fixed.
  - **Pub/Sub connection**: The Pub/Sub mechanism for required updates was implemented. Although some microservices did not publish updated data or follow the standard procedure, we were able to proceed using mocks within our microservice.
  - **Micro service integration**: Our microservice was well integrated into the product and functioned as expected.

* **What Went Wrong**
  - **Pub/Sub integration**: Although this was outside our direct responsibility, some microservices did not integrate properly with Pub/Sub. As a result, our Pub/Sub pipeline is not fully functional and does not support all required updates. Additionally, instead of immediately relying on mocks, we waited for those services, which led to an accumulation of tasks toward the end of the sprint.
  - **Bugs**: In Jumpseller, wishlist data is not available, and the corresponding microservice only publishes notifications rather than wishlist events. As a result, the Surprise model will rely solely on orders and reviews to generate product recommendations for users.(Checked on 14/12 at 16:00)

* **What is Still a Problem**
  - **Pub/Sub** This component is still experiencing issues, as some updated data is not being received. The mock data and mock protobuf definitions will likely need to be updated.
  - **Missing data**: in Jumpseller, there is no whishlist data and this micro service is not publishing the wishlist (only notifications). Therefore, Surprise model will only use orders and reviews to generate recommended products for users. (checked 14/12 at 16 p.m.)

* **Strategy for Improvement**
  If this were not the final sprint, the following strategies would be applied:
  - Perform daily checks on the Pub/Sub integration of all microservices that publish the data we depend on.
  - If integration issues are detected, promptly contact the responsible teams and assist them in following the standard procedure (e.g., proper use of protobuf).
  - If a microservice is still not integrated 3–5 days before the end of the sprint, immediately implement a mock to avoid delays.
  - Every 2–3 days, verify whether the orders, reviews, and wishlists microservices have changed the populated data structure.
  - Maintain regular communication: contact the dependent microservices (especially the three required for model generation) at least once per week to stay informed about their progress, since our work depends on them.

* **Project Board**
  - **Beginning of Sprint**
  <img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/a5ad721e-b990-4c1a-afa5-be256441a006" />

  - **End of Sprint:** during the sprint, we had to refine the board, adding new feature issues ([#606](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/606), [#612](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/612), [#615](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/615), [#630](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/630), [#631](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/631), [#632](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/632), [#633](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/633), [#634](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/634) and [#638](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/638)), new task issues ([#609](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/601), [#610](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/610) and [#611](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/611)), and new bug issues ([#607](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/607), [#616](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/616), [#618](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/618), [#646](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/646) and [#656](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/658)).
  <img width="1200" height="500" alt="image" src="https://github.com/user-attachments/assets/c557e373-6aa1-44b3-8799-54d4058e4ff1" />
  <img width="1200" height="500" alt="image" src="https://github.com/user-attachments/assets/09acae70-583c-47f9-9b5f-49194adbc378" />
  <img width="1200" height="500" alt="image" src="https://github.com/user-attachments/assets/ab4d8c6f-7496-416b-acc9-2d899195e6cf" />

**T3.4**

**What went well?**
- The team responded effectively to the challenges, particularly in integrating with other teams’ services and managing the overall MIPS infrastructure. This is especially noteworthy given that some teams only replied to our messages near the end of the sprint; despite this, our team adapted quickly and successfully completed the integration.
- The team maintained effective communication with other teams to support the integration of our service with the external services it depends on, even in situations where collaboration from other teams was limited by their lack of communication.


**What should we do differently?**
- Using alternative communication channels for teams that are not responding to our messages would help make the integration process smoother.

**What still puzzles me?**
- The problems are the same as in the last two sprints: 
   - Some teams are still not communicating effectively, which makes the development and integration process more difficult and less efficient. Although communication improved during this sprint, it is still not at the level required for smooth collaboration.
   - The overall organization of the project across all teams has been challenging, with difficulties in aligning technology choices and ensuring smooth integration.

**Project Board**

**Beginning of the sprint**

Due to technical limitations, it was not possible to capture a screenshot at the start of the sprint. The image below reflects how the board would have looked at that time, although some user stories already appear as closed.

<img  alt="sprint3_board" src="https://github.com/user-attachments/assets/bd94eb4f-4702-48e1-88f4-362b0cbb499e" />


**End of the sprint**

Unfortunately, one user story could not be completed because the team responsible for integrating with our service was unable to do so.

<img  alt="sprint3_board_final" src="https://github.com/user-attachments/assets/50a1511d-94f3-469c-80af-033d55cbddac" />

**T5.1**
* **Positive points**
  - Functionalities were prioritized and developed ahead of time;
  - Communication with other teams about integration was made as soon as possible.

* **Process suggestions and improvements**
  - Unit tests and acceptance tests for each feature (if applicable);
  - Git pre-commit hooks to avoid commits that the linter says are not formatted properly;
  - Deployment to a development instance everytime a commit is pushed to the dev branch.

* **Blockers**
  - External influences (course) reduced the available time for development.

**T5.3**

## Planned PBIs 
- Cart Operations (View, Modify, Remove)
- Cloud Database Integration & User Fetching
- Checkout Service Implementation & Payment Methods
- Order Review & Confirmation Screens

## Status 

Cart management features (removing items, fixing database fetch) are Done. However, the broader Checkout flow (Payment methods #176, Order Review #179, Checkout Service #595) remains in the Product Backlog and was not started.

## What Went Well 

**1. Cart Stability & Logic Fixed**

The team successfully resolved critical backend logic. Specifically, "Fixed Cloud Database" (#3) and ensuring the cart "correctly fetches userId from auth service" are marked as Done. This proves the data flow is now working.

**2. Modular Feature Completion**

Breaking down the cart features worked well. Individual components like "Remove Items from Cart" (#850) and "View Cart Summary" (#847) were successfully moved to Done, showing steady progress on the frontend.

**3. Local Deployment Success**

The task "deployment code added into working local cart" (#2) is in the Done column. This confirms that while cloud deployment failed, the containerization/local setup was achieved.

## What Didn’t Go Well 

**1. Checkout Scope Not Touched**

A significant portion of the planned Sprint 3 scope is still sitting in the Product Backlog. This includes:
- "Implement Checkout Service" (#595)

- "Users can review the full order" (#179)

- "Payment methods" (#176) This suggests the sprint was either over-scoped or the team got stuck perfecting the Cart before moving to Checkout.

**2. Epic Management**

The parent Epic "Cart Operations" (#541) is still in the Product Backlog despite its sub-tasks (like #850, #847) being Done. This makes tracking actual progress difficult at a glance.

## What Is Still a Problem 

**1. Disconnect Between Frontend and Backend**

Checkout We have "Checkout implementation" (#1) in the Done column, but "Implement Checkout Service" (#595) is in the Backlog. This implies we might have a frontend button that doesn't actually connect to a working backend service yet.

**2. Deployment Blockers**

Since "Deployment code" (#2) is only "Done" (and not Accepted) and restricted to the local cart, we still lack a live environment to test the integration of these finished cart features.

## Lessons Learned 

Don't Let Perfect be the Enemy of Done We spent the entire sprint perfecting Cart Operations (database fixes, removal logic, viewing summaries) but left zero time for the Checkout Service. In the next sprint, we must prioritize the critical path (getting an order through) over refining the cart UI.

Update Parent Epics We need to keep the board clean. When all sub-tasks (like #850, #849) are done, the parent Epic (#541) should be updated or moved to reflect that progress, rather than sitting in the Backlog.
Overall Summary

The team achieved technical stability in Cart Operations, successfully linking the cloud database and auth services locally. However, we missed the sprint goal regarding the Checkout Service and Payments, which remain in the backlog. The disconnect between the frontend "Checkout implementation" (Done) and the backend "Checkout Service" (Backlog) presents a clear risk that needs immediate attention in the next sprint planning.

--- 

**T6.1**

### 🔄 Sprint Retrospective

### Objectives for the sprint
- Change serialization logic from JSON to Protocol Buffers.
- Update email functionality to support multiple senders.
- Introduce formatted email strings for per-user personalization without separate sends.
- Provide reusable templates for services integrating with email.
- Add test coverage to the backend and actions to format/lint and security checks.
#### What went well ?
- The team was able to complete all the planned work for this latest sprint, with the exception of one item, that required billing information.
- Organization within the team maintaned being organized and flowed naturally , taking advatange of alternate days meetings to keep all members up to date.
- Testing, formatting/linting, and security checks improved overall confidence in merges.
- Final product for both notifications and email microservice, is almost production ready , only with some final touches needed.
#### What went wrong ?
- Communication with other teams was not great , as this last sprint required a lot of effort for correcting merge conflicts with other teams' work and we kept not being able to determine which team’s interface would be used , so we had to resort to changing it directly from the MIPS Host Federation.
- Late-breaking integration changes from other microservices slowed down possible improvements.
- Not able to integrate our microservice with microservices from other teams.
#### What work could be done in a future sprint ?
- Improvement of the email templates, so predefined emails already have predifined fillable spots.
- Usage of a real SMTP provider, using an official billing method that can be able to use.
- Support custom pictures/icons per notification type.
- Targeted newsletter notifications for specific customer segments.

<img width="882" height="149" alt="image" src="https://github.com/user-attachments/assets/f5d2af61-4441-481a-900f-cca6050d762e" />

---

**7.1**

- **What Went Well**
  - Successful implementation of all planned features (equivalent to good estimation), especially the complex refactoring to the new architecture.
  - Good adherence to coding standards and best practices.
  - Good collaboration between team members, with effective communication and support.
  - More consistent progression along the sprint.

- **What Went Wrong**
  - Since the refactoring to the new architecture was a complex task, and was required before moving to other frontend related issues, it lead to an initial period of stagnation in the sprint.
  - Due to the sheer last-minute integration requests from other teams, combined with the team members' lack of availability in the end of the semester, lead to a much more stressful end of the sprint than desired.

- **What is Still a Problem**
  - There's nothing to report here.

---

**T7.3**

This sprint focused on enhancing the robustness of our testing infrastructure and improving the user interface experience.

#### Sprint Overview
In this sprint, our team addressed the following key areas:

- **Testing Reliability:** We refactored the review moderation page to ensure it is testable regardless of the external group's availability. This independence ensures reliable and consistent testing cycles.
- **UI Enhancements:** We improved the design and styling of the Alert UI to create a more polished and user-friendly experience.

[572](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/572) - Ensure reliable testing independence for review moderation

[566](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/566) - Improve Alert UI styling

#### Retrospective

**What Went Well:**
- **Testing Independence:** We successfully mitigated the "dependency" issue identified in the previous sprint by decoupling our tests from the live external API.
- **UI Polish:** The visual improvements to the Alert system have made the application feedback clearer and more aesthetic.
- **Micro FrontEnd Integration:** Integrated our page with the micro frontend

**What Went Wrong:**
- Lack of communication

**T7.4.**

- **What Went Well**
  - Deployment was greatly improved;
  - Development of authentication and Feup's gateway increased the security of the platform;
  - Improved gateway to allow for larger files;
  - Modified frontend to adapt to micro-frontend approach;

* **What Went Wrong**
  - College workload made it harder to develop every issue;
  - Development was impaired and slowed-down by having to wait for other teams;


**T2.2**

- **What Went Well**

  - In this sprint we added more test coverage, implemented dark/light mode, and got the reviews' average indicator operational. The História field now fetches its content correctly, and we created a fallback mockup for the page for products not found. The split-screen UI was developed, and we successfully integrated various microservices from other teams like the wishlist, product reporting, bundle recommendations, user authentication, chat with vendor, product certification and product customization.

- **What to Improve**

  - The timing of microservices integrations could have been more strategic. Integrations came later in the sprint than ideal, compressing the testing window and limiting our ability to identify integration issues comprehensively, leading to some frustration.

**T4.1**

- **What Went Well**
In Sprint 3 did we focus on to make our product, the Performance Table, more robust. The previously mentioned bug was fixed to start off which allowed us to concentrate on the CI/CD pipeline, converting to React and finally publishing our product to the frontend.madeinportugal.store. 

- **What to improve**
More different values could be integrated with other teams to ensure it reflects the page and the state of the website. In addition are there still functionalities that might be added such as following and implementing the rules of Authentication to ensure that users can explore our product safely. Also, the product should also include more styling and themes to ensure it inherits the same styling as the rest of the website. 

---

**T5.4**

**Status:**
We did not complete the full scope of planned work this sprint. However, the features that were delivered are **fully functional, stable, and working properly**, marking a shift from previous infrastructure blockers to actual usable value.

---
**What Went Well**

**1. High Stability and Correctness**
Unlike previous sprints where deployment or feature depth was compromised, the work delivered in Sprint 3 is working properly. We prioritized **correctness over speed**, ensuring no immediate rework is required.

**2. Deployment Success**
The deployment issues (process and credit limits) from Sprints 1 & 2 have been resolved. The delivered features are successfully running in the target environment.

---

**What Didn’t Go Well**

**1. Lower Velocity**
We did not achieve the volume of work initially planned. The focus on ensuring stability and finalizing the pipeline meant we had to **reduce our scope** and push some items to the next sprint.

---

**Lessons Learned**

**Quality Over Quantity**
It is better to deliver fewer features that work perfectly than a large number of features that require immediate bug fixing. This sprint proved that slowing down allows us to validate functionality properly.

---

**Overall Summary**
Sprint 3 was a **consolidation sprint**. While we did not deliver as much volume as we wanted, we successfully shifted from the blockers of previous sprints to a state where features are **"working properly."**

The output is smaller than anticipated, but it is **high-quality and dependable**. For the next sprint, the goal is to maintain this stability while gradually increasing our velocity again.