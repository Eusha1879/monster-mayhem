# monster-mayhem
Object-oriented design of a multiplayer monster battle game using Java, Spring Boot, REST API, MySQL and UML.

<div align="center">

# MONSTER MAYHEM

### Multiplayer Turn-Based Strategy Game

![Java](https://img.shields.io/badge/Java-Backend-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-Framework-green)
![HTML](https://img.shields.io/badge/HTML-Frontend-E34F26)
![CSS](https://img.shields.io/badge/CSS-Design-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-Logic-F7DF1E)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue)
![UML](https://img.shields.io/badge/UML-System_Design-purple)
![Status](https://img.shields.io/badge/Status-Planning-yellow)

**CCT College Dublin | Year 3 | OOAD CA (60%)**

Lecturer: Sam Weiss  
Deadline: 18 December 2026

</div>

---

## 01. Project Overview

Monster Mayhem is a proposed multiplayer strategy game
where 2–4 players compete using Vampires, Werewolves
and Ghosts on a 10×10 game board.

The project focuses on Object-Oriented Analysis and
Design, UML modelling, client-server architecture,
database design and software engineering principles.

---

## 02. System Architecture

```mermaid
flowchart TD

    USER(["Players / Moderator"])

    subgraph FRONTEND["01 — FRONTEND"]
        direction LR
        HTML["HTML<br/>Page Structure"]
        CSS["CSS<br/>Visual Design"]
        JS["JavaScript<br/>User Interaction"]

        HTML --> CSS
        HTML --> JS
    end

    USER --> FRONTEND

    FRONTEND <-->|"HTTP / JSON"| API["REST API"]

    subgraph BACKEND["02 — JAVA & SPRING BOOT"]
        direction TB

        CTRL["REST Controller"]
        AUTH["Authentication & Permissions"]
        SERVICE["Game Service"]
        ENGINE["Game Engine"]
        REPO["Repository Layer"]

        CTRL --> AUTH
        AUTH --> SERVICE
        SERVICE --> ENGINE
        SERVICE --> REPO
    end

    API <--> CTRL

    subgraph DATABASE["03 — DATA STORAGE"]
        DB[("MySQL Database")]
        TABLES["Users • Games • Game Players<br/>Pieces • Moves • Statistics"]

        DB --- TABLES
    end

    REPO <-->|"JPA / SQL"| DB

    style FRONTEND fill:#eff6ff,stroke:#2563eb,color:#1e40af
    style BACKEND fill:#f0fdf4,stroke:#16a34a,color:#166534
    style DATABASE fill:#faf5ff,stroke:#9333ea,color:#581c87

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef server fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef storage fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef connection fill:#fef3c7,stroke:#d97706,color:#78350f

    class HTML,CSS,JS client
    class CTRL,AUTH,SERVICE,ENGINE,REPO server
    class DB,TABLES storage
    class API connection
```

---

## 03. Frontend Navigation

```mermaid
flowchart TD

    HOME["Home Page"] --> LOGIN["Login"]
    HOME --> REGISTER["Register"]

    LOGIN --> DASH["Player Dashboard"]
    REGISTER --> LOGIN

    DASH --> CREATE["Create Game"]
    DASH --> JOIN["Join Game"]
    DASH --> STATS["Player Statistics"]

    CREATE --> LOBBY["Game Lobby"]
    JOIN --> LOBBY

    LOBBY --> BOARD["10 × 10 Game Board"]

    BOARD --> TURN["Player Turn"]
    TURN --> PLACE["Place Monster"]
    TURN --> MOVE["Move Monster"]
    TURN --> END["End Turn"]

    PLACE --> BOARD
    MOVE --> BOARD
    END --> UPDATE["Refresh Game State"]
    UPDATE --> BOARD

    DASH --> LOGOUT["Logout"]

    classDef page fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef game fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef action fill:#fef3c7,stroke:#d97706,color:#78350f

    class HOME,LOGIN,REGISTER,DASH,STATS page
    class CREATE,JOIN,LOBBY,BOARD game
    class TURN,PLACE,MOVE,END,UPDATE action
```

---

## 04. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | HTML | Page structure |
| Styling | CSS | Interface and game board |
| Interaction | JavaScript | User actions and API requests |
| Backend | Java | Object-oriented game logic |
| Framework | Spring Boot | Server and REST API |
| Security | Spring Security / JWT | Authentication and roles |
| Database | MySQL | Persistent game data |
| Database Access | Spring Data JPA | Database operations |
| Migrations | Flyway | Database schema versioning |
| Design | UML / Draw.io | System modelling |
| Testing | JUnit / Postman | Logic and API testing |
| Version Control | GitHub | Project collaboration |

---

## 05. Client–Server Communication

```mermaid
sequenceDiagram

    actor P as Player
    participant F as Frontend
    participant A as REST API
    participant S as Game Service
    participant D as MySQL

    P->>F: Select and move monster
    F->>A: POST move request
    A->>S: Validate request

    S->>D: Read current game state
    D-->>S: Return game data

    alt Valid move
        S->>D: Save game state and move history
        D-->>S: Saved successfully
        S-->>A: Move accepted
        A-->>F: HTTP 200
        F-->>P: Display updated board
    else Invalid move
        S-->>A: Reject move
        A-->>F: HTTP 400 / 403 / 409 / 422
        F-->>P: Display error message
    end

    Note over F,D: The server is the single source of truth
    F->>A: Poll GET /games/id
    A->>S: Request current state
    S->>D: Read saved game
    D-->>S: Game state
    S-->>A: Game state
    A-->>F: Updated JSON response
```

---

## 06. Game Engine Design

### Monster Combat Rules

```mermaid
flowchart LR

    V["VAMPIRE"]
    W["WEREWOLF"]
    G["GHOST"]

    V -->|Defeats| W
    W -->|Defeats| G
    G -->|Defeats| V

    V -->|Same type| V
    W -->|Same type| W
    G -->|Same type| G

    style V fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    style W fill:#fef3c7,stroke:#d97706,color:#78350f
    style G fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
```

| Rule | Description |
|---|---|
| Board | 10×10 squares |
| Players | 2–4 players |
| Placement | One new monster per turn |
| Spawn position | Player's own board edge |
| Movement | Horizontal or vertical; diagonal up to two squares |
| New monster | Cannot move until the next round |
| Collision | Combat based on monster type |
| Same monster type | Both monsters removed |
| Turn order | Fewest monsters first; random tie-break |
| Elimination | After losing 10 monsters |
| Winner | Last remaining player |

Monsters may move over friendly monsters but cannot
move over an opposing player's monsters.

---

## 07. Object-Oriented Class Design

```mermaid
classDiagram

    class User {
        -Long id
        -String username
        -String passwordHash
        -Role role
        +login()
        +logout()
    }

    class Game {
        -Long id
        -String status
        -int currentRound
        +startGame()
        +calculateTurnOrder()
        +endGame()
    }

    class Board {
        -int rows
        -int columns
        +validatePosition()
    }

    class Player {
        -Long id
        -int monstersLost
        +placeMonster()
        +moveMonster()
        +endTurn()
    }

    class Monster {
        <<abstract>>
        -Long id
        -int row
        -int column
        -boolean canMove
        +move()
        +getType()
    }

    class Vampire
    class Werewolf
    class Ghost

    class Move {
        -Long id
        -int fromRow
        -int fromColumn
        -int toRow
        -int toColumn
    }

    class GameService {
        +validateMove()
        +resolveCombat()
        +checkWinner()
    }

    Monster <|-- Vampire
    Monster <|-- Werewolf
    Monster <|-- Ghost

    Game "1" *-- "1" Board
    Game "1" *-- "2..4" Player
    User "1" -- "0..*" Player
    Player "1" *-- "0..*" Monster
    Game "1" *-- "0..*" Move

    GameService ..> Game
    GameService ..> Monster
```

---

## 08. Database Architecture

```mermaid
erDiagram

    USERS ||--o{ GAME_PLAYERS : participates
    GAMES ||--|{ GAME_PLAYERS : contains
    GAME_PLAYERS ||--o{ PIECES : owns
    GAMES ||--o{ MOVES : records
    PIECES ||--o{ MOVES : referenced_by
    USERS ||--|| STATISTICS : has

    USERS {
        int user_id PK
        string username
        string password_hash
        string role
        boolean suspended
    }

    GAMES {
        int game_id PK
        string status
        int current_round
        int current_player_id FK
        int winner_id FK
        boolean private_game
    }

    GAME_PLAYERS {
        int game_player_id PK
        int game_id FK
        int user_id FK
        int board_side
        int turn_position
        int monsters_lost
    }

    PIECES {
        int piece_id PK
        int game_player_id FK
        string monster_type
        int row_position
        int column_position
        boolean can_move
        boolean removed
    }

    MOVES {
        int move_id PK
        int game_id FK
        int piece_id FK
        string action_type
        int from_row
        int from_column
        int to_row
        int to_column
        int round_number
        datetime timestamp
    }

    STATISTICS {
        int statistic_id PK
        int user_id FK
        int games_played
        int wins
        int losses
    }
```

The database must preserve game state after a server
restart and retain move history for game review.

Database migrations and seed users for all three
roles will be included in the proposed design.

---

## 09. Role-Based Access Control

| Feature | Free | Paid | Moderator |
|---|:---:|:---:|:---:|
| Register and login | Yes | Yes | Yes |
| View own statistics | Yes | Yes | Yes |
| Join public games | Yes | Yes | Yes |
| Create 2-player games | Yes | Yes | Yes |
| Create 3–4-player games | No | Yes | Yes |
| Create private games | No | Yes | Yes |
| Maximum active games | 2 | Unlimited | Unlimited |
| View any game | No | No | Yes |
| End games early | No | No | Yes |
| Suspend users | No | No | Yes |
| Change user roles | No | No | Yes |

All permissions must be enforced by the backend.

---

## 10. Proposed REST API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /auth/register | Register user |
| POST | /auth/login | Authenticate user |
| POST | /auth/logout | Logout |
| GET | /games | List accessible games |
| POST | /games | Create game |
| GET | /games/{id} | Read game state |
| POST | /games/{id}/join | Join game |
| POST | /games/{id}/place | Place monster |
| POST | /games/{id}/moves | Move monster |
| POST | /games/{id}/end-turn | End turn |
| GET | /users/me/statistics | View statistics |
| PATCH | /admin/users/{id}/role | Change role |
| PATCH | /admin/users/{id}/suspension | Manage suspension |
| POST | /admin/games/{id}/end | End game early |

---

## 11. Proposed Project Structure

```text
monster-mayhem-ooad/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html
│   ├── game.html
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── api.js
│   │   ├── auth.js
│   │   └── game.js
│   └── assets/
│       └── monsters/
│
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/monstermayhem/
│       │   │       ├── controller/
│       │   │       ├── service/
│       │   │       ├── model/
│       │   │       ├── repository/
│       │   │       ├── security/
│       │   │       └── MonsterMayhemApplication.java
│       │   └── resources/
│       │       ├── application.properties
│       │       └── db/migration/
│       └── test/
│
├── documentation/
│   ├── requirements/
│   ├── uml/
│   ├── wireframes/
│   ├── database/
│   ├── test-plan/
│   └── oral-preparation/
│
├── .gitignore
└── README.md
```

---

## 12. Proposed Additional Features

| Feature | Description |
|---|---|
| Shield Power-Up | Temporary protection from combat |
| Bonus Movement | Special tile granting extra movement |
| Turn Timer | Configurable time limit for each turn |

These features are proposals and remain subject to
team agreement and design validation.

---

## 13. Development Roadmap

```mermaid
flowchart TD

    A["STEP 01 — Requirements Analysis"]
    B["STEP 02 — UML Design"]
    C["STEP 03 — Database Design"]
    D["STEP 04 — Backend Architecture"]
    E["STEP 05 — Frontend Wireframes"]
    F["STEP 06 — Features & Testing"]
    G["STEP 07 — Documentation & Oral"]

    A --> B --> C --> D --> E --> F --> G

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style G fill:#dcfce7,stroke:#16a34a,color:#14532d
```

### Progress Checklist

- [ ] Step 01 — Requirements and repository setup
- [ ] Step 02 — Use case, class and sequence diagrams
- [ ] Step 03 — Database schema and ERD
- [ ] Step 04 — Backend and REST API design
- [ ] Step 05 — Frontend and interface design
- [ ] Step 06 — Additional features and test plan
- [ ] Step 07 — Documentation and interactive oral

---

<div align="center">

### MONSTER MAYHEM

Analyse → Design → Model → Validate → Present

**Academic Software Engineering Project — 2026**

</div>
