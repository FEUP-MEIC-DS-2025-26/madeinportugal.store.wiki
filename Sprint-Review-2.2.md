# Sprint 1

This sprint had several positive results. Jumpseller became fully operational, and the migration to React was successful. We also built the pipelines sucessfully.

On the other hand, the tests that were built stopped working after the Jumpseller integration, so we will redo them in the next sprint.
We also tried to deploy the API to Google Cloud but couldn’t finish it before the sprint ended. The deployment will continue in the next one.

In the next sprint, we plan to reorganize the repository by moving some environment files, cleaning unused folders, and removing unnecessary files. We also want to make the system easier to run with fewer commands, complete the deployment, and after that, hopefully, improve integration with the other groups' microservices.

# Sprint 2

In this sprint we updated the routes.json to connect our deployment to the main gateway and we initialized the feat/product-page branch in the frontend host repository.

Additionally, we made significant progress on the backend by working on the Pub/Sub system and help integrating the reviews microservice. More microservices from other teams are expected to be integrated in the next phase.

However, this sprint was not without challenges. Progress was slowed by external blockers, including a GitHub Actions outage and unexpected data modifications in the Jumpseller database. We also encountered some problems due to external communication gaps and unclear instructions regarding the main website integration.

# Sprint 3

Sprint 3 was highly productive on the feature development front. We successfully delivered comprehensive test coverage improvements, implemented a dark/light mode feature, and made the reviews' average indicator work. The História field now correctly fetches its content from the Jumpseller, and a fallback mockup was created for products not found, improving user experience.

The split-screen UI development progressed well, and most significantly, various microservices from other teams were integrated like wishlist, product reporting, bundle recommendations, user authentication, chat with vendor, product certification and product customization. These integrations substantially expand the product page's functionality.

However, the sprint revealed timing challenges in the integration process. Microservices integrations were requested to us later than optimal, which compressed the testing window and limited the team's ability to comprehensively identify and address integration issues, creating some frustration.