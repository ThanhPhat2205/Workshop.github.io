---

title: "Week 5 Worklog"
date: 2026-07-20
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
----------------------

### Time:

**From July 20, 2026 to July 24, 2026**

### Week 5 Objectives:

* Begin the development phase of the main components of the Live Auction platform.
* Establish the frontend and backend foundations for the project.
* Implement APIs and basic business logic for the system.
* Develop data models for users, products, auction sessions, and bidding transactions.
* Evaluate the integration of the application with the selected AWS services.
* Maintain code synchronization and coordinate development activities among team members.

### Tasks Completed:

| Day       | Date       | Tasks Performed                                                                                                                                                                                | Reference Materials                                                                                                 |
| --------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Monday    | 20/07/2026 | Set up the project structure, established coding conventions, divided modules among team members, and prepared the development environments for the frontend and backend.                      | Team technical documentation                                                                                        |
| Tuesday   | 21/07/2026 | Developed the user interface components using React/Vite, focusing on authentication screens, product listings, product detail pages, and the auction session display area.                    | [React Documentation](https://react.dev/learn)                                                                      |
| Wednesday | 22/07/2026 | Developed backend endpoints and business logic related to user accounts, products, and auction sessions; also validated requests, input data, and API responses.                               | [FastAPI Documentation](https://fastapi.tiangolo.com/tutorial/)                                                     |
| Thursday  | 23/07/2026 | Analyzed and designed data models for the system's main entities while studying how to organize the data appropriately for Amazon DynamoDB.                                                    | [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| Friday    | 24/07/2026 | Integrated the developed components, tested the complete processing flow between the frontend and backend, documented identified issues, and prepared a list of tasks for further development. | Team source code and testing documentation                                                                          |

### Results Achieved in Week 5:

* Completed the initial codebase structure for the **Live Auction** project.
* Established a common development workflow and a process for coordinating and integrating code among team members.
* Developed initial versions of the following user interface features:

  * User registration and authentication.
  * Product listing.
  * Product detail viewing.
  * Monitoring available auction sessions.
  * Adding and managing products for auctions.
  * Monitoring the status of individual auction sessions.
* Developed foundational APIs for:

  * User account management.
  * Product management.
  * Auction session management.
  * Receiving data from bidding requests.
  * Retrieving bidding transaction history.
* Identified the key data groups that need to be managed:

  * Account information.
  * Product data.
  * Auction session information.
  * Session status and operating time.
  * History and values of submitted bids.
* Established the initial connection between the frontend and backend through the API system.
* Tested basic processing flows and identified areas requiring adjustment during the integration process.
* Studied the approach for deploying backend business logic using **AWS Lambda**.
* Researched data storage and retrieval models requiring fast updates using **Amazon DynamoDB**.
* Identified **API Gateway WebSocket** as a necessary component for transmitting auction session updates in real time.
* Consolidated the identified issues and prepared a list of tasks to be addressed during the following week.
