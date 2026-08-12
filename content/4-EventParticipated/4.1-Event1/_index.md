---

title: "AgentForge Deep Dive – Day 1"
date: 2026-07-21
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
----------------------

# AgentForge Deep Dive – Day 1

## 1. Introduction to the Event

**AgentForge Deep Dive** is a workshop program focused on exploring and developing **Agentic AI** systems that can be applied in real-world environments. The program centers around **Amazon Bedrock AgentCore**, combining foundational knowledge with hands-on practical exercises.

![Event Overview](/images/4-EventParticipated/4.1-Event1/02_event.jpg)

*AgentForge Deep Dive event poster*

The key difference between a conventional chatbot and an AI Agent lies in their ability to perform tasks. A chatbot mainly receives questions and generates responses based on the provided information, whereas an Agent can analyze objectives, develop plans, select appropriate tools, retrieve information, and perform the necessary actions to complete a task.

![AgentForge Deep Dive Introduction](/images/4-EventParticipated/4.1-Event1/01-agentforge-introduction.png)

*Speakers introducing the AgentForge Deep Dive program*

The program follows a combination of **theory and hands-on practice**. Participants are introduced to important concepts related to Agentic AI and then directly prepare the development environment, build an Agent, and explore how to deploy an Agent on AWS.

## 2. Overall Program Content

AgentForge Deep Dive is conducted over three days, with the content gradually expanding from fundamental concepts to deployment, optimization, and security of Agent systems.

### Day 1 – Introduction to Agentic AI

The first day focuses on fundamental knowledge and the core components of Amazon Bedrock AgentCore, including:

* An overview of Agentic AI and how an AI Agent operates.
* Introduction to Amazon Bedrock AgentCore.
* Exploring AgentCore Runtime, Gateway, and Identity.
* Building a simple AI Agent.
* Connecting an Agent to external tools and data sources.
* Becoming familiar with the Agent deployment process on AWS.

### Day 2 – Extending Agent Capabilities

According to the program roadmap, the second day focuses on components that help Agents operate more effectively in real-world environments:

* AgentCore Memory.
* AgentCore Evaluations.
* AgentCore Observability.
* AgentCore Registry.
* AgentCore Tools.
* Monitoring and evaluating Agent performance.
* Using memory to improve personalization.

### Day 3 – DevOps and Security

The final day expands into topics related to operating and securing Agent systems:

* Applying AgentCore to DevOps workflows.
* Designing and developing Agentic Systems.
* Using AgentCore Policy to control tool invocation.
* Performing advanced hands-on labs.

During my participation in the program, I focused on completing **Day 1**. Therefore, the content of Day 2 and Day 3 was mainly introduced through the program roadmap and was not directly practiced by me.

# 3. Fundamental Knowledge of Agentic AI

## 3.1. The Concept of Agentic AI

Agentic AI can be understood as a system that uses artificial intelligence to perform tasks with a certain level of autonomy. Instead of simply generating an answer to a prompt, an Agent can analyze a request, determine the necessary steps, use tools, and continue processing until the intended objective is achieved.

A typical workflow begins when a user provides a goal. The Agent then analyzes the request, identifies the required information, selects appropriate tools, and performs each necessary step to produce the final result.

However, the level of autonomy of an Agent should be carefully considered based on each specific use case. For simple tasks, a fully autonomous Agent may not be necessary. In contrast, for more complex tasks, the ability to plan and use multiple tools can provide significant benefits.

## 3.2. Basic Structure of an AI Agent

An AI Agent is generally built from multiple components that work together:

* **Goal:** Defines the task or objective to be completed.
* **LLM:** Handles language processing, reasoning, and decision-making.
* **Tools:** Provide the ability to interact with APIs, services, or other systems.
* **Memory:** Stores necessary information and context.
* **Data:** Provides information required during processing.
* **Actions:** Defines the operations that the Agent is allowed to perform.
* **Observability:** Monitors the system's activities and status.
* **Guardrails:** Establishes limitations to control the Agent's behavior.
* **User Interaction:** Provides a means for users to communicate with the Agent.

Through this content, I realized that a language model is only one component of the overall AI Agent system. To deploy an Agent in a real-world environment, it is necessary to combine it with other components such as tools, data, memory, access permissions, and monitoring mechanisms.

## 3.3. Levels of AI Autonomy

One notable topic covered during the workshop was the classification of AI systems according to their level of autonomy:

1. **Simple Assistants:** Perform simple requests, usually requiring only a single processing step.
2. **Deterministic Agents:** Operate based on predefined processes or plans.
3. **Autonomous Agents:** Can independently create plans and handle multi-step tasks.
4. **Agentic Virtual Workers:** Can coordinate multiple Agents and perform tasks over extended periods.

The choice of autonomy level should not be based solely on technological capabilities. Business requirements, task importance, potential risks, and the ability to maintain control are also important factors that need to be considered.

## 3.4. Agent Loop

An Agent typically operates through an iterative loop rather than performing only a single reasoning step.

With **Strands Agents**, the basic workflow can be described as follows:

1. The user provides a request to the Agent.
2. The Agent sends the necessary information to the model.
3. The model analyzes the request and determines the required action.
4. If necessary, the model selects an appropriate tool.
5. The Agent executes the selected tool.
6. The result is returned to the model for further processing.
7. The Agent repeats the process if additional information or actions are required.
8. Once the task is completed, the Agent generates the final result for the user.

This helped me better understand the difference between an AI Agent and a simple chatbot. An Agent can perform multiple processing cycles, use tools, and rely on the results of previous steps to determine what to do next.

# 4. Amazon Bedrock AgentCore

## 4.1. The Role of an Agent Runtime Environment

An AI Agent running only in a development environment does not yet satisfy all the requirements of a real-world system. When deployed for users, an Agent needs to be capable of:

* Executing source code.
* Connecting to AI models.
* Calling APIs and external tools.
* Accessing data or Knowledge Bases.
* Managing context and memory.
* Controlling access permissions.
* Monitoring activities and errors.
* Handling an increasing number of requests.

**Amazon Bedrock AgentCore** provides a collection of components that address these requirements, ranging from running Agents to managing identity, tools, memory, and observability.

*Key components of Amazon Bedrock AgentCore*

Several components introduced during the workshop include:

* **AgentCore Runtime:** Provides an environment for deploying and running Agents.
* **AgentCore Gateway:** Connects Agents to APIs and external tools.
* **AgentCore Identity:** Manages identity and authentication.
* **AgentCore Memory:** Supports storing and using context.
* **AgentCore Observability:** Monitors Agent activities.
* **AgentCore Evaluations:** Evaluates Agent quality and effectiveness.
* **AgentCore Registry:** Manages Agents and related resources.
* **AgentCore Policy:** Controls Agent permissions and actions.
* **Browser and Code Interpreter:** Provide additional capabilities for interacting with browsers and executing code.

## 4.2. AgentCore Runtime

AgentCore Runtime is a component that provides an environment for deploying and running an Agent's source code.

An Agent can be packaged and deployed to the Runtime, where it can receive and process requests within a managed environment. This helps separate the Agent's application logic from the infrastructure required to operate it.

The Runtime supports several communication methods, including:

* **HTTP:** Suitable for traditional request/response models.
* **MCP:** Allows Agents to interact with tools through the Model Context Protocol.
* **A2A:** Supports communication between Agents.
* **AG-UI:** Supports communication between Agents and user interfaces.

Supporting multiple protocols allows Runtime to be used in various architectures, ranging from a single Agent to systems consisting of multiple Agents and tools.

## 4.3. AgentCore Identity

When an Agent needs to access external resources, authentication and authorization become particularly important. AgentCore Identity helps determine the identity used by an Agent when accessing those resources.

During the workshop, I was introduced to several authentication methods, including:

* AWS Credentials and SigV4 signatures.
* OAuth 2.0 for service-to-service communication.
* OAuth 2.0 when an Agent acts on behalf of a user.
* Amazon Cognito for user authentication.

This approach helps reduce the need to store login credentials directly in source code and allows Agent access permissions to be controlled more clearly.

## 4.4. AgentCore Gateway

AgentCore Gateway acts as an intermediary between an Agent and the tools or APIs that the Agent needs to use.

The Gateway can connect to various types of resources, such as:

* REST APIs described using OpenAPI.
* AWS Lambda.
* MCP Servers.
* Internal tools.
* External APIs using API Keys or OAuth.

The Gateway works together with AgentCore Identity to handle authentication information and access permissions. As a result, Agents can use external services without directly embedding sensitive information in the source code.

# 5. Hands-on Lab

After the theoretical session, I moved on to the **Hands-on Lab** to apply the knowledge covered during the workshop to a specific use case.

The practical exercise used **Kiro** to support the development process and applied the **vibe coding** approach, in which developers describe requirements using natural language and use AI to assist with code generation, structure explanation, and problem solving.

The main objective of the lab was to build a **Returns & Refunds Assistant** using **Strands Agents** together with **Amazon Bedrock AgentCore**.

## 5.1. Environment Setup

Before starting, the development environment needed to be installed and configured with several tools:

| Tool          |     Minimum Version | Purpose                                        |
| ------------- | ------------------: | ---------------------------------------------- |
| Node.js       |                 20+ | Running the CLI and npm-based tools            |
| Python        |               3.12+ | Developing the Agent and Lambda handler        |
| AgentCore CLI |              Latest | Initializing, testing, and deploying the Agent |
| AWS CDK       |                  V2 | Defining and deploying infrastructure          |
| uv            |              Latest | Managing Python packages and environments      |
| AWS CLI       |                  V2 | Working with AWS resources                     |
| Kiro          | Appropriate version | Supporting AI-assisted development             |

After installation, participants needed to verify the versions of the tools to ensure that the development environment met the requirements of the lab.

AWS authentication credentials were also configured so that the Agent could interact with the required services. During the practical session, information such as Access Keys, Secret Access Keys, and Session Tokens needed to be protected and should not be directly included in the source code or repository.

## 5.2. Kiro and the Vibe Coding Approach

Kiro was used as a supporting tool throughout the application development process. Instead of starting the entire project by manually writing every part of the source code, developers could describe their requirements and allow AI to assist with the initial implementation.

Some of the tasks Kiro can support include:

* Creating the project structure.
* Generating initial source code.
* Recommending required packages.
* Explaining the functionality of source code.
* Helping identify and fix errors.
* Suggesting prompts for the Agent.
* Providing instructions for running and testing the application.

Through the practical exercise, I found that this approach can significantly reduce the time required to build a prototype. However, AI-generated code still needs to be reviewed before use. Developers must understand the underlying logic, check dependencies, verify access permissions, and especially avoid including sensitive information in prompts or repositories.

## 5.3. Building the Returns & Refunds Assistant

After completing the setup process, I proceeded to build an AI Assistant designed to support situations related to **returns and refunds**.

The basic workflow consists of:

1. The user submits a question or describes a situation requiring assistance.
2. The application sends the content to the Agent.
3. The Agent uses a model through Amazon Bedrock.
4. The model analyzes the request and determines an appropriate response.
5. The Agent returns the result to the interface or terminal.
6. The user can continue asking questions to maintain the interaction session.

For example, a user can describe a product they want to return or ask about the conditions for receiving a refund. The Agent analyzes the information based on its configured instructions and provides an appropriate response.

Through this practical exercise, I had the opportunity to observe more clearly how an Agent receives a request, processes information, and generates a response instead of simply using a language model in the traditional way.

# 6. Insights into the Use of AI in Software Development

One of the most practically valuable topics for me was the use of AI to support software development.

During the practical session, AI was able to assist with various tasks, including:

* Generating sample source code.
* Explaining unfamiliar code.
* Suggesting project structures.
* Identifying possible causes of errors.
* Assisting with documentation.
* Recommending deployment steps.
* Converting natural-language requirements into technical tasks.

This demonstrates that AI can become an effective supporting tool in software development, particularly during prototype development or when handling repetitive tasks.

However, I also realized that completely relying on AI can lead to problems if developers do not verify its output. Therefore, AI should be considered a **supporting tool**, while architectural decisions, source-code validation, security considerations, and final decisions should remain the responsibility of the developer.

# 7. Results Achieved

After completing **Day 1 – AgentForge Deep Dive**, I achieved the following results:

* Gained an understanding of the fundamental concepts and characteristics of Agentic AI.
* Understood the differences between traditional chatbots and AI Agents.
* Learned about the common components of an Agent system.
* Understood different levels of Agent autonomy and how to select an appropriate level.
* Understood the Agent Loop and how Agents coordinate with models and tools.
* Became familiar with Amazon Bedrock AgentCore.
* Understood the roles of Runtime, Gateway, and Identity.
* Learned how Agents can connect to APIs and external tools.
* Became familiar with Strands Agents and AgentCore CLI.
* Completed the development environment setup for the hands-on lab.
* Used Kiro to support the application development process.
* Practiced building a Returns & Refunds Assistant.
* Gained additional experience using AI to support software development.
* Developed a stronger awareness of the importance of source-code verification and security when using AI tools.

Overall, Day 1 of AgentForge Deep Dive gave me a more practical understanding of how to build an AI Agent system rather than simply using a language model to generate responses. In particular, combining **Strands Agents**, **Amazon Bedrock AgentCore**, and AI-assisted development tools helped me better understand the process from building an Agent to preparing it for deployment in a real-world environment.

:::
