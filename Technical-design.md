## System Architecture

- **Use Case Diagram:**  
  Provides an overview of user interactions with the system. It includes key activities such as managing profiles, completing challenges, purchasing items from the shop, and interacting with the garden and leaderboard.

![image](https://github.com/user-attachments/assets/17a909b4-6b47-4178-bfcd-033d4efb56a9)


- **Architectural Diagram:**  
  Depicts the system's architecture, highlighting the main microservices:  
  - **Challenges Microservice:** Handles daily challenges, including creation, retrieval, and completion tracking. Integrates with the UserProfileComponent for rewards and CO2 savings.  
  - **Shop Microservice:** Manages shop inventory, item purchases, and updates to the user's garden. Connects with the CoinsComponent to handle transactions.  
  - **User Microservice:** Oversees user authentication, profile management, and data retrieval, such as completed challenges, coins, and CO2 stats. 

 
![image1](https://github.com/user-attachments/assets/2802a73b-dbaf-47bf-8238-4a8b70991884)


## Database Design

- **ERD:**  
  Displays the relationships between the data entities in the system. Key entities include Users, Challenges, Items (Shop), and Gardens. Relationships such as many-to-many (e.g., Users and Challenges) are managed with bridging tables for scalability and efficiency.

![ERD drawio](https://github.com/user-attachments/assets/341ddc1b-266b-4fc1-bfca-d76da1eb3c63)


- **Key Features:**  
  - **Normalization:** The database is normalized to reduce redundancy and improve data integrity, ensuring efficient query performance.  
  - **Shared Database Strategy:** A centralized database is used, allowing multiple microservices (Challenges, Shop, User) to access and manage data seamlessly. This approach simplifies data handling and ensures consistency across the system.


## Sprint 1
### Shop Use case specifications
| **Use case name**                   | Purchase Item in the Shop |
| ------------------------------------ | -------------------------- |
| **Requirements IDs in relation**    | 18, 20                     |
| **Actor(s)**                         | User, System               |
| **Summary description**              | The user accesses the shop, selects an item, and attempts to purchase it. The system validates the user's coin balance, and if sufficient, the item is added to their inventory or garden. |
| **Priority**                         | Medium                     |
| **Status**                           | In development             |
| **Pre-condition**                    | The user must be logged in and have access to the shop. Items must be available in the shop. |
| **Post-condition**                   | If successful, the item is added to the user's inventory and displayed in their garden. If unsuccessful, an error message is displayed indicating insufficient coins. |
| **Basic path**                       | 1. User accesses shop. <br> 2. User tries buying an item. <br> 3. User has enough coins. <br> 4. Item is added to the garden. |
| **Alternative paths**                | 1. User accesses shop. <br> 2. User tries buying an item. <br> 3. User does not have enough coins. <br> 4. The user is alerted of the issue. |
| **Business rules**                   | 1. The user's coin balance must be checked before completing the purchase. <br> 2. Only available items can be added to the inventory. |
| **Non-functional requirements**     | 1. The system should respond within 2 seconds when validating the coin balance 99% of the time. <br> 2. The error message must be clear and user-friendly. <br> 3. The system should ensure secure and accurate coin balance calculations. |


### Shop Activity Diagram
![shop-a](https://github.com/user-attachments/assets/6906c1d2-c175-43f7-8478-fa15549f227e)

### Shop Data flow diagram
![shop-d](https://github.com/user-attachments/assets/69e718aa-712f-45ba-90f6-e087fa3fcdc7)


### Challenges Use case specifications
| **Use case name**                     | Manage and Complete Daily Challenges |
| -------------------------------------- | ------------------------------------- |
| **Requirements IDs in relation**      | 25, 26, 27, 54                       |
| **Actor(s)**                           | User, System                         |
| **Summary description**                | The system ensures the user always has 3 daily challenges available. The user selects one challenge, reviews the details (including CO2 emissions), and either completes it or exits. Upon completion, coins are rewarded, and the challenge is removed. The system 24 hours later checks for the completed challenges and adds new ones to the user to make sure it has 3 daily ones. |
| **Priority**                           | High                                 |
| **Status**                             | In development                       |
| **Pre-condition**                      | The system must have a list of challenges available to assign to the user. |
| **Post-condition**                     | If successful, the system confirms the completion of the challenge, rewards the user with coins, and generates a random number of challenges daily to replace the completed ones. If unsuccessful, the user returns to the garden without any changes. |
| **Basic path**                         | 1. User observes the 3 daily challenges. <br> 2. User selects one of the challenges. <br> 3. User sees the description (including CO2 emissions) of the selected challenge. <br> 4. User completes the challenge. <br> 5. Coins and saved CO2 are added to the user and the challenge disappears. |
| **Alternative paths**                  | 1. User observes the 3 daily challenges. <br> 2. User selects one of the challenges. <br> 3. User sees the description (including CO2 emissions) of the selected challenge. <br> 4. User does not complete the challenge. |
| **Business rules**                     | 1. The system must ensure the user always has 3 available challenges every 24 hours. <br> 2. Coins are only rewarded if the challenge is successfully completed. <br> 3. Challenge details, including CO2 emissions, must be clearly displayed. <br> 4. If challenge is completed, challenge is shown as completed to the user. |
| **Non-functional requirements**       | 1. The user interface should be intuitive and user-friendly when viewing and selecting challenges. <br> 2. The system must ensure accurate coin rewards and seamless challenge replacement. <br> 3. When the user completes any challenge, the completed challenge must be shown as completed in 4 seconds. |


### Challenges Activity Diagram
![chal-a](https://github.com/user-attachments/assets/0d8b3116-5027-4040-9a2c-af3c5e0b2640)

### Challenges Data flow diagram
![chal-d](https://github.com/user-attachments/assets/0ff43603-1a5a-493d-a2ce-589e5cf03f1e)



## Sprint 2
### User Use case specifications
| **Use case name**                     | User interaction with the application |
| -------------------------------------- | ------------------------------------- |
| **Actor(s)**                           | User, System                         |
| **Summary description**                | The user can move through the garden, zoom in zoom out and place items. |
| **Priority**                           | High                                 |
| **Status**                             | In development                       |
| **Pre-condition**                      | Having registered                     |
| **Post-condition**                     | Reducing C02                          |
| **Basic path**                         | 1. User accesses their account. <br> 2. User accesses garden. <br> 3. User completes challenges. <br> 4. User gains coins. <br> 5. User buys items in the shop. <br> 6. Garden gets upgraded. <br> 7. User reduces their C02 emissions. |
| **Alternative paths**                  | The user views the garden but doesn’t interact with it. |
| **Business rules**                     | 1. User has an account. <br> 2. User has challenges. <br> 3. User has garden. |
| **Non-functional requirements**       | The garden should always be accessible. <br> The challenges should always be accessible. <br> The shop should always be available. |


### User Activity Diagram
![user-a](https://github.com/user-attachments/assets/176ce5db-e0f0-4607-bf68-e1a8ed4f5a28)

### User Data flow diagram
![user-d](https://github.com/user-attachments/assets/a19b06a6-001b-4ea2-bb71-3b9657087fc6)



## Sprint 3
### Leaderboard Use case specifications
| **Use case name**                     | Leaderboard                        |
| -------------------------------------- | ----------------------------------- |
| **Requirements IDs in relation**      | 34, 36                              |
| **Actor(s)**                           | User                                |
| **Summary description**                | The leaderboard displays the ranking of all the users based on the amount of C02 they have saved so far. |
| **Priority**                           | Medium/Low                          |
| **Status**                             | Completed                           |
| **Pre-condition**                      | Having registered                   |
| **Post-condition**                     | Reducing C02                         |
| **Basic path**                         | 1. User accesses their account. <br> 2. User accesses the leaderboard. <br> 3. The leaderboard is displayed in descending order based on the amount of C02 saved. <br> 4. The user views his position on the leaderboard. |
| **Alternative paths**                  | If there is no data available, the leaderboard won’t display any information. |
| **Business rules**                     | 1. User has an account. <br> 2. User can access the leaderboard. <br> 3. User can be displayed on the leaderboard. |
| **Non-functional requirements**       | Leaderboard should always be accessible. <br> Leaderboard should always update based on the C02 saved from all the users. |


### Leaderboard Activity Diagram
![lead-a](https://github.com/user-attachments/assets/fa6b3698-732a-47c1-b007-d6e74db25006)

### Leaderboard Data flow diagram
![lead-d](https://github.com/user-attachments/assets/c15aa822-5908-453f-a99a-a5b066d7e2ff)


**Data flow diagram Legend**
![dfd](https://github.com/user-attachments/assets/bb45a2f2-8b3d-44ba-bd10-b055f91bf241)
