```mermaid
flowchart LR
    subgraph VISITOR [Visitor (Unauthenticated)]
        A1(Home)
        A2(About Us)
        A3(Register)
        A4(Login)
    end

    subgraph USER [User (Authenticated)]
        B1(Dashboard)
        B2(Profile)
        B3(Exercises List)
        B4(Workout Tracker & Player)
    end

    subgraph ADMIN [Admin]
        C1(User Management)
        C2(Program Management)
        C3(Content/Feedback Review)
    end

    %% Flow for a Visitor
    A1 -->|Clicks "Register"| A3
    A1 -->|Clicks "Login"| A4

    %% Transition from Visitor to User
    A3 -->|Successful Signup| B1
    A4 -->|Successful Login| B1

    %% User Access
    B1 -->|View Profile| B2
    B1 -->|Browse Exercises| B3
    B1 -->|Track Workouts| B4

    %% Admin Access (typically via Dashboard or dedicated route)
    B1 ---|If role=="admin"| C1
    B1 ---|If role=="admin"| C2
    B1 ---|If role=="admin"| C3

    %% Styling the nodes
    classDef visitor fill:#FFF3E0,stroke:#FF9800,stroke-width:2px;
    classDef user fill:#E1F5FE,stroke:#0288D1,stroke-width:2px;
    classDef admin fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px;

    class A1,A2,A3,A4 visitor;
    class B1,B2,B3,B4 user;
    class C1,C2,C3 admin;
```