# Technical Architecture (MVC Pattern)

This document explains the technical architecture of the VivaFit project using the Model-View-Controller (MVC) pattern. It outlines how our system separates concerns across data models, business logic controllers, and user interface views, ensuring maintainability, scalability, and clarity.

---

## Overview

In VivaFit, the MVC pattern organizes the application into three main layers:

- **Model:**  
  Handles the data and business rules. In our project, Mongoose models (e.g., User, Program) represent the data schemas stored in MongoDB. Models also encapsulate logic such as validations and data transformations (e.g., password hashing in `user.model.js`).

- **View:**  
  Responsible for rendering the user interface. Our frontend is built with React, where components (such as Dashboard, Home, and AboutUs) display data and interact with users. React Router manages navigation, and Tailwind CSS ensures a responsive, attractive design.

- **Controller:**  
  Acts as the intermediary between models and views. Express controllers (located in files like `user.controller.js` and `program.controller.js`) receive HTTP requests, invoke model operations (create, read, update, delete), and return formatted JSON responses to the client. These controllers enforce business rules and interact with services like Firebase Admin for authentication.

---

## Request–Response Workflow

1. **User Interaction (View):**  
   When a user interacts with the UI (e.g., updating their profile, creating a new workout program), the corresponding React component (View) makes an HTTP request using Axios.

2. **Controller Handling:**  
   - The request is received by an Express controller.
   - The controller validates the request, extracts parameters, and calls the appropriate Mongoose Model methods.
   - Business logic such as data validation, transformation (e.g., hashing passwords), and authorization checks occur here.
   
3. **Data Operations (Model):**  
   - The Model accesses or updates the MongoDB database.
   - On completion, the Model returns data or an error to the Controller.

4. **Response Formation:**  
   - The Controller constructs a JSON response (using helper functions like `sendResponse`) and sends it back to the client.

5. **View Rendering:**  
   - The React component receives the JSON response.
   - Based on the data, it updates the state and re-renders the UI to reflect new information—such as updated profile data or a new workout program.

---

## Workflow Diagram

The diagram below illustrates the high-level MVC workflow in VivaFit:

```mermaid
flowchart TD
    subgraph "Client Side (View)"
        A[User Interaction<br/>(e.g., form submission, button click)]
        B[React Components<br/>(Dashboard, Home, etc.)]
        C[Axios API Request]
        A --> B
        B --> C
    end

    subgraph "Server Side"
        D[Express Controller<br/>(User, Program controllers)]
        E[Mongoose Model<br/>(User, Program models)]
        F[MongoDB Database]
        C --> D
        D --> E
        E --> F
        F --> E
        E --> D
        D --> G[JSON Response]
    end

    G --> C
    C --> B
    B --> H[UI Updated based on new data]
    
    style A fill:#E1F5FE,stroke:#0288D1,stroke-width:2px
    style D fill:#FFF3E0,stroke:#FF9800,stroke-width:2px
    style E fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px
```

---

## Detailed Explanation

### Models (Data Layer)
- **Role:** Define the structure, relationships, and business rules for the application's data.
- **Example:**  
  - In `server/models/user.model.js`, the `UserSchema` defines fields (firstName, lastName, email, password, etc.) and includes pre-save middleware for password hashing.
  - In `server/models/program.model.js`, the schema represents workout programs with embedded exercise details.

### Controllers (Business Logic)
- **Role:** Process incoming requests, perform validations, and interact with models.
- **Example:**  
  - `user.controller.js` handles requests like updating a user profile or uploading a profile photo.
  - `program.controller.js` manages operations such as creating, updating, and deleting workout programs.
- **Process:**  
  1. Receive HTTP request with parameters.
  2. Validate data and check user authentication (e.g., via Firebase Admin and JWT).
  3. Invoke model functions to perform CRUD operations.
  4. Format and send the JSON response back to the client.

### Views (Presentation Layer)
- **Role:** Render dynamic content and manage user interactions.
- **Frontend Implementation:**  
  - Built with React and configured using Vite.
  - Components such as `Dashboard.jsx`, `ExercisesList.jsx`, and `AboutUs.jsx` fetch data from the backend, display it, and update based on user input.
  - Tailwind CSS provides responsive styles, while React Router handles client-side navigation.
  
---

## Advantages of the MVC Pattern in VivaFit
- **Separation of Concerns:** Each layer (Model, View, Controller) is independent, making it easier to manage and scale the application.
- **Maintainability:** Changes in business logic or data structure have minimal impact on the UI code.
- **Testability:** Individual components can be tested in isolation.
- **Scalability:** The architecture readily accommodates new features and integrations, such as additional authentication methods or real-time data updates.

---

This technical architecture ensures a robust and responsive system where user requests are efficiently handled, data is securely managed, and a dynamic user experience is maintained through a clear separation of roles.