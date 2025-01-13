## System Requirements

ID | Type | Category | Description | Priority | SDLC status | Related use case
-- | -- | -- | -- | -- | -- | --
1 | BR | - | The app must help reduce the CO2 emissions made by young adults. | Must Have | Validated | -
2 | FR | Profile | The system must allow each user to have a profile. | Must Have | Completed | Manage Profile
3 | FR | Profile | The system must allow each user to access their profile. | Must Have | Completed | Manage Profile
4 | FR | Profile | The system must display the number of challenges completed by the user. | Must Have | Developed | Manage Profile
5 | FR | Profile | The system must display the user’s characteristics in their profile. | Must Have | Tested | Manage Profile
6 | FR | Profile | The system must allow the user to edit their habits when they change. | Should Have | Designed | Manage Profile
7 | FR | Friends | The system should allow the user to add friends. | Could Have | Designed | Manage Friend List
8 | FR | Friends | The system should allow the user to challenge a friend. | Could Have | Raised | Manage Friend List
9 | FR | Friends | The system should allow the user to view their friends list. | Could Have | Designed | Manage Friend List
10 | FR | Friends | The system should allow the user to visit their friend’s garden. | Could Have | Designed | Visualize Garden
11 | FR | Friends | The system should allow the user to accept or decline challenges from friends. | Should Have | Raised | Manage Friend List
12 | FR | Friends | The system should allow the user to view challenges they have completed. | Could Have | Raised | Accesses Challenges
13 | FR | Friends | The system should allow the user to give gifts to friends to help with gardens. | Could Have | Raised | Manage Friend List
14 | FR | Friends | The system should allow the user to visit gardens of all leaderboard users. | Could Have | Designed | Visit Leaderboard
15 | FR | Garden | The system must provide the user access to their garden. | Must Have | Completed | Visualize Garden
16 | FR | Garden | The system should display the user’s garden upon loading. | Should Have | Developed | Visualize Garden
17 | FR | Garden | The system should allow the garden to resize. | Should Have | Removed | Visualize Garden
50 | FR | Garden | The system should allow the user to zoom in/out of their garden. | Should Have | Designed | Visualize Garden
51 | FR | Garden | The system should allow the user to scroll the garden. | Should Have | Designed | Visualize Garden
52 | FR | Garden | The system should allow drag-and-drop placement of items in the garden. | Should Have | Raised | Visualize Garden
58 | FR | Garden | The system could allow weather effects (e.g., sun, clouds, rain) to enhance garden visuals. | Could Have | Raised | Visualize Garden
18 | FR | Shop | The system should allow the user to buy a tree. | Should Have | Developed | Shop for Items
19 | FR | Shop | The system should allow the user to place a tree on a specific spot. | Should Have | Designed | Shop for Items
20 | FR | Shop | The system should display a confirmation message when a tree is purchased. | Should Have | Tested | Shop for Items
21 | FR | Shop | The system must unlock new items in the shop when increasing saved CO2. | Must Have | Validated | Shop for Items
22 | FR | Challenges | The system must display 3 different challenges daily. | Must Have | Completed | Accesses Challenges
23 | FR | Challenges | The system must display the appropriate coins for a challenge's difficulty. | Must Have | Completed | Accesses Challenges
24 | FR | Challenges | The system should display a description of the challenge when opened. | Should Have | Completed | Accesses Challenges
25 | FR | Challenges | The system must update the amount of saved CO2 when a challenge is done. | Must Have | Completed | Track CO2 Savings
26 | FR | Challenges | The system should remove a challenge from the daily list once completed. | Should Have | Completed | Accesses Challenges
27 | FR | Challenges | The system must reward the user with coins upon challenge completion. | Must Have | Completed | Accesses Challenges
54 | FR | Challenges | The system should allow the user to skip a daily challenge. | Could Have | Validated | Accesses Challenges
59 | FR | Challenges | The system could provide educational information about CO2 savings with real-world comparisons. | Could Have | Validated | Information
28 | FR | CO2 | The system must display the amount of CO2 saved by the user. | Must Have | Completed | Track CO2 Savings
29 | FR | CO2 | The system must inform users about the CO2 saved by completing a challenge. | Must Have | Completed | Track CO2 Savings
30 | FR | CO2 | The system could display the total CO2 saved by the user. | Could Have | Completed | Track CO2 Savings
31 | FR | CO2 | The system could compare saved CO2 with real-life examples. | Could Have | Completed | -
32 | FR | Information | The system must provide the user with access to an information section. | Must Have | Completed | Information
33 | FR | Information | The information section must include details about the app. | Must Have | Completed | Information
34 | FR | Leaderboard | The system should include a leaderboard of all users. | Should Have | Designed | Visit Leaderboard
35 | FR | Leaderboard/Friends | The system should include a leaderboard of the user’s friends. | Should Have | Designed | Visit Leaderboard |   |  
36 | FR | Leaderboard | The system must order the leaderboard in descending order. | Must Have | Designed | Visit Leaderboard
37 | FR | Coins | The system must display the user’s coin balance. | Must Have | Completed | -
38 | FR | Notifications | The system should notify the user of friend requests. | Should Have | Validated | Notifications
39 | FR | Notifications | The system should remind users of their challenges through notifications. | Should Have | Validated | Notifications
40 | FR | Notifications | The app should notify users when they are challenged by friends. | Should Have | Validated | Notifications
41 | NFR | System | Authorization and Authentication are out of scope. | N/A | - | -
42 | NFR | System | The system shall support at least two microservices and a gateway. | Must Have | - | -
43 | NFR | System | The tech stack will use SvelteKit for frontend and NodeJS/Express backend. | Must Have | - | -
44 | NFR | Performance | The system shall handle at least 100 concurrent users without degradation in performance. | Must Have | - | -
45 | NFR | Scalability | The system must support scaling up to 1,000 users without architectural changes. | Should Have | - | -
46 | NFR | Maintainability | The system codebase must follow industry standards to ensure easy updates and bug fixes. | Must Have | - | -
60 | NFR | Accessibility | The system must ensure compatibility with assistive technologies (e.g., text-to-speech software). | Must Have | - | -
61 | NFR | Performance | The system must show completed challenges within 4 seconds of submission. | Must Have | - | -
62 | NFR | Usability | The system must provide clear and user-friendly error messages. | Must Have | - | -
63 | NFR | Visual Design | The system must maintain an intuitive and visually appealing interface, avoiding clutter and confusion. | Must Have | - | -
47 | PR | Project | The project is to be completed in three sprints of two weeks. | Must Have | - | -
48 | PR |   | The project builds upon previous Design Thinking outcomes. | Must Have | - | -
49 | PR | Project | The app must return CO2 reduced in the specified format. | Must Have | - | -

## Backlog
### Sprint 1
| **Requirement ID** | **Task** |
| ------------------ | -------- |
| 16                 | Implement a garden-rendering component and integrate it with the user’s saved data. |
| 17                 | Add drag-and-scroll functionality to the garden view using a library or custom code. |
| 51                 | Movement in the garden |
| 22                 | Develop and connect a challenge-fetching mechanism to the daily challenge API or logic. |
| 23                 | Add coins “worth” to the challenge component based on the difficulty level. |
| 24                 | Create a modal or detailed view component to show the challenge description. |
| 59                 | Include impact to the challenges so the CO2 is easy to understand |
| 29                 | Implement a CO2 tracking system and display saved CO2 in the user interface. |
| 31                 | Integrate real-life CO2 comparison data and add a feature to display relatable examples. |
| 32                 | Design an accessible information section and link it from the footer. |
| 33                 | Populate the information section with app-related details and ensure it is user-friendly. |
| 42                 | Create 2 microservices |
| 43                 | Set up the project architecture using SvelteKit for frontend and NodeJS/Express for backend. |
| 46                 | Establish coding standards, linting rules, and code review protocols. |
| 48                 | Review and integrate findings from the Design Thinking phase into the project. |


### Sprint 2
| **Requirement ID** | **Task** |
| ------------------ | -------- |
| 2                  | Build an API endpoint to create a user profile. <br> Design the database schema for storing user profiles. <br> Create a UI for user profile creation. |
| 3                  | Create an API endpoint to fetch user profile details. |
| 4                  | Add a field to the user profile schema to store the number of completed challenges. <br> Create an API method to update and retrieve the number of completed challenges. <br> Add a section in the profile UI to display the number of challenges completed. <br> Integrate logic to fetch and display the count dynamically. |
| 15                 | Ensure consistency with each user. |
| 18                 | Build an API method to handle tree purchase transactions. |
| 20                 | Update the user’s garden and balance when a tree is purchased. <br> Validate the user has enough coins or credits to buy a tree. <br> Implement a "Buy" button that triggers the purchase API. <br> Create an API to manage the placement of trees on specific spots. |
| 25                 | Add logic to calculate and update the CO2 saved in the database. <br> Create an API endpoint to handle CO2 updates. |
| 26                 | Implement a method to mark a challenge as completed. <br> Update the API to remove completed challenges from the daily list dynamically. |
| 27                 | Add a coin reward field to the challenge schema. <br> Update the user’s coin balance upon completion. <br> Create a method to handle rewards distribution. |
| 28                 | Create an API endpoint to fetch the user’s CO2 savings. <br> Add a CO2 savings section to the profile UI. <br> Ensure data consistency in updates. |
| 30                 | Extend the CO2 savings API to fetch global totals. <br> Add logic to calculate the user’s contribution to the total CO2 savings. |
| 37                 | Add a coin balance field to the user profile schema. <br> Create an API endpoint to fetch the user’s coin balance. <br> Display the balance on the UI. |


### Sprint 3
| **Requirement ID** | **Task** |
| ------------------ | -------- |
| 5                  | Add a habit attribute to the system, with the help of which the game will give personalized tasks. |
| 21                 | By increasing the CO2 reduced, the user unlocks new items. |
| 34                 | Create a leaderboard of all users. |
| 36                 | Order the leaderboard from most CO2 saved to least. |
| 41                 | By registering, a new user is created. |
| 42                 | All the microservices should be connected with the gateway. |
| 47                 | The project must be entirely done and functional in 6 weeks. |
| 49                 | We need to use a specific format for the amount of CO2 reduced (decimal numbers). |
| 62                 | Create and connect an error page. |
| 63                 | Create a uniform UI. |

