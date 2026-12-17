
<div align="center">
 Monster Mayhem Game Design full Stack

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

## Technology Stack design pattern 

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java,Python, Spring Boot |
| Communication | REST API, JSON |
| Database | MySQL |
| Security | Spring Security, JWT |
| System Design | UML, Mermaid |
| Testing | JUnit, Postman |
| Version Control | Git & GitHub |

div>
