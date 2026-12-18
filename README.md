# Monster Mayhem | OOAD Design

**CCT College Dublin | Object-Oriented Analysis and Design | Group Assessment (60%)**

Monster Mayhem is a proposed multiplayer, turn-based strategy game for two to four players. Players control Vampires, Werewolves and Ghosts on a 10 × 10 board. This repository contains the **editable design diagrams** for the coursework, not a fully implemented game.

## Design files

| Assignment section | Diagram | File |
|---|---|---|
| Part 3: UML Use Case Analysis | Use Case Diagram | [Use_Case_Diagram.drawio](Part-3-Use-Case/Use_Case_Diagram.drawio) |
| Part 4: Object-Oriented UML Design | UML Class Diagram | [UML_Class_Diagram.drawio](Part-4-UML-Design/UML_Class_Diagram.drawio) |
| Part 4 | Monster Movement Sequence | [Monster_Movement_Sequence.drawio](Part-4-UML-Design/Monster_Movement_Sequence.drawio) |
| Part 4 | Game Creation Sequence | [Game_Creation_Sequence.drawio](Part-4-UML-Design/Game_Creation_Sequence.drawio) |
| Part 5: Technical Architecture | Client–Server Architecture | [Client_Server_Architecture.drawio](Part-5-Technical-Architecture/Client_Server_Architecture.drawio) |
| Part 5 | MySQL Database ER Diagram | [MySQL_Database_ERD.drawio](Part-5-Technical-Architecture/MySQL_Database_ERD.drawio) |
| Part 5 | REST API Design | [REST_API_Design.drawio](Part-5-Technical-Architecture/REST_API_Design.drawio) |
| Part 5 | Authentication and Security | [Authentication_Security.drawio](Part-5-Technical-Architecture/Authentication_Security.drawio) |

Each `.drawio` file can be opened and edited in [diagrams.net](https://app.diagrams.net/).

## Proposed system design

- **Game design:** 10 × 10 board, 2–4 players, three monster types, round-based turns, movement and combat.
- **Backend:** server-side move validation, role checks and an authoritative game state.
- **Communication:** REST API requests and responses.
- **Persistence:** a proposed MySQL schema for accounts, games, pieces, moves and statistics.
- **Account roles:** Free, Paid and Moderator, with different permissions.
- **Additional proposed features:** visual game replay, turn timer and private invitation codes.

## Assessment and implementation status

These files document an **initial proposed design**. They do not prove that the REST endpoints, authentication service, MySQL migrations, seed data, tests or game implementation have been built or executed. Any required implementation evidence should be submitted separately according to the lecturer's assessment instructions.

The final Word report and any academic integrity / AI-use declaration should be reviewed against the official assignment brief before Moodle submission.
