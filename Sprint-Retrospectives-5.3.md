# Sprint 1

**Planned PBIs**
- Pub/Sub integration for shopping cart operations

- Event-driven cart updates and messaging flow

- Terraform configuration to deploy cart service into the main store project

- Initial Google Cloud infrastructure alignment (topics, subscriptions, IAM)

**Status:**  
Core Pub/Sub functionality and infrastructure definitions were implemented and validated locally. The deployement of the cart was not completed.


**What Went Well**

**1. Solid Technical Progress**
The team successfully integrated Pub/Sub into core shopping cart operations, enabling event-driven communication and decoupling cart logic from downstream consumers.

**2. Successful Prototype-to-Production Transition**
The cart prototype was effectively refactored to align with the main store project standards. 

**3. Great communication between team members**
Team members communicated efficiently during development.

**What Didn’t Go Well**

**1. Deployment and Environment Blockers**
Despite having working code and infrastructure definitions, deployment was blocked due to:
- Unclear ownership of Google Cloud project-level resources
- Limited access to apply Terraform in shared environments

**What Is Still a Problem**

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

**Lessons Learned**

**Infrastructure and Deployment Must Be Planned Early**
Infrastructure and deployment dependencies can become critical blockers. Ownership, access, and approval paths must be clarified at the start of the sprint.

**Overall Summary**
This sprint demonstrated the challenges that come with integrating Pub/Sub and event-driven architectures within a large, multi-team environment. Despite strong technical execution, high code quality, and successful local validation of both application and infrastructure changes, the team faced limitations in achieving full end-to-end delivery due to deployment and coordination constraints. Nevertheless, the sprint established a solid foundation for an event-driven shopping cart service and highlighted key process improvements needed to ensure future sprints can more effectively translate development progress into deployed, production-ready outcomes.

---

# Sprint 2

**Planned PBIs**
- Implementation of core shopping cart features

- Integration of cart page with main application pages

- Enable navigation to the cart page from the home page

**Status:**

Some core cart logic was completed, but several planned features were deferred to Sprint 3 due to technical issues and dependencies on other teams. Deployment and page reachability were not successfully completed.

**What Went Well**

**1. Improved Sprint Focus**
    
Sprint goals were better defined compared to the previous sprint, which helped the team maintain clearer priorities and align development efforts more effectively.

**2. Better Cross-Team Communication**
    
Communication with other teams improved, especially when addressing blockers and integration issues. The team was more proactive in reaching out, which helped clarify constraints and surface problems earlier.

**3. Successful Completion of Core Cart Logic**
    
Despite broader challenges, the team fully implemented and validated key cart functionalities:
- Item quantity modification

- Price calculation logic

- Adding and removing items (locally)

**What Didn’t Go Well**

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

**What Is Still a Problem**

**1. Unclear Integration Responsibilities**
    
It remains unclear how cart-related changes should be coordinated with main page development, including routing, navigation, and shared components.

**2. Deployment Constraints**
    
Limited access and unclear processes for deploying to shared environments continue to block validation and increase the risk of late-stage issues.

**3. Carryover Work Between Sprints**
Due to unresolved dependencies, multiple features had to be carried over to Sprint 3, increasing pressure on future sprint planning.

**Lessons Learned**

Cart functionality cannot be developed in isolation. Integration contracts, ownership, and dependencies with other teams must be clarified early to avoid delays and rework.

**Overall Summary**

This sprint showed improvement in goal definition and cross-team communication, and successfully delivered core shopping cart logic.

However, technical issues, unresolved dependencies, and deployment challenges prevented completion of several planned features and blocked end-to-end validation. Addressing integration clarity, deployment ownership, and task breakdown earlier in future sprints will be key to improving predictability and reducing carryover work.

---

# Sprint 3

**Planned PBIs**
- Cart Operations (View, Modify, Remove)
- Cloud Database Integration & User Fetching
- Checkout Service Implementation & Payment Methods
- Order Review & Confirmation Screens

**Status** 

Cart management features (removing items, fixing database fetch) are Done. However, the broader Checkout flow (Payment methods #176, Order Review #179, Checkout Service #595) remains in the Product Backlog and was not started.

**What Went Well**

**1. Cart Stability & Logic Fixed**

The team successfully resolved critical backend logic. Specifically, "Fixed Cloud Database" (#3) and ensuring the cart "correctly fetches userId from auth service" are marked as Done. This proves the data flow is now working.

**2. Modular Feature Completion**

Breaking down the cart features worked well. Individual components like "Remove Items from Cart" (#850) and "View Cart Summary" (#847) were successfully moved to Done, showing steady progress on the frontend.

**3. Local Deployment Success**

The task "deployment code added into working local cart" (#2) is in the Done column. This confirms that while cloud deployment failed, the containerization/local setup was achieved.

**What Didn’t Go Well**

**1. Checkout Scope Not Touched**

A significant portion of the planned Sprint 3 scope is still sitting in the Product Backlog. This includes:
- "Implement Checkout Service" (#595)

- "Users can review the full order" (#179)

- "Payment methods" (#176) This suggests the sprint was either over-scoped or the team got stuck perfecting the Cart before moving to Checkout.

**2. Epic Management**

The parent Epic "Cart Operations" (#541) is still in the Product Backlog despite its sub-tasks (like #850, #847) being Done. This makes tracking actual progress difficult at a glance.

**What Is Still a Problem**

**1. Disconnect Between Frontend and Backend**

Checkout We have "Checkout implementation" (#1) in the Done column, but "Implement Checkout Service" (#595) is in the Backlog. This implies we might have a frontend button that doesn't actually connect to a working backend service yet.

**2. Deployment Blockers**

Since "Deployment code" (#2) is only "Done" (and not Accepted) and restricted to the local cart, we still lack a live environment to test the integration of these finished cart features.

**Lessons Learned**

Don't Let Perfect be the Enemy of Done We spent the entire sprint perfecting Cart Operations (database fixes, removal logic, viewing summaries) but left zero time for the Checkout Service. In the next sprint, we must prioritize the critical path (getting an order through) over refining the cart UI.

Update Parent Epics We need to keep the board clean. When all sub-tasks (like #850, #849) are done, the parent Epic (#541) should be updated or moved to reflect that progress, rather than sitting in the Backlog.
Overall Summary

The team achieved technical stability in Cart Operations, successfully linking the cloud database and auth services locally. However, we missed the sprint goal regarding the Checkout Service and Payments, which remain in the backlog. The disconnect between the frontend "Checkout implementation" (Done) and the backend "Checkout Service" (Backlog) presents a clear risk that needs immediate attention in the next sprint planning.
