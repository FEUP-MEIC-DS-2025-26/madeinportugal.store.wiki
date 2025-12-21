# MIPS Agent

The goal of the MCP Server is to connect the store’s core services with AI systems to enable context-driven interactions and automation.

## Link:
- https://frontend.madeinportugal.store/mips-ai-agent

## Vision
The MCP Server aims to create a smarter, context-aware store environment by bridging core services with AI-assisted systems. It enables natural language interaction and intelligent automation, allowing the store to respond dynamically to user intent and deliver personalized, efficient experiences.

## Business Value
The MCP Server delivers business value to the store by transforming how customers engage with it. Customers can browse, create, and wishlist products, or even search by uploading an image, while stores benefit from streamlined workflows and dynamic responses to inventory and order updates. The conversational nature of the interactions makes the experience more intuitive and personal. 

## Key Features
- **Context Synchronization**: Automatically synchronizes product metadata, store, location data and customer interactions into a unified context accessible by AI assistants and other services.

- **Real-time Event Handling**: Processes real-time updates from store systems (new orders, stock changes, delivery confirmations) to ensure model responses reflect the latest state

- **Pluggable Integrations**: Supports integration with AI models, customer chat systems and logistics dashboards through standardized MCP endpoints

## Architecture
### Application Backend

The application backend constitutes the core computational layer of the system and is implemented as an asynchronous Model Context Protocol (MCP) Server written in Python. Its primary function is to mediate communication between the store’s operational services and the intelligent model interface, providing a unified mechanism for context acquisition, data synchronization, and automated reasoning.

The backend employs the FastMCP framework, which exposes modular endpoints, which we refer to as tools. Each tool encapsulates a specific operational function, such as: retrieving product data, creating categories, or updating inventory, and is designed to be directly invocable by higher-level AI agents or service integrations. This modular architecture allows new capabilities to be incorporated without much hassle.

Communication with the external commerce platform (Jumpseller) is realized through RESTful API interactions managed asynchronously via the httpx library. This design ensures non-blocking I/O operations, thereby improving scalability and responsiveness during concurrent request handling. The backend defines standardized helper functions for GET, POST, and DELETE requests, which encapsulate error handling, status verification, and data normalization.
The system also contains a PUB/SUB component that subscribes to messages from the Google PUB/SUB API, and from that is able to connect to microservices from other teams, and expand our MCP service's capabilities.

System configuration and [authentication](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/wiki/%5B7.4%5D-Authentication-and-Authentication-Services) are managed through environment variables, loaded dynamically at runtime using the python-dotenv library. This mechanism isolates sensitive information, such as API tokens and service URLs, from the source code, enabling secure and portable deployment across environments (development, staging, production).

Each MCP tool returns structured JSON responses containing both data and metadata, facilitating reliable machine-to-machine communication. The architecture supports event-driven updates aswell, which enables the system to maintain real-time contextual awareness of inventory states, orders, and customer interactions. 


To conclude, our backend design establishes a scalable and context-aware computational layer that enables adaptive, AI-assisted decision-making within the digital store ecosystem.

### Authentication

Authentication is made via a micro front end, where the user can register or login into the platform. For both of these features, there is a route that calls upon api.madeinportugal.store/api/auth via the MIPS-Gateway, connecting the front end to our back end, where these requests are processed in the following way:
<figure>
  <img width="862" height="498" alt="image daadadadad" src="https://github.com/user-attachments/assets/c4d326ec-2f4b-45d0-a3a4-1005d92a8091" />
  <br><figcaption>
    <strong>Figure 1:</strong> Authentication Sequence Diagram 
  </figcaption>
</figure>

### Client AI Models or Agents
The frontend of the MCP server implements a modern chat interface that connects AI models and agents to the backend MCP tools. Built with Next.js and React, it provides a rich conversational UI powered by the assistant-ui library.

#### Core Architecture
The frontend uses a runtime provider pattern to manage AI interactions. The main entry point is ``assistant.tsx``, which sets up:
- **AssistantRuntimeProvider**: Wraps the entire application to provide AI runtime context.
- **useChatRuntime**: A hook from ``@assistant-ui/react-ai-sdk`` that manages the chat state and interactions.
```tsx
const runtime = useChatRuntime();

return (
  <AssistantRuntimeProvider runtime={runtime}>
    {/* Application components */}
  </AssistantRuntimeProvider>
);
```

#### AI Model Integration
The frontend integrates with Google's Gemini model through the Vercel AI SDK. The chat API route configures:
- **Model**: Google Gemini 2.5 Flash
- **MCP Client**: Connects to the backend MCP server via Server-Sent Events (SSE)
- **Tools integration**: Automatically exposes MCP tools to the AI model
```ts
const mcpClient = await createMCPClient({
  transport: {
    type: "sse",
    url: MCP_SERVER_URL,
  },
});

const result = streamText({
  model: google("gemini-2.5-flash"),
  messages: convertToModelMessages(messages),
  tools: {
    ...mcpTools,
  },
});
```

### UML Diagrams

#### UML Component Diagram

This component diagram illustrates the internal architecture of the MCP Services Platform, detailing the interaction between core system components and external integrations. The UserInteractionLayer communicates with the MCPClientAgent, which bridges user requests to backend systems and AI services such as Google Gemini 2.5 Flash. The MCPClient exchanges data with the MCPCoreSystem via SSE/HTTP, while the MCPServer handles backend logic and integrates with the External Jumpseller API over HTTPS. Together, these components form a modular, service-oriented structure that supports real-time communication and seamless interaction between users, AI models, and third-party APIs.

* **UserInteractionLayer**: The user communicates with the system via the **MCPClient**. This communication is secured using **HTTPS**.
* **MCPClientAgent**: The **MCPClient** connects to **Google Gemini 2.5 Flash** via **HTTPS** for conversational reasoning and connects to the **MCPServer** via **Streamable HTTP (SSE/HTTP)** to execute backend tools.
* **MCPCoreSystem**: The **MCPServer** manages backend logic and communicates with the **External Jumpseller API** through **HTTPS**. It receives requests from the MCPClient in the Agent layer via Streamable HTTP.
* **ExternalService**: This component, containing the **External Jumpseller API**, is consumed by the **MCPServer** via **HTTPS** to handle core operations like product and category management.
* **Pub/Sub Interface**: The **PubSubServer** manages asynchronous communication and connects with the **MCPClient** using **HTTP**.

This setup provides seamless communication between users, AI processing, and external services.
<figure>
  <img width="661" height="789" alt="UML Component Diagram-2 drawio" src="https://github.com/user-attachments/assets/981aeb45-6ca9-41cd-ba34-88d1f1c3fe9b" />
  <br><figcaption>
    <strong>Figure 3:</strong> MCP Server UML Component Diagram 
  </figcaption>
</figure>

#### UML Deployment Diagram

This deployment diagram illustrates the distributed architecture of the MCP Services Platform deployed on Google Cloud Platform. The system follows a microservices pattern with a Next.js frontend and a FastMCP backend, both containerized and deployed to Cloud Run for serverless scalability, and a PosgreSQL database. The system also posesses a PUB/SUB Api that connects to google's PUB/SUB API, and from that to other micro services. The architecture integrates with external AI services (Google Gemini) and e-commerce APIs (Jumpseller). The entire deployment pipeline is automated through GitHub Actions and managed as infrastructure-as-code using Terraform, ensuring consistent and reproducible deployments across environments.

The diagram depicts four main deployment environments:

* **Client Layer**: Web browsers accessing the application via HTTPS
* **Google Cloud Platform**: Serverless container hosting on Cloud Run with Artifact Registry for Docker images
* **External Services**: Third-party integrations for AI and e-commerce functionality
* **CI/CD Pipeline**: Automated deployment workflow using GitHub Actions and Terraform

<figure>
    <img width="1920" alt="UML_Deployment_Diagram-WithPubSub drawio_1" src="https://github.com/user-attachments/assets/808b419a-0892-49c0-968a-82220c2a8f87" />
    <br><figcaption>
    <strong>Figure 2:</strong> MCP Server UML Deployment Diagram 
  </figcaption>
</figure>

## Technologies

### Core Technologies
- **Frontend Framework**: React 18.3.1
- **Fontend Backend**: Node.js 18+
- **Backend Framework**: FastMCP (Python-based MCP server implementation)
- **Python Version**: 3.13
- **Package Managers**:
    - Frontend: pnpm
    - Backend: uv (Python package manager)
- **Styling**: Tailwind CSS

### AI Integration Layer
- **Primary AI Model**: Google Gemini 2.5 Flash (via @ai-sdk/google)
- **AI SDK**: Vercel AI SDK for streaming purposes
- **MCP Protocol**: Model Context Protocol for tool integration
    - FastMCP server implementation
    - Streamable HTTP for real-time communication
- **Tool integration**:
    - Product search via Jumpseller API
    - Custom tool definitions

### Infrastructure and Deployment
- **Google Cloud Platform**:
    - **Cloud Run**: Serverless container deployment for frontend, frontend backend, backend, agent, pub/sub;
    - **Artifact Registry**: Docker image storage (region: europe-west1)
- **Containerization**: Docker with multi-stage builds
- **Infrastructure as Code**: Terraform
    - Provider: hashicorp/google ~> 6.0
    - Resources: Cloud Run services with IAM policies
- **CI/CD**:
    - **Platform**: GitHub Actions (alternatively, custom script `deploy<version number>.sh`, where `version number = 2, 3`)

## API Endpoints

The system exposes primary endpoints for the **MCP Server Backend** and the **Client AI Agent Frontend**. The backend also consumes specific endpoints from the external **Jumpseller API** to execute tool calls.

### 1. MCP Server Backend Endpoints (Exposed)

These endpoints facilitate real-time communication between the AI agents/clients and the backend logic using the Model Context Protocol (MCP).

| Endpoint Path | Method | Description | Transport Protocol |
| :--- | :--- | :--- | :--- |
| **`/mcp`** | **GET/POST** | Primary **Model Context Protocol** endpoint. Used by the client to initialize the session and call the backend tools (e.g., `get_all_products`). | Streamable HTTP |

---

### 2. Agent Frontend Endpoints (Exposed)

The Agent exposes a RESTful API (Google ADK API Server).

<figure>
    <img width="1920" alt="API 1" src="https://github.com/user-attachments/assets/31a750c2-9263-4df8-9f26-bce362313a0f" />
   <img width="1920" alt="API 2" src="https://github.com/user-attachments/assets/6c33c7bf-1046-42ba-b974-563ec72e9c1f" />
</figure>

---

### 3. External Jumpseller API Endpoints (Consumed by Backend)

The MCP Server consumes the following RESTful endpoints from the external Jumpseller platform to execute its operational tools. All requests include the `login` and `authtoken` parameters.

| Resource | HTTP Method | Endpoint Path (Relative to `$JUMPSELLER_API_URL`) | Corresponding MCP Tool(s) |
| :--- | :--- | :--- | :--- |
| **Products** | `GET` | `products.json` | `get_all_products` |
| **Products** | `GET` | `products/search.json?query={product_query}` | `get_products_by_query` |
| **Products** | `POST` | `products.json` | `create_product` |
| **Products** | `DELETE` | `products/{product_id}.json` | `delete_product` |
| **Categories** | `GET` | `categories.json` | `get_categories` |
| **Categories** | `POST` | `categories.json` | `create_category` |
| **Categories** | `DELETE` | `categories/{category_id}.json` | `delete_category` |

### 4. External Microservices API Endpoints

| Resource | HTTP Method | Endpoint Path | Corresponding MCP Tool(s) |
| :--- | :--- | :--- | :--- |
| **Products** | `POST` | `$IMAGE_SEARCH_SERVICE_URL` | `image_search` |

## Sprint Retrospectives

### Sprint 1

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

### Sprint 2

- **What Went Well**
  - Tasks were more evenly spread between group members, leading to more productivity as a whole;
  - Pub/Sub was finished and integration with another team's work went smoothly;

- **What Went Wrong**
  - Deployment still prooved difficult, many errors and bugs;
  - Github actions were non functional for a period during production;
  - Changes in how front ends should be built made our "NEXT" based front end unusable;

- **What are we going to do to improve?**
  - Not leave the merge of our features to the last few days, to have more time to fix issues with the deployment;

### Sprint 3

- **What Went Well**
  - Deployment was greatly improved;
  - Development of authentication and Feup's gateway increased the security of the platform;
  - Improved gateway to allow for larger files;
  - Modified frontend to adapt to micro-frontend approach;

* **What Went Wrong**
  - College workload made it harder to develop every issue;
  - Development was impaired and slowed-down by having to wait for other teams;

## Future Enhancements

### 1. Expand MCP Tool Library

#### Product & Inventory Tools
- `update_product` - edit price, stock, description
- `update_inventory` - adjust stock levels
- `get_low_stock_items` - detect low stock products
- `bulk_update_prices` - update multiple prices
- `sync_jumpseller_data` - refresh local data

#### Order Tools
- `get_orders` - list/filter orders
- `get_order_details` - view full order info
- `update_order_status` - change status
- `cancel_order` - cancel/refund
- `track_order` - fetch delivery updates

#### Customer Tools
- `get_customer_details` - single view
- `create_customer_note` - add internal notes
- `recommend_products` - AI-based suggestions

## How to Run
- development: `docker compose up --build`
- production: `./startup.sh`

Note that the environment variables need to be set up accordingly.