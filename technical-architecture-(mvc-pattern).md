# Technical Architecture (MVC Pattern)

This document explains the technical architecture of the VivaFit project using the Model-View-Controller (MVC) pattern. With clear separation of roles, our design enhances maintainability, scalability, and testability.

---

## Overview

VivaFit is built on the **MVC pattern** which divides the application into three distinct layers:

- **🗄️ Models (Data Layer):**  
  Handle data structures, relationships, and business rules. For example, our Mongoose models define the schemas for users and workout programs stored in MongoDB.

- **🎛 Controllers (Business Logic):**  
  Process incoming requests, enforce validations, and coordinate with models to produce responses. Express controllers in our project (e.g., `user.controller.js`, `program.controller.js`) encapsulate this logic.

- **🖥️ Views (Presentation):**  
  Render the user interface. Our frontend is built with React components (e.g., Dashboard, Home) that fetch data from the backend via Axios, updating dynamically based on user actions.

---

## Request–Response Workflow

1. **User Interaction (View):**  
   A user action (such as submitting a form or clicking a button) is performed in a React component.

2. **HTTP Request (Via Axios):**  
   The component sends an HTTP request to the Express server.

3. **Controller Processes Request:**  
   The controller validates the request data and invokes the appropriate Mongoose model methods.

4. **Data Operations (Model):**  
   The model performs CRUD operations with the MongoDB database and returns the result.

5. **Response Formation:**  
   The controller formats the output as a JSON response which is sent back to the client.

6. **UI Update (View):**  
   The React component receives the response, updates its state, and re-renders the UI accordingly.

---

## Workflow Diagram

Below is a visually enhanced workflow diagram illustrating the MVC architecture in VivaFit:

```mermaid
flowchart TD
    %% Client Side (View)
    subgraph UI [🖥️ User Interface (View)]
      A["👤 User Interaction<br/>(click, form submit)"]
      B["📦 React Component<br/>(Dashboard/Home)"]
      C["↗️ Axios API Request"]
      A --> B
      B --> C
    end

    %% Server Side
    subgraph SERVER [🎛 Server (Controller & Model)]
      D["🛠️ Express Controller<br/>(validate, route)"]
      E["🗄️ Mongoose Model<br/>(CRUD operations)"]
      F["💾 MongoDB Database"]
      C --> D
      D --> E
      E --> F
      F --> E
      E --> D
      D --> G["✅ JSON Response"]
    end

    %% Return to Client
    G --> C
    C --> B
    B --> H["🔄 UI Update<br/>(state change, re-render)"]

    %% Styling the Diagram
    classDef client fill:#E1F5FE,stroke:#0288D1,stroke-width:2px;
    classDef server fill:#FFF3E0,stroke:#FF9800,stroke-width:2px;
    classDef model fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px;

    class A,B,C,H client;
    class D server;
    class E model;
```

---

## Detailed Components

### 🗄️ Models
- **Role:** Represent data with schemas, validations, and business logic.
- **Example:**  
  The `User` model in `server/models/user.model.js` defines necessary fields (first name, email, password, etc.) and middleware functions (e.g., for password hashing).

### 🎛 Controllers
- **Role:** Accept incoming HTTP requests, validate and process data, and interact with models.
- **Example:**  
  In `server/controllers/user.controller.js`, operations like updating the user profile or creating a new workout are managed and sent as JSON responses.

### 🖥️ Views
- **Role:** Provide dynamic user interfaces and render data received from controllers.
- **Example:**  
  React components in `client/src/` fetch data using Axios and update the UI based on the received JSON information.

---

## Advantages of the MVC Pattern in VivaFit

- **Separation of Concerns:**  
  Each component is isolated, making it easy to update one layer without affecting the others.

- **Maintainability:**  
  Changes in data management or business logic are localized in models and controllers, while views remain unaffected.

- **Testability:**  
  Independent layers facilitate unit testing of both business logic and UI components.

- **Scalability:**  
  The architecture readily supports additional features such as new authentication methods or real-time updates without major refactoring.

---

This MVC architecture ensures that VivaFit remains robust, easy-to-maintain, and highly scalable. It provides a clear workflow from user interactions to data management and presentation.
