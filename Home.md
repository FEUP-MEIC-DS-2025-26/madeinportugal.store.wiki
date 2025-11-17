## Welcome to the madeinportugal.store!

Artificial Intelligence (AI), particularly Generative AI, is transforming various domains, including software development, which is of paramount importance to our profession.

Our objective is to assess the current state of AI to effectively support software developers in executing routine activities throughout the Software Development Lifecycle (SDLC), encompassing requirements gathering, development, testing, and deployment.

All the exploration will be conducted through direct application to the development of a substantial software system: madeinportugal.store, aka mip.s.

## Vision
Our case study will focus on a marketplace dedicated to the sustainable fair-trade of local and regional traditional products originating from Portugal. These products face a significant risk of disappearing from our homes, shops, production, economy, and the planet.

The main purpose of madeinportugal.store in the course is to serve as a platform for brainstorming, envisioning, designing, implementing, and integrating a comprehensive software system deployed on the cloud. This system will encompass an orchestrated ensemble of minimal AI assistants, web services, and tools that will seamlessly interoperate to form a vast digital ecosystem. The core component is an online store, which will be kindly provided by [Jumpseller](https://jumpseller.pt/), a company based in Porto. The store will be configured using their [API](https://jumpseller.pt/support/api/).

## Objectives
The work is twofold:
- To research existing and proven AI tools and approaches that may be suitable for incorporation into a coherent set of tools to develop the envisioned product;
- To research, design, and implement a proof of concept (PoC) for a simple, minimal, and valuable online large-scale online marketplace for the fair trade of local and regional products, intermediating traditional local and small-scale producers, artisans with local businesses, and clients.

## Agile at Scale
madeinportugal.store aims to provide students with an immersive experience in Agile Software Development at Scale. Through collaborative multi-team efforts, students will learn to build and deploy a comprehensive software system within a limited timeframe using cutting-edge technologies such as cloud computing, containers, messaging, microservices, and artificial intelligence agents.

The course emphasizes the practical application of AI tools and methodologies that can enhance software development processes. Students will engage in collaborative activities to conceptualize the entire digital ecosystem, encompassing various components like shops, products, categories, producers, merchants, and logistic services.

Each team will focus on designing, developing, integrating, and orchestrating a small set of assistants or tools within the digital ecosystem.

The course employs a feature team strategy, with each team supervised by a dedicated instructor:

- Ademar Aguiar (Classes 1MEIC01 and 1MEIC07)
- Filipe Correia (Classes 1MEIC02 and 1MEIC05)
- Carlos Duarte (Class 1MEIC03)
- Daniel Pinho (Classes 1MEIC04 and 1MEIC06)

## Wiki
All documentation and knowledge pertaining to the overall system of tools and each individual tool should be housed within this wiki, and only here.

## Collaborative Tools
Digital collaboration will take place at [a team of Microsoft Teams](https://teams.microsoft.com/l/team/19%3AsQXc22bIR5Ay6cLN0Cw6CkeY6uFSLO7cCis374YRTzc1%40thread.tacv2/conversations?groupId=96c9c6ef-624c-42c5-b78a-b1909159d70a&tenantId=b7821bc8-67cc-447b-b579-82f7854174fc), using several public and private channels

## Prototypes, Services, Assistants
Each team will focus ideally on a small set of services, assistants or tools to develop and integrate in the whole ecosystem.

Here is a list of initial ideas being prototyped (to explore and validate the technologies involved):
* Store (automation tools, using the Jumpseller API) (APO - [@henrism10](https://github.com/henrism10))
  * [T5.3: E‐Commerce Core Features](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5BT5.3-Prototype%5D-E%E2%80%90Commerce-Core-Features)
  * [T4.4: Product Categories](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B4.4-Prototype%5D-Product-Categories)
  * [T3.3: Leaderboards, Loyalty System and Product Reviews](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/[3.3]-Product-Leaderboard,-Awards-and-Loyalty)
* Backoffice (web apps and tools)
  * Inventory Manager
  * Moderator (APO - [@nottPdj](https://github.com/nottPdj))
    * [T7.3: Flag spam and malicious reviews on products](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B7.3-Prototype%5D-AI%E2%80%90Powered-Spam-Malicious-Reviews--Detection)
  * Seller (APO - [@larampc](https://github.com/larampc))
    * [T7.1: Product configuration page](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B7.1%5D-Product-Configuration-Page)
    * [T1.1: Certificate Submission and Validation]([1.1-Prototype]-Certificate-Submission-and-Validation)
    * [T4.1: Seller Product Performance Table](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B4.1-Prototype%5D-Performance-Table)

* Knowledge Base (wikibase integration tools)
  * ...
* Community (landing web page for the marketplace and tools)
  * Product Discovery (APO - [@El-Castro](https://github.com/El-Castro))
    * [T1.2: Landing Page](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B1.2-Prototype%5D-Landing-Page)
    * [T1.3: Transaction's History](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B1.3-Prototype%5D-Transactions'-History)
    * [T4.4: Navigation Bar](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B4.4-Prototype%5D-Navigation-Bar)
    * [T4.3: Producer Description](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B4.3-Prototype%5D-Producer-Description)
    * [T3.1: Recommendations](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B3.1-Prototype%5D-Recommendations)
    * [T7.2: Image Search Service](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B7.2-Prototype%5D-Image-Search-Service)
  * Customer Engagement (APO - [@jgmesquita](https://github.com/jgmesquita))
    * [T5.1: Private messages](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B5.1-Prototype%5D-Private-Messages)
    * [T6.1: Push Notifications System](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B6.1-Prototype%5D-Push-Notifications-System)
    * [T6.3: Chatbot Message Service](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B6.3-Prototype%5D-Chatbot-Messaging-Service)
    * [T7.4: MCP Server](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B7.4-Prototype%5D-MCP-Server)
  * Purchase & Fulfillment (APO - [@AlexL534](https://github.com/AlexL534))
    * [T5.4: Delivery Choices](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B5.4-Prototype%5D-Delivery-Choices)
    * [T3.4: Order Tracking](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B3.4%5D-Order-Tracking)



Since software development is a very broad topic, we will focus on supporting Agile Software Development (from user stories to acceptance tests and continuous delivery), eventually for a specific kind of applications and using a custom technological stack, still to be defined.

## Architecture

All teams will collaborate to architect, design, build, deploy and operate the overall system.

The overall system architecture may need to follow a [Retrieval Augmented Generation (RAG) style](https://www.rapidinnovation.io/post/retrieval-augmented-generation-using-your-data-with-llms?ref=chitika.com). The chosen technological stack is from Google Cloud Platform. [Here is an example of RAG based on Google Cloud](https://cloud.google.com/architecture/rag-capable-gen-ai-app-using-vertex-ai).
Details about the technological architecture are documented under in Infrastructure pages (to appear).

## Development Process

The development process is based on Scrum and LeSS Huge, fine-tuned for the context of the Large Scale Development course of MEIC at FEUP.

Details about the process can be found [here](Process (to appear)).

## Development Practices

The complete list of best development practices enforced can be found [here](Practices (to appear)).

## Development Conventions

Here are conventions defined for all teams follow together.

* [Definition of Ready, aka DoR](Definition-of-Ready)
* [Definition of Done, aka DoD](Definition-of-Done)

## Communities of Practice (devCoPs)

The stategy used to deploy the microservices can be found [here](devCoPs)

## Sprint Reviews

| 1MEIC01 | 1MEIC02 | 1MEIC03 | 1MEIC04 | 1MEIC05 | 1MEIC06 | 1MEIC07 |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [1.1](Sprint-Reviews-1.1) | [2.1](Sprint-Reviews-2.1) | [3.1](Sprint-Reviews-3.1) | [4.1](Sprint-Reviews-4.1) | [5.1](Sprint-Reviews-5.1) | [6.1](Sprint-Reviews-6.1) | [7.1](Sprint-Reviews-7.1) |
| [1.2](Sprint-Reviews-1.2) | [2.2](Sprint-Reviews-2.2) | [3.2](Sprint-Reviews-3.2) | [4.2](Sprint-Reviews-4.2) | [5.2](Sprint-Reviews-5.2) | [6.2](Sprint-Reviews-6.2) | [7.2](Sprint-Reviews-7.2) |
| [1.3.](Sprint-Reviews-1.3.) | [2.3](Sprint-Review-%E2%80%90-%232.3) | [3.3](Sprint-Reviews-3.3) | [4.3](Sprint-Reviews-4.3) | [5.3](Sprint-Reviews-5.3) | [6.3](Sprint-Reviews-6.3) | [7.3](Sprint-Reviews-7.3) |
| [1.4](Sprint-Reviews-1.4) | [2.4](Sprint-Reviews-2.4) | [3.4](Sprint-Reviews-3.4) | [4.4](Sprint-Reviews-4.4) | [5.4](Sprint-Reviews-5.4) | [6.4](Sprint-Reviews-6.4) | [7.4](Sprint-Reviews-7.4) |


## Retrospectives

All team and overall retrospectives, organized by sprint, are available [here](Retrospectives). (PLEASE MOVE YOUR RETROSPECTIVE TO THE PAGES LINKED FROM THE TABLE BELOW INSTEAD).

| 1MEIC01 | 1MEIC02 | 1MEIC03 | 1MEIC04 | 1MEIC05 | 1MEIC06 | 1MEIC07 |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [1.1]( Sprint-Retrospectives-1.1) | [2.1]( Sprint-Retrospectives-2.1) | [3.1]( Sprint-Retrospectives-3.1) | [4.1]( Sprint-Retrospectives-4.1) | [5.1]( Sprint-Retrospectives-5.1) | [6.1]( Sprint-Retrospectives-6.1) | [7.1]( Sprint-Retrospectives-7.1) |
| [1.2]( Sprint-Retrospectives-1.2) | [2.2]( Sprint-Retrospectives-2.2) | [3.2]( Sprint-Retrospectives-3.2) | [4.2]( Sprint-Retrospectives-4.2) | [5.2]( Sprint-Retrospectives-5.2) | [6.2]( Sprint-Retrospectives-6.2) | [7.2]( Sprint-Retrospectives-7.2) |
| [1.3.]( Sprint-Retrospectives-1.3.) | [2.3]( Sprint-Retrospectives-2.3) | [3.3]( Sprint-Retrospectives-3.3) | [4.3]( Sprint-Retrospectives-4.3) | [5.3]( Sprint-Retrospectives-5.3) | [6.3]( Sprint-Retrospectives-6.3) | [7.3]( Sprint-Retrospectives-7.3) |
| [1.4]( Sprint-Retrospectives-1.4) | [2.4]( Sprint-Retrospectives-2.4) | [3.4]( Sprint-Retrospectives-3.4) | [4.4]( Sprint-Retrospectives-4.4) | [5.4]( Sprint-Retrospectives-5.4) | [6.4]( Sprint-Retrospectives-6.4) | [7.4]( Sprint-Retrospectives-7.4) |
