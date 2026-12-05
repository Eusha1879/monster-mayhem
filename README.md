
<div align="center">

# MONSTER MAYHEM

### Mult
# Monster Mayhem

A multiplayer, turn-based strategy game where players deploy monsters, battle opponents and compete to become the last surviving player.

## System Architecture

```mermaid
flowchart TD
    U["👤 Players"] --> F

    subgraph FRONTEND["01 — Frontend"]
        F["Web Application"]
        F --> HTML["HTML — Structure"]
        F --> CSS["CSS — Styling"]
        F --> JS["JavaScript — Interaction"]
        HTML --> UI["Game Interface"]
        CSS --> UI
        JS --> UI
    end

    UI <-->|HTTP / JSON| API

    subgraph BACKEND["02 — Backend"]
        API["REST API"]
        API --> C["Java Controllers"]
        C --> S["Spring Boot Services"]
        S --> AUTH["Authentication & Roles"]
        S --> GAME["Game Engine"]
        S --> VALID["Move Validation"]
        GAME --> BATTLE["Battle System"]
        GAME --> TURN["Turn Management"]
        GAME --> BOARD["Board Management"]
        S --> R["Repository Layer"]
    end

    R <-->|SQL / JPA| DB

    subgraph DATABASE["03 — Database"]
        DB[("MySQL Database")]
        DB --> T1["Users"]
        DB --> T2["Games"]
        DB --> T3["Game Players"]
        DB --> T4["Monster Pieces"]
        DB --> T5["Move History"]
        DB --> T6["Statistics"]
    end

    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef database fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef user fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class F,HTML,CSS,JS,UI frontend
    class API,C,S,AUTH,GAME,VALID,BATTLE,TURN,BOARD,R backend
    class DB,T1,T2,T3,T4,T5,T6 database
    class U user
```

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java, Spring Boot |
| Communication | REST API, JSON |
| Database | MySQL |
| Security | Spring Security, JWT |
| System Design | UML, Mermaid |
| Testing | JUnit, Postman |
| Version Control | Git & GitHub |

## Game Logic

```mermaid
flowchart LR
    A["Player Login"] --> B["Create or Join Game"]
    B --> C["10 × 10 Game Board"]
    C --> D["Deploy Monster"]
    D --> E["Request Move"]
    E --> F{"Legal Move?"}
    F -->|No| E
    F -->|Yes| G["Resolve Battle"]
    G --> H["Save Game State"]
    H --> I{"Winner?"}
    I -->|No| J["Next Turn / Round"]
    J --> D
    I -->|Yes| K["Game Finished"]
```

## Monster Battle System

```mermaid
flowchart LR
    V["🧛 Vampire"] -->|Defeats| W["🐺 Werewolf"]
    W -->|Defeats| G["👻 Ghost"]
    G -->|Defeats| V

    classDef vampire fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef werewolf fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef ghost fill:#e0e7ff,stroke:#6366f1,color:#312e81

    class V vampire
    class W werewolf
    class G ghost
```

## User Roles

| Feature | Free | Paid | Moderator |
|---|:---:|:---:|:---:|
| Public Games | Yes | Yes | Yes |
| Two-Player Games | Yes | Yes | Yes |
| Three/Four-Player Games | No | Yes | Yes |
| Private Games | No | Yes | Yes |
| Unlimited Active Games | No | Yes | Yes |
| User Management | No | No | Yes |

## Development Roadmap

- [ ] Step 1 — Requirements and repository setup
- [ ] Step 2 — UML and object-oriented design
- [ ] Step 3 — MySQL database architecture
- [ ] Step 4 — Java backend and REST API
- [ ] Step 5 — Frontend and game interface
- [ ] Step 6 — Additional features and testing
- [ ] Step 7 — Documentation and final review

## Project Structure

```text
monster-mayhem/
│
├── frontend/
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── assets/
│
├── backend/
│   └── src/main/java/
│       ├── controller/
│       ├── service/
│       ├── model/
│       ├── repository/
│       └── security/
│
├── database/
│   ├── migrations/
│   └── seeds/
│
├── docs/
│   ├── uml/
│   └── architecture/
│
├── tests/
└── README.md
```

## Project Status

Under development — System Analysis & Design Phase.
player Turn-Based Strategy Game

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat-square)

**Object-Oriented Design · Full-Stack Architecture · REST API**

</div>

---

## 01. Project Overview

Monster Mayhem is a planned multiplayer strategy game
where 2–4 players compete on a 10×10 game board using
Vampires, Werewolves and Ghosts.

The project focuses on object-oriented software engineering,
client-server communication, secure authentication,
database persistence and server-side game logic.

---

## 02. System Architecture

```mermaid
flowchart TD

    P1["Player 1"] --> UI
    P2["Player 2"] --> UI
    P3["Player 3 / 4"] --> UI

    subgraph FRONTEND["01 · FRONTEND"]
        UI["Web Browser"]
        UI --> HTML["HTML — Structure"]
        UI --> CSS["CSS — Design"]
        UI --> JS["JavaScript — Behaviour"]
        HTML --> BOARD["Game Board & Dashboard"]
        CSS --> BOARD
        JS --> BOARD
    end

    BOARD <-->|"HTTP Requests / JSON"| API

    subgraph BACKEND["02 · BACKEND — SPRING BOOT"]
        API["REST API Controller"]
        API --> AUTH["Authentication Service"]
        API --> GAME["Game Service"]
        API --> USER["User Service"]

        GAME --> ENGINE["Game Engine"]
        ENGINE --> RULES["Movement & Battle Rules"]
        ENGINE --> TURN["Turn Management"]

        AUTH --> REPO["Repository Layer"]
        USER --> REPO
        RULES --> REPO
        TURN --> REPO
    end

    subgraph DATABASE["03 · DATABASE"]
        DB[("MySQL Database")]
        DB --- USERS["Users"]
        DB --- GAMES["Games"]
        DB --- PIECES["Monster Pieces"]
        DB --- MOVES["Move History"]
        DB --- STATS["Statistics"]
        DB --- GP["Game Players"]
    end

    REPO <-->|"SQL / JPA"| DB

    classDef player fill:#334155,color:#fff,stroke:#64748b
    classDef front fill:#1d4ed8,color:#fff,stroke:#60a5fa
    classDef back fill:#166534,color:#fff,stroke:#4ade80
    classDef data fill:#92400e,color:#fff,stroke:#f59e0b

    class P1,P2,P3 player
    class UI,HTML,CSS,JS,BOARD front
    class API,AUTH,GAME,USER,ENGINE,RULES,TURN,REPO back
    class DB,USERS,GAMES,PIECES,MOVES,STATS,GP data
```

---

## 03. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | HTML5 | Page structure |
| Frontend | CSS3 | Layout and visual design |
| Frontend | JavaScript | User interaction |
| Backend | Java | Object-oriented game logic |
| Framework | Spring Boot | Server and application services |
| Communication | REST API / JSON | Client-server communication |
| Database | MySQL | Persistent game data |
| Database Access | Spring Data JPA | Database operations |
| Security | Spring Security | Authentication and authorisation |
| Testing | JUnit / Postman | Logic and API testing |
| Design | UML / Draw.io | System modelling |
| Version Control | Git / GitHub | Source code management |

---

## 04. Game Mechanics

| Monster | Defeats | Defeated By |
|---|---|---|
| Vampire | Werewolf | Ghost |
| Werewolf | Ghost | Vampire |
| Ghost | Vampire | Werewolf |

```mermaid
flowchart LR
    V["Vampire"] -->|Defeats| W["Werewolf"]
    W -->|Defeats| G["Ghost"]
    G -->|Defeats| V

    style V fill:#7f1d1d,color:#fff
    style W fill:#78350f,color:#fff
    style G fill:#475569,color:#fff
```

### Core Rules

- 10×10 game board.
- Between 2 and 4 players.
- One monster placement per turn.
- Newly placed monsters cannot move until the next round.
- Horizontal and vertical movement across the board.
- Diagonal movement limited to two squares.
- Enemy monsters cannot be passed through.
- Identical monster types remove each other in combat.
- Players are eliminated after losing 10 monsters.
- The last remaining player wins.

---

## 05. Application Workflow

```mermaid
flowchart TD
    START([Start]) --> LOGIN["Register / Login"]
    LOGIN --> DASH["Player Dashboard"]
    DASH --> CHOICE{"Create or Join?"}
    CHOICE --> CREATE["Create Game"]
    CHOICE --> JOIN["Join Existing Game"]

    CREATE --> LOBBY["Game Lobby"]
    JOIN --> LOBBY
    LOBBY --> ROUND["Start Round"]
    ROUND --> TURN["Player Turn"]
    TURN --> PLACE["Place Monster — Optional"]
    PLACE --> MOVE["Move Existing Monsters"]
    MOVE --> VALID{"Valid Action?"}

    VALID -->|No| ERROR["Reject Action"]
    ERROR --> MOVE

    VALID -->|Yes| COMBAT["Resolve Battle If Required"]
    COMBAT --> SAVE["Update Database"]
    SAVE --> WIN{"Game Finished?"}

    WIN -->|Yes| RESULT["Winner & Statistics"]
    RESULT --> END([End])

    WIN -->|No| NEXT{"Round Complete?"}
    NEXT -->|No| TURN
    NEXT -->|Yes| ROUND

    style START fill:#166534,color:#fff
    style END fill:#166534,color:#fff
    style ERROR fill:#991b1b,color:#fff
```

---

## 06. Object-Oriented Class Design

```mermaid
classDiagram

    class User {
        -Long id
        -String username
        -String passwordHash
        -Role role
    }

    class Game {
        -Long id
        -GameStatus status
        -int currentRound
        +startGame()
        +endGame()
    }

    class Player {
        -Long id
        -int removedMonsters
        +placeMonster()
        +moveMonster()
    }

    class Board {
        -int width
        -int height
        +validatePosition()
    }

    class Monster {
        <<abstract>>
        -Long id
        -int x
        -int y
        -boolean canMove
        +move()
        +resolveCombat()
    }

    class Vampire
    class Werewolf
    class Ghost

    class Move {
        -Long id
        -int fromX
        -int fromY
        -int toX
        -int toY
    }

    Monster <|-- Vampire
    Monster <|-- Werewolf
    Monster <|-- Ghost

    User "1" -- "0..*" Player
    Game "1" *-- "2..4" Player
    Game "1" *-- "1" Board
    Player "1" -- "0..*" Monster
    Board "1" -- "0..*" Monster
    Game "1" *-- "0..*" Move
```

### OOP Principles

| Principle | Application |
|---|---|
| Encapsulation | Private attributes and controlled methods |
| Inheritance | Vampire, Werewolf and Ghost extend Monster |
| Abstraction | Abstract Monster base class |
| Polymorphism | Different monster combat behaviours |
| Composition | Game contains its Board |
| Association | Players control monster pieces |

---

## 07. Database Architecture

```mermaid
erDiagram

    USERS ||--o{ GAME_PLAYERS : participates
    GAMES ||--o{ GAME_PLAYERS : contains
    GAME_PLAYERS ||--o{ PIECES : owns
    GAMES ||--o{ MOVES : records
    USERS ||--o| STATISTICS : has
    PIECES ||--o{ MOVES : performs

    USERS {
        bigint id PK
        varchar username
        varchar password_hash
        varchar role
    }

    GAMES {
        bigint id PK
        varchar status
        int current_round
        json turn_order
        bigint current_player_id FK
        bigint winner_id FK
    }

    GAME_PLAYERS {
        bigint id PK
        bigint game_id FK
        bigint user_id FK
        int removed_monsters
        varchar board_side
    }

    PIECES {
        bigint id PK
        bigint player_id FK
        varchar monster_type
        int position_x
        int position_y
        boolean can_move
        boolean removed
    }

    MOVES {
        bigint id PK
        bigint game_id FK
        bigint piece_id FK
        varchar action_type
        int from_x
        int from_y
        int to_x
        int to_y
        datetime created_at
    }

    STATISTICS {
        bigint id PK
        bigint user_id FK
        int games_played
        int wins
        int losses
    }
```

Database migrations and seed data will be used to
initialise the database and create test users.

---

## 08. Frontend Wireframe

```text
+-------------------------------------------------------+
| MONSTER MAYHEM            Profile | Stats | Logout    |
+-------------------------------------------------------+
| ROUND: 03              CURRENT TURN: Player 1         |
+--------------------------------------+----------------+
|       10 x 10 GAME BOARD             | MONSTER PANEL  |
|                                      |                |
|  . . . . . . . . . .                 | [V] Vampire    |
|  . V . . . . . . . .                 | [W] Werewolf   |
|  . . . . . G . . . .                 | [G] Ghost      |
|  . . . . . . . . . .                 |                |
|  . . W . . . . . . .                 | [Place Monster]|
|  . . . . . . . . . .                 |                |
|  . . . . . . . . . .                 | PLAYER STATUS  |
|  . . . . . . W . . .                 | Player 1: 2    |
|  . . . . . . . . . .                 | Player 2: 3    |
|  . . . . . . . . . .                 |                |
|                                      | [End Turn]     |
+--------------------------------------+----------------+
| MOVE HISTORY: Vampire moved from A1 to A3             |
+-------------------------------------------------------+
```

---

## 09. REST API Design

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Authenticate user |
| POST | /api/auth/logout | Log out |
| GET | /api/games | View available games |
| POST | /api/games | Create game |
| POST | /api/games/{id}/join | Join game |
| GET | /api/games/{id} | Retrieve game state |
| POST | /api/games/{id}/place | Place monster |
| POST | /api/games/{id}/move | Move monster |
| POST | /api/games/{id}/end-turn | Finish turn |
| GET | /api/games/{id}/history | Retrieve moves |
| GET | /api/users/me/stats | Player statistics |
| PATCH | /api/admin/users/{id} | Manage user |
| POST | /api/admin/games/{id}/end | End game early |

### Client-Server Communication

```mermaid
sequenceDiagram
    actor Player
    participant UI as JavaScript Frontend
    participant API as REST Controller
    participant Service as Game Service
    participant DB as MySQL

    Player->>UI: Select monster and destination
    UI->>API: POST /api/games/id/move
    API->>Service: Authenticate and validate move
    Service->>DB: Retrieve game state
    DB-->>Service: Current game data

    alt Valid move
        Service->>DB: Save state and move history
        DB-->>Service: Transaction committed
        Service-->>API: Updated game state
        API-->>UI: 200 OK
        UI-->>Player: Refresh board
    else Invalid move
        Service-->>API: Reject move
        API-->>UI: 400 / 403 / 409 / 422
        UI-->>Player: Display error message
    end
```

The frontend retrieves updated game state through
periodic REST API polling.

---

## 10. Authentication and Permissions

| Feature | Free | Paid | Moderator |
|---|---|---|---|
| Register and login | Yes | Yes | Yes |
| Join public game | Yes | Yes | Yes |
| Create 2-player game | Yes | Yes | Yes |
| Create 3–4-player game | No | Yes | Yes |
| Private games | No | Yes | Yes |
| Active game limit | 2 | Unlimited | Unlimited |
| View all games | No | No | Yes |
| Manage users | No | No | Yes |
| End games early | No | No | Yes |

All permissions and move validations must be enforced
by the backend.

Passwords will be hashed and never stored as plain text.

---

## 11. Proposed Additional Features

- Player leaderboard.
- Game replay using recorded move history.
- Turn countdown timer.

These features are planned and subject to design review.

---

## 12. Project Directory

```text
monster-mayhem/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html
│   ├── game.html
│   ├── css/
│   ├── js/
│   └── assets/
│
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/monstermayhem/
│       │   │   ├── controller/
│       │   │   ├── service/
│       │   │   ├── repository/
│       │   │   ├── model/
│       │   │   ├── security/
│       │   │   ├── dto/
│       │   │   └── MonsterMayhemApplication.java
│       │   └── resources/
│       │       ├── application.properties
│       │       └── db/migration/
│       └── test/
│
├── database/
│   └── seed-data.sql
│
├── docs/
│   ├── requirements/
│   ├── uml/
│   ├── wireframes/
│   ├── architecture/
│   └── testing/
│
├── .gitignore
└── README.md
```

---

## 13. Development Roadmap

- [ ] Step 1 — Requirements and repository setup
- [ ] Step 2 — UML diagrams and system architecture
- [ ] Step 3 — MySQL database and ERD
- [ ] Step 4 — Java backend and REST API
- [ ] Step 5 — Frontend and game board
- [ ] Step 6 — Additional features and testing
- [ ] Step 7 — Documentation and final review

---

## 14. Development Progress

```mermaid
flowchart LR
    A["Requirements"] --> B["UML"]
    B --> C["Database"]
    C --> D["Backend"]
    D --> E["Frontend"]
    E --> F["Testing"]
    F --> G["Release"]

    style A fill:#166534,color:#fff
    style B fill:#334155,color:#fff
    style C fill:#334155,color:#fff
    style D fill:#334155,color:#fff
    style E fill:#334155,color:#fff
    style F fill:#334155,color:#fff
    style G fill:#334155,color:#fff
```

---

<div align="center">

### MONSTER MAYHEM

Designed with Object-Oriented Principles.

Built as a software engineering development project.

**Java · Spring Boot · JavaScript · MySQL**

</div>
