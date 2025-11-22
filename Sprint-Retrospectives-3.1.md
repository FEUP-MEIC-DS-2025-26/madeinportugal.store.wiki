# Sprint Retrospectives

In this page, we will reflect on the team's work during each sprint, documenting what went well, what went wrong, what is still a problem, and a strategy for improvement after each iteration.

## Sprint 1

### What Went Well

Jumpseller Connection: the connection itself went smoothly; however, we encountered issues when retrieving product reviews. The response data containedn inconsistent content, making it incompatible with our database structure and preventing proper population. As a result, these our database and populate had to be corrected and updated manually.


Surprise ML Models: integrating the Surprise service was straightforward. However, because the Jumpseller database contains very few products, we were required to create mock data in order to provide the ML models with a sufficient dataset for training and evaluation.


Frontend: the CSS and overall frontend development progressed well, and we now have several ideas for future sprints to further enhance and optimize the interface, during the integration between the frontend and the API, we faced a few unexpected errors, but we managed to identify and resolve them successfully.


### What Went Wrong
If the Surprise ML Models give no recommended products, it is supposed to give the most popular products. Another group was treating this part (Best Selling Products), so we reached them to understand how they were implementing. We found out that they weren't doing most popular or wither the general best selling products, as they first told us they were only implementing overall best selling (not popular) and by category only. However, later, mid our implementation, they told us they were actually developing what we needed but they will finish at the end of the sprint, slowing us down one issue.

### What is Still a Problem
Since there is no authentication, we are still a bit confused on the following logic for recommendation algorithm.

### Strategy for Improvement
More organization.
More communication with other groups.

### Project Board

#### Beginning of Sprint

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/6c9392c7-af8f-40f7-ae90-4e12adfbac1a" />

#### End of Sprint

During the sprint we had to refine the board and remove the issue [#323](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/323), since we were dependent on the work of another team in order to finalize it. Besides [#323](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/323), which we are waiting for the other team input, we were able to finish all the planned issues.

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/cc5d855c-d188-4d67-98be-aaf144e6adfc" />


