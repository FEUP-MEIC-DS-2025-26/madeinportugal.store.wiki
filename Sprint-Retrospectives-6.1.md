## Sprint 1

### 🔄 Sprint Retrospective
#### What went well ?
- The team was able to complete almost all the planned work for this sprint.
- Collaboration and communication within the team remained strong, helping us move tasks forward efficiently.
- Our microservice is already running on the cloud and can be accessed by every team if they need to test integration with it.
#### What went wrong ?
- There was a slight delay in some tasks due to the need to restructure our architecture.
- Adjusting our system to align with Google Pub/Sub’s recommendations took more time than initially anticipated.
#### What puzzles us ?
- How we can better estimate the time required for architectural changes in future sprints.
- How to coordinate with other teams more efficiently to integrate our microservice with theirs.
- How to use Google Pub/Sub’s topic-publishing features to provide other groups with access to our topics in a systematic and simple way.
#### What are we going to do to improve?
- Allocate time for integrations with other teams' microservices.
- Review and refine our estimation process to account for potential restructuring or unexpected dependencies.

### 😊 Happiness Meters:

<img width="954" height="279" alt="image" src="https://github.com/user-attachments/assets/d0823916-2355-4c64-b880-778d28870cf6" />

## Sprint 2

### 🔄 Sprint Retrospective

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

### 😊 Happiness Meters:

<img width="954" height="279" alt="image" src="https://github.com/user-attachments/assets/8bdacb6a-2409-479e-9604-6981c4853e51" />

## Sprint 3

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


