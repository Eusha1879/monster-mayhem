# Monster Mayhem | OOAD Design
Monster Mayhem is a proposed multiplayer, turn-based strategy game for two to four players. Players control Vampires, Werewolves and Ghosts on a 10 × 10 board. This repository contains the **editable design diagrams** for the coursework, not a fully implemented game.

## Design files

| Assignment section | Diagram | File |
|---|---|---|
| UML Use Case Analysis and Design | Use Case Diagram | [Use_Case_Diagram.drawio](UML-Use-Case-Analysis-and-Design/Use_Case_Diagram.drawio) |
| Object-Oriented UML Design | UML Class Diagram | [UML_Class_Diagram.drawio](Object-Oriented-UML-Design/UML_Class_Diagram.drawio) |
|  | Monster Movement Sequence | [Monster_Movement_Sequence.drawio](Object-Oriented-UML-Design/Monster_Movement_Sequence.drawio) |
|  | Game Creation Sequence | [Game_Creation_Sequence.drawio](Object-Oriented-UML-Design/Game_Creation_Sequence.drawio) |
| Technical Architecture and System Design | Client–Server Architecture | [Client_Server_Architecture.drawio](Technical-Architecture-and-System-Design/Client_Server_Architecture.drawio) |
|  | MySQL Database ER Diagram | [MySQL_Database_ERD.drawio](Technical-Architecture-and-System-Design/MySQL_Database_ERD.drawio) |
|  | REST API Design | [REST_API_Design.drawio](Technical-Architecture-and-System-Design/REST_API_Design.drawio) |
|  | Authentication and Security | [Authentication_Security.drawio](Technical-Architecture-and-System-Design/Authentication_Security.drawio) |

Each `.drawio` file can be opened and edited in [diagrams.net](https://app.diagrams.net/).

## Proposed system design

- **Game design:** 10 × 10 board, 2–4 players, three monster types, round-based turns, movement and combat.
- **Backend:** server-side move validation, role checks and an authoritative game state.
- **Communication:** REST API requests and responses.
- **Persistence:** a proposed MySQL schema for accounts, games, pieces, moves and statistics.
- **Account roles:** Free, Paid and Moderator, with different permissions.
- **Additional proposed features:** visual game replay, turn timer and private invitation codes.



