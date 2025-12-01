
# Sprint #1
## NOTE: please include your text here, not in a linked page, to make all text easier to reach...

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

# Sprint #2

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

**T7.4.**

* **What Went Well**

- Tasks were more evenly spread between group members, leading to more productivity as a whole;
- Pub/Sub was finished and integration with another team's work went smoothly;

* **What Went Wrong**

- Deployment still prooved difficult, many errors and bugs;
- Github actions were non functional for a period during production;
- Changes in how front ends should be built made our "NEXT" based front end unusable;

What are we going to do to improve?

- Not leave the merge of our features to the last few days, to have more time to fix issues with the deployment;

# Sprint #3
