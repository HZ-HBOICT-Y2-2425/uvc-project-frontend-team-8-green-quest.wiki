# CIN Documentaton

## Learning outcome 2

###  Achieve manageability of your software project releases by choosing a branching model and corresponding workflow. 

#### 1.1 - Pull-requests are used to add new software to the main repository
We used pull-requests (PRs) to integrate new software into the main repository. To ensure clarity and organization:
* PR names were clear and descriptive, making it easy to identify the purpose of each PR (e.g., `Fixed the path for images ` or `Challenge and shop API`).
* Every PR was reviewed by team members to ensure code quality and collaboration.
* PRs were only merged after receiving approval and completing all required reviews.

<img width="1516" alt="Screenshot 2024-12-04 at 10 14 08" src="https://github.com/user-attachments/assets/f334a0c9-f6b7-482c-9aa3-4112034c95b3">

#### 2.1 - A branching model exists that supports collaboration between team members.
We used a branching model that allowed us to collaborate effectively as a team.
1. **Task-Specific Branches**: 
We created branches for specific tasks or features, such as `fix_databases` and `fixToShop`, so team members could work independently without impacting the main branch.
2. **Collaborative Sub-Branches**:
For larger features, we created sub-branches for individual tasks under the main branch
3. **Pull Requests and Reviews**:
We submitted pull requests for each branch, assigning team members to review and approve them before merging. This ensured code quality and allowed for collaborative feedback.
4. **Conflict Management**:
We regularly pulled updates from the main branch into feature branches to resolve conflicts early and ensure smooth merging.

<img width="1594" alt="Screenshot 2024-12-04 at 10 16 04" src="https://github.com/user-attachments/assets/9745f9b9-d01e-4ab2-9de2-fddaf69cdaf3">

#### 2.2 - The branching model supports multiple feature development.
1. **Main Branch**: This is the primary development branch where ongoing work is integrated.
2. **Feature Branches**: For each new feature, a separate branch is created from the main branch. If multiple team members are working on a feature, they create sub-branches from the feature branch (e.g., MAIN -> FEATURE-BRANCH -> FEATURE_TASK).
3. **Releases Branch**: This branch contains the latest stable releases of the software. At the end of each sprint, the main branch is merged into the release branch.
4. **Hotfixes Branch**: If changes are needed in a release, a hotfix branch is created, merged back into the release branch.

![image](https://github.com/user-attachments/assets/c505e662-2d4a-462c-ab24-05c090dc4b5c)

#### 2.3 - The branching model supports multiple releases.
We manage releases with a structured branching model:
* **Main Branch**: This is where we develop and integrate all features.
* **Feature Branches**: For each feature, we create separate branches from the main branch. If multiple team members collaborate, they create sub-branches (e.g., `MAIN` -> `FEATURE-BRANCH` -> `FEATURE_TASK)`.
* **Releases Branch**: At the end of each sprint, we merge the main branch into the releases branch, which holds the latest stable version of the software.
* **Hotfix Branches**: When fixes are needed for a release, we create a hotfix branch. Once the issue is resolved and tested, the hotfix is merged into the releases branch.
This approach ensures the latest stable release is always available while supporting feature development and quick fixes.

#### 2.4 - The branching model supports a hotfix scenario (on released software).
The branching model allows us to create a hotfix scenario since every sprint we create a new branch called `release` branch, in which we release the project for that sprint, this allows us, if there are any problems, to create an `hotfix` branch out of that one to fix a small bug or issue with the project.

#### 3.1 - Other branching models/workflows are useful as well but did not fit the teams way of working (elaborate on the difference).
While discussing our team's approach to releases, we were indecisive between creating a release branch for every sprint or using 'main' as our release branch. However, we decided to go with the workflow where 'release' serves as our release branch. Although it might seem more logical to use 'main' as a release branch, it could lead to complications because 'main' would only be updated at the end of each sprint. This could be problematic if developers create branches from 'main' assuming it reflects the most updated and developed code.

## Learning outcome 3

### Design a deployment pipeline that runs a[n existing open source] software application and generates an automatic build. 

#### 1.1 - A suitable development pipeline is chosen for the application.'
We chose GitHub Actions because it provides seamless integration with Git repositories, supports automation for CI/CD processes, and includes built-in support for `Node.js` applications.
This pipeline ensures an automatic build is triggered for every push, helping maintain consistent code quality and functionality.

<img width="1299" alt="Screenshot 2024-12-04 at 10 24 28" src="https://github.com/user-attachments/assets/32983ffe-0267-4ff8-ae43-4ff1e9714e48">



#### 1.2 - A suitable development pipeline is chosen for the application.
Our pipeline is configured to trigger an automatic build on every push to the repository. For example, a push to the release branch initiates the following steps:

1. **Checkout Code**: The pipeline pulls the latest code from the repository.
Set up Environment: It sets up a Node.js environment (version 16).
Install Dependencies: All required packages are installed using npm install.
2. **Run Linter**: Code quality is checked using a linter.
3. **Build Application**: The application is built using npm run build.
4. **Run Tests**: Tests are executed using npm test.
This automation ensures consistency and reliability in the build process, while also providing immediate feedback on any issues.

<img width="584" alt="Screenshot 2024-12-04 at 10 25 57" src="https://github.com/user-attachments/assets/d704c2ec-b938-4b13-8b28-858525a0185c">

#### 2.1 - Developers are informed when a build fail.
Our pipeline is configured to notify developers immediately when a build fails. In this example, the pipeline logs the error ("Build failed!") and displays it in the GitHub Actions interface. This provides developers with instant feedback to identify and address issues efficiently

<img width="394" alt="Screenshot 2024-12-04 at 10 27 36" src="https://github.com/user-attachments/assets/c8439fd6-66b8-4b00-87f7-4bc23f9b6ea5">

#### 2.2 - The development pipeline produces working software .
The pipeline ensures that every code push produces working software through the following steps:
1. **Trigger**: When the code is pushed to the `release` branch, the pipeline is automatically executed.
Jobs: The tests are built and run on an Ubuntu Linux virtual environment.
3. **Steps**:
* **Step 1**: Checkout code.
* **Step 2**: Set up Node.js environment.
* **Step 3**: Install dependencies.
* **Step 4**: Run Linter to enforce code quality.
* **Step 5**: Set up Docker for containerization.
* **Step 6**: Install Docker Compose for multi-container orchestration.
* **Step 7**: Build Docker Compose services.
* **Step 8**: Start services for testing.
* **Step 9**: Run tests to ensure functionality.
* **Step 10**: Tear down services after testing.
![image](https://github.com/user-attachments/assets/cfd3d5b8-d420-4f9b-bc54-266f98825b5c)
![image](https://github.com/user-attachments/assets/fb1c96b4-9ec5-49a9-ab68-71113b18875d)
![image](https://github.com/user-attachments/assets/f1ee2835-801e-441c-8f35-643fbf44b197)
This process ensures that every code push results in a functional and reliable build that passes all required quality checks.

#### 2.3 - The operation of the pipeline is made, clear by means of a UML sequence diagram.
The UML sequence diagram illustrates the key steps in our CI/CD pipeline:
1. **Trigger**: The pipeline starts when a developer pushes code to the `release`branch.
2. **Code Checkout**: The pipeline retrieves the latest code from the repository using the `actions/checkout@v3` step.
3. **Set Up Environment**: A Node.js environment (version 16) is set up for the build process.
4. **Install Dependencies**: All required packages are installed using `npm install`.
5. **Run Linter**: The pipeline checks code quality using `npm run lint`. If the linter fails, the developer is notified of the issues.
6. **Build Application**: The application is built using `npm run build`.
7. **Run Tests**: Tests are executed to ensure application functionality. If tests fail, the developer is informed.
8. **Deployment**: If all steps pass successfully, the application is deployed to production
The diagram highlights how failures are reported back to developers at each stage, ensuring immediate feedback and maintaining the quality of the software.
<img width="1048" alt="Screenshot 2024-12-05 at 14 31 11 1" src="https://github.com/user-attachments/assets/d5e148a6-494d-4b5f-a2bd-4533202e9416" />


#### 2.4 - (containerization is applied) the software code is packaged, tested, and deployed with all the required dependencies e.g. using Docker
We use Docker to deploy our code. All the code is packaged and tested during the pipeline. All the required dependencies are added. You can see this from the photo of the pipeline added in the section 2.2

#### 3.1 - Environmental parameters are managed separately.
In this project, we ensured that environmental parameters were managed separately from the application code to enhance security and maintainability. Sensitive information, such as the `JWT_SECRET`, was stored in a `.env` file, as seen in the image above, where the secret is securely defined using a randomly generated value. This file was excluded from version control by adding it to the `.gitignore` file, ensuring that it would not be exposed in the repository, as shown in the image above. To access these parameters dynamically, we used the `dotenv` package, allowing the application to load the secret during runtime without hardcoding it into the codebase. The application securely references the `JWT_SECRET` using process.env.JWT_SECRET, as seen in the image above, when generating JSON Web Tokens. By following these practices, the project adheres to best practices for managing environmental parameters, ensuring flexibility, scalability, and security across development and deployment environments. 

![3 1 env](https://github.com/user-attachments/assets/ac635aa2-475b-4629-b0cc-55f921f6f9c0)
![3 1 env being in git ignore](https://github.com/user-attachments/assets/0b875a73-4d92-4429-b408-6d14ad556269)
![3 1 env being used](https://github.com/user-attachments/assets/15209db4-274b-40c4-8edd-fa96bf8e50d5)



## Learning outcome 4

### Proof your solution by performing a complete release from a change in code that generates corresponding executables executing all the steps of a release management cycle. 

#### 1.1 - The software is released to the end user.

We maintain a dedicated `release` branch where all the finalized and working versions of the software are stored. Each release in this branch reflects tested and functional features, ensuring the end user receives a reliable product. The `release `branch allows for controlled deployment and smooth updates for users.

#### 1.2 - Every release is based on well formatted user stories.

All releases are tied to well-documented user stories, which are tracked in our project management system. These stories include detailed descriptions, acceptance criteria, and clear objectives. You can find the complete list of user stories for our project [Here](https://github.com/orgs/HZ-HBOICT-Y2-2425/projects/1)

This ensures that each release addresses specific user needs and requirements, aligning with project goals and improving end-user satisfaction

#### 1.3 - Sprint planning is being held.

We can show again the github with all the tasks that are left. Also our calendar on outlook proves that we are planning ahead with all the stand-ups we have allocated.

Sprint planning sessions were held before the start of each sprint. During these meetings, tasks were prioritized, and specific goals were set based on the available resources and timeline. This structured approach ensured that all team members were aligned on the objectives and contributed effectively to each sprint.

#### 1.4 - Smoke test is being held.

After each release, the software undergoes smoke testing to ensure basic functionality. Smoke testing verifies that critical components of the application are working as expected before further testing or deployment.

We implemented an automated smoke testing script, as shown below:


**Description of the Process**:

1. The script sends a GET request to the application (deployed at `http://localhost:5173`).
2. If the response status code is `200`, it confirms that the application is running successfully.
3. If the status code is unexpected or the request fails, the script logs an error and exits the process with a failure code.

**Additional API Smoke Test**:
The following code checks the health of the deployed API:

<img width="527" alt="Screenshot 2024-12-04 at 10 53 54" src="https://github.com/user-attachments/assets/dd969f19-7045-4d1d-8d38-bac0983e946c">

**Purpose**:
These scripts ensure the stability of the application and its APIs by catching major issues early in the deployment cycle. Smoke testing provides a reliable first line of defense, ensuring that only functional builds proceed to further testing or deployment.



#### 2.1 - A feature release has been realised.
For this part we can say that we have a branch for the release and whenever we have another release, we update that branch with a different tag. 

#### 2.2 - An overview exists of all released user stories.
We maintained an overview of all user stories linked to specific releases. This overview helps trace which features and bug fixes were included in each version.
[Release](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-8-green-quest/releases/tag/v1.0.0)

#### 2.3  - This is a table containing all of the user stories that have been completed throughout this project:

Sprint | ID | User Story
-- | -- | --
1 | 1 | As a user, I want the garden component to load with my saved data.
1 | 2 | As a user, I want my garden layout to display correctly on different screen sizes.
1 | 3 | As a user, I want the app to fetch 3 challenges daily.
1 | 4 | As a user, I want challenges to refresh automatically every 24 hours.
1 | 5 | As a user, I want the challenge card to show the coin value clearly.
1 | 6 | As a user, I want challenges sorted by difficulty level in the UI.
1 | 7 | As a user, I want a modal to display detailed information about a challenge.
1 | 8 | As a user, I want the challenge description to be accessible via a button.
1 | 9 | As a user, I want the system to calculate CO2 savings for each completed challenge.
1 | 10 | As a user, I want CO2 savings to update in real-time after completing a challenge.
1 | 11 | As a user, I want real-life examples for CO2 savings to include relatable comparisons.
1 | 12 | As a user, I want examples of CO2 savings to vary across different categories (e.g., transportation, energy).
1 | 13 | As a user, I want the information section to include FAQs.
1 | 14 | As a user, I want the information section to include a guide on how to use the app.
1 | 15 | As a user, I want the app’s mission and goals clearly explained in the information section.
1 | 16 | As a user, I want the information section to provide details about how CO2 savings are calculated.
1 | 17 | As a developer, I want to create a user profile microservice.
1 | 18 | As a developer, I want to create a challenge management microservice.
1 | 19 | As a developer, I want to set up the frontend framework using SvelteKit.
1 | 20 | As a developer, I want to set up the backend framework using NodeJS and Express.
1 | 21 | As a developer, I want linting rules integrated into the codebase.
1 | 22 | As a developer, I want a code review process established for all commits.
1 | 23 | As a project team, we want user feedback from the Design Thinking phase integrated into the requirements.
1 | 24 | As a project team, we want mockups from the Design Thinking phase reviewed and adapted for the final app.
1 | 25 | As a user, I want the educational information in challenges to include simple explanations.
1 | 26 | As a user, I want CO2 savings information to be presented with engaging visuals.
2 | 27 | As a user, I want a form to create my profile.
2 | 28 | As a user, I want the app to validate my profile information during creation.
2 | 29 | As a user, I want a secure way to access my profile.
2 | 30 | As a user, I want to view all my profile details.
2 | 31 | As a user, I want the number of completed challenges displayed in my profile header.
2 | 32 | As a user, I want the number of completed challenges updated dynamically.
2 | 33 | As a user, I want my garden view to load instantly.
2 | 34 | As a user, I want consistent visuals for my garden across devices.
2 | 35 | As a user, I want a shop UI to browse items like trees.
2 | 36 | As a user, I want the app to show the price of each item in the shop.
2 | 37 | As a user, I want a confirmation message to include the purchased item's details.
2 | 38 | As a user, I want a confirmation message to include the updated coin balance.
2 | 39 | As a user, I want the CO2 savings tracker to update after every challenge completion.
2 | 40 | As a user, I want the tracker to show my total savings for the day.
2 | 41 | As a user, I want completed challenges to disappear from my list immediately.
2 | 42 | As a user, I want a notification confirming the challenge was completed.
2 | 43 | As a user, I want my coin balance to increase when I complete a challenge.
2 | 44 | As a user, I want a notification for the coins I earned from completing a challenge.
2 | 45 | As a user, I want my CO2 savings to be visible on my profile dashboard.
2 | 46 | As a user, I want the CO2 savings data to be updated in real-time.
2 | 47 | As a user, I want to compare my CO2 savings with global totals.
2 | 48 | As a user, I want to see a visual representation of my contribution to global savings.
2 | 49 | As a user, I want my coin balance displayed prominently on the profile page.
2 | 50 | As a user, I want the coin balance to update dynamically after transactions.
3 | 51 | As a user, I want to edit my habits in my profile.
3 | 52 | As a user, I want the system to recommend challenges based on my habits.
3 | 53 | As a user, I want items in the shop to unlock after certain CO2 milestones.
3 | 54 | As a user, I want notifications when new items are unlocked.
3 | 55 | As a user, I want a leaderboard showing all users ranked by CO2 savings.
3 | 56 | As a user, I want the leaderboard to update weekly.
3 | 57 | As a user, I want the leaderboard sorted in descending order by CO2 savings.
3 | 58 | As a user, I want my position highlighted in the leaderboard.
3 | 59 | As a user, I want my profile to be created automatically during registration.
3 | 60 | As a user, I want default profile settings to be applied during registration.
3 | 61 | As a developer, I want microservices connected through a gateway.
3 | 62 | As a developer, I want API endpoints routed efficiently via the gateway.
3 | 63 | As a project team, we want the app to be fully functional within 6 weeks.
3 | 64 | As a user, I want CO2 savings displayed in a standard decimal format.
3 | 65 | As a user, I want error pages to display clear messages for common issues.
3 | 66 | As a user, I want the app’s interface to be visually consistent and intuitive.
3 | 67 | As a user, I want the app to provide visual feedback for completed actions.
3 | 68 | As a developer, I want automated tests to validate all core functionalities.
3 | 69 | As a user, I want to track my daily challenge streaks.
3 | 70 | As a user, I want notifications reminding me to complete daily challenges.
3 | 71 | As a user, I want to earn badges for significant milestones.
3 | 72 | As a user, I want a summary of my achievements displayed on my profile.


In this link you can find the same information in the backlog:
[Link](https://github.com/orgs/HZ-HBOICT-Y2-2425/projects/1)

#### 2.4 - The new software is tested locally.
 
As part of the development process, the new software was thoroughly tested in a local environment to validate its functionality and ensure system integrity. During the testing phase, the following actions were performed:
 
1. **Setup**: The software was configured and deployed on a local testing environment that mimicked the production setup.
2. **Test Scenarios**: Comprehensive test cases were executed, covering key functionalities, user interactions, and edge cases as outlined in the design document and sprint reports.
3. **Results**: The tests confirmed that the core functionalities operated as expected, with no major defects. Minor issues identified were documented in CIN and addressed promptly.
 
This step verified the readiness of the software for further testing and deployment stages.

#### 2.5 - A release has been rolled-back to an earlier stable version
We rolled back from Release 3.0 to Release 2.0 to perform some testing.
The rollback was implemented seamlessly using Git, ensuring that the team could safely revert to the earlier state while preserving the integrity of the project. The CI/CD pipeline automatically deployed Release 2.0 after the rollback, allowing for quick validation and further testing.
 
![image](https://github.com/user-attachments/assets/f576934b-2563-4107-bf5a-f9cb7579a308)
 
By maintaining proper version control and tagging, the rollback process was efficient and demonstrated the importance of having stable backups for each release. This process ensured that the project could recover from issues or uncertainties in the latest release without disrupting the development workflow.


#### 2.6 - A hotfix release has been realized.

We realised a hotfix because we accidentally put some merging conflicts in the release branch.
This was achieved by creating a hotfix branch to resolve the issues without disrupting the ongoing development process.

The process included:

1. **Identifying the Issue**: The merge conflicts in the package.json file were discovered during the build and testing phase.
2. **Creating a Hotfix Branch**: A dedicated branch was created to isolate and fix the merging conflicts.
3. **Fixing the Issue** : The conflicting lines in package.json were resolved, ensuring compatibility and stability.
4. **Testing the Fix** : The hotfix branch was tested locally and verified in the pipeline to confirm the resolution.
5. **Merging Back**: After testing, the hotfix branch was merged back into the release branch and deployed.

This hotfix demonstrated the importance of efficient version control and highlighted the team’s ability to quickly address issues while maintaining the stability of the release branch.

![image](https://github.com/user-attachments/assets/b36a968f-ea15-438f-945a-256e862338e3)


#### 2.7 - Project documentation is updated for every release (to support onboarding a new developer/tester)
For every release, we create a sprint report that summarizes all the work completed during the sprint. 

1. Completed Features and User Stories:
* Highlights the new functionalities and user stories that were implemented during the sprint.
* Links specific changes to their associated tasks or stories for traceability.
2. Bug Fixes and Improvements:
* Lists resolved issues and enhancements introduced in the release.
3. Technical Details:
*Includes any relevant technical adjustments, such as database updates, API changes, or refactored code.
4. Release Version:
* Tags the release (e.g., v3.0.0) to ensure proper versioning and reference.
![image](https://github.com/user-attachments/assets/ac5f5cb6-f734-4f55-a384-2d154daabeb5)

This sprint report is included with every release to ensure the team has a clear understanding of what has been achieved and how it impacts the project. It serves as a key piece of project documentation, aligning with best practices in release management.




#### 2.8 - The new software is tested with the end user (acceptance test).

![image](https://github.com/user-attachments/assets/d8978cad-a148-4a26-9d83-b6d08e890cd8)

In our sprint report we always include our test with users. This test is always done on the second Wednesday of the sprint with 3 end users.

#### 3.1 - A (release schedule) planning is made for the long run, co-ordinated with the end user and developers.

Every friday during the second week of each sprint we had a specific meeting in which we would create our release branch and release our current version of the project.
In the image below we can see an example of that for release 3.0.0 that happened during sprint 3.
![Release schedule](https://github.com/user-attachments/assets/cfae53fd-21bb-4d9f-935d-81942c257481)


## Learning outcome 5

### Guarantee software quality by enabling quality tools and executing unit tests.

#### 1.1 - Unit tests are executed locally inside the IDE.

![image](https://github.com/user-attachments/assets/9b6a707b-9589-4501-aa54-236a57fc2937)

This screenshot demonstrates that unit tests are executed locally within the IDE (Visual Studio Code). The terminal output shows that the tests for various services have been successfully run, with all 19 tests passing. This confirms that the testing process is integrated into the local development environment, allowing for quick and efficient testing of the code before deployment.

#### 2.1 - Unit tests are automatically executed inside the development pipeline.

![2 2 2](https://github.com/user-attachments/assets/dd474e72-6a36-4268-9735-43c8318f2185)
![2 2 1](https://github.com/user-attachments/assets/fe6c9972-b5a6-44c5-b8fe-8dbd5d7888d9)

The main.yml file shows the steps where the unit tests are triggered after the Docker services are started. The various services (such as microservice, apigateway, challenges-api, and shop-api) are automatically tested using docker-compose exec commands, indicating that the tests are automatically executed as part of the pipeline. This setup ensures that unit tests are executed whenever there is a new push to the release branch, as part of the CI/CD pipeline.

#### 2.2 - A linter is added to the pipeline and adjusted .

![2 2 1](https://github.com/user-attachments/assets/fe6c9972-b5a6-44c5-b8fe-8dbd5d7888d9)

The pipeline includes a dedicated step to run a linter, as shown in the main.yml file. The step, named "Run Linter," executes the command npm run lint, ensuring that code quality is maintained by automatically checking for linting issues before any deployment. This integration of the linter into the pipeline not only guarantees consistent code formatting but also provides an automated way to catch potential coding errors early in the development process.

#### 2.3 - An advanced static code analysis tool is run by CI pipeline .

![image](https://github.com/user-attachments/assets/de8ab150-008f-43b7-81cb-023eca303180)

![image](https://github.com/user-attachments/assets/ae219235-c62f-4a96-9004-7a94500c2787)

![image](https://github.com/user-attachments/assets/93addfe0-d1aa-4832-a5f9-7a3343638e79)

The pipeline includes dedicated steps to ensure code quality, focusing on code smells, cyclomatic complexity, and code coverage. We have enhanced this process by integrating a linter that identifies errors and warnings in the code while also providing detailed insights into cyclomatic complexity. Additionally, the integration of code coverage highlights the portions of the codebase tested, offering a clear view of test coverage just before deployment.
