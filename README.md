<div align="center">

<h1>♠ INSCRYPTION ♠</h1>

<p><strong>A woodland card ritual, rebuilt as a Java terminal game.</strong></p>

<p>
  Draw carefully. Sacrifice wisely. Build a five-point lead before your opponent does.
</p>

<p>
  <img src="https://img.shields.io/badge/Java-23-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 23">
  <img src="https://img.shields.io/badge/JUnit-82_tests_passing-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="82 passing tests">
  <img src="https://img.shields.io/badge/Interface-Terminal-2F3136?style=for-the-badge&logo=gnometerminal&logoColor=white" alt="Terminal interface">
  <img src="https://img.shields.io/badge/Status-Complete-6A4C93?style=for-the-badge" alt="Project complete">
</p>

<p><sub>Two developers · Five weeks · One shared codebase</sub></p>

</div>

---

> *You wake in a dark cabin. Across the table, an opponent is already waiting. Between you lies a board, a deck, and a simple rule: tip the balance by five points.*

## The game at a glance

This project turns the core card-battle ideas of *Inscryption* into a complete command-line game. It is a focused adaptation rather than a scene-for-scene clone: the atmosphere is reduced to text, while the decisions around drawing, sacrificing, positioning, abilities, and survival remain at the centre of play.

| **3** matches | **13** animal types | **6** special abilities | **82** passing tests |
| :---: | :---: | :---: | :---: |
| Win the full run | Build different plays | Combine card effects | Protect the mechanics |

The interface and commands are in French. This README is in English for an international portfolio audience.

## Enter the cabin

| The board | The ritual |
| :---: | :---: |
| 📷 **Screenshot placeholder**<br>Add the board, hand, deck, score, and announced enemy cards here. | 📷 **Screenshot placeholder**<br>Add a combat result, card reward, or Sacrifice Stone interaction here. |

<!-- Suggested paths after adding images:
![Game board](docs/screenshots/game-board.png)
![Sacrifice Stone](docs/screenshots/sacrifice-stone.png)
-->

## One turn, six beats

```text
OPPONENT REVEALS  →  DRAW  →  SACRIFICE  →  DEPLOY  →  ATTACK  →  SURVIVE
```

1. The opponent reveals the cards planned for its next turn.
2. You may draw one card.
3. You may sacrifice creatures to generate blood.
4. You deploy as many affordable cards as the four available lanes allow.
5. Your creatures attack from left to right.
6. The opponent moves, the score shifts, and the next turn begins.

An unblocked creature attacks the score directly. A blocked creature damages the card facing it. Reach a five-point advantage to win the match; win all three matches to complete the game.

## What is hiding in the deck?

### Blood, bones, and board control

- **Blood** is produced by sacrificing creatures and is spent immediately on stronger cards.
- **Bones** accumulate when creatures die and unlock a different group of cards.
- **Obstacles** such as Rocks and Fir Trees occupy lanes until they are destroyed.
- **Flying creatures** ignore the opposing card and strike the score directly.
- **Position matters:** each of the four lanes can become an attack route, a shield, or a sacrifice opportunity.

### Six abilities, six ways to change a fight

| Ability | Effect |
| --- | --- |
| **Many Lives** | The creature stays on the board when sacrificed. |
| **Fledgling** | A young creature grows into a Wolf after two turns. |
| **Stinky** | Reduces the attack of the creature directly opposite it. |
| **Sprinter** | Moves to a free adjacent lane after attacking. |
| **Touch of Death** | Kills a creature after dealing damage to it. |
| **Sharp Quills** | Returns damage to an attacking creature. |

After the second match, the player chooses one of two reward cards. The **Sacrifice Stone** can then remove an ability from a creature on the board and transfer it to a creature in the player's hand.

### An opponent that shows its hand — almost

The automated opponent does more than place a random card. It reads the board, looks for exposed lanes and dangerous creatures, decides whether it needs an attacker or a defender, plans the sacrifices it can afford, and announces upcoming cards one turn in advance.

That preview creates the central tension: you know what is coming, but still have to decide whether to defend, race for points, or sacrifice part of your board to answer it.

## Speak to the table

| Command | What it does | Example |
| --- | --- | --- |
| `piocher` | Draws one card; available once per turn | `piocher` |
| `sacrifier <positions>` | Sacrifices one or more creatures | `sacrifier B1 B3` |
| `placer <card> <position>` | Plays a card from the hand | `placer 2 B1` |
| `fin` | Ends the current turn | `fin` |

The player's four board positions are `B1`, `B2`, `B3`, and `B4`. Invalid commands are rejected with an explanation so the player can try again without restarting the game.

## Under the hood

The implementation keeps terminal rendering separate from game rules. The main game controller advances turns and matches, players own their hands and resources, the board resolves combat, and cards encapsulate their individual behaviour.

```text
src/
├── Main.java                  Entry point
├── affichage/                 Board rendering, messages, and commands
└── mecaniques/
    ├── cartes/                Cards, obstacles, abilities, and card factory
    ├── joueurs/               Human, opponent, deck, resources, and board lanes
    └── jeu/                   Turn, match, and full-game orchestration

tests/                         JUnit test suite
uml/                           Five weekly PlantUML snapshots
deps/                          JUnit and Hamcrest JARs
```

| Layer | Main responsibility |
| --- | --- |
| `Partie` | Runs turns, matches, scoring, rewards, victory, and defeat. |
| `Joueur`, `Humain`, `Adversaire` | Manage hands, decks, resources, and player-specific decisions. |
| `Ligne` | Owns the four board positions and resolves attacks, movement, death, and sacrifice. |
| `Carte`, `Animal`, `Obstacle` | Model the cards and their combat behaviour. |
| `AffichageJeu`, `Commande`, `Choix` | Render the game and turn terminal input into valid actions. |

## Tested beyond the happy path

```text
JUnit 4.13.2
..................................................................................
OK (82 tests)
```

The automated suite covers cards, all six abilities, decks, placement, sacrifices, attacks, score limits, match state, and opponent behaviour. The final code compiles on **Java 23**, and all **82 tests pass**.

Automation was only half of the testing strategy. I also played complete games manually, deliberately trying unusual sequences, invalid inputs, empty resources, blocked lanes, and mechanic combinations. This exposed several infinite loops that could either trap the player or crash the game; those paths were investigated and fixed before delivery.

## Two developers, not two silos

We started without rigid feature ownership. Neither of us fully understood every original mechanic on day one, and new requirements changed how existing parts had to work. Assigning permanent files to one person would have made that evolution harder.

Our workflow was deliberately shared:

```text
PERSONAL BRANCHES  →  COORDINATE CHANGED FILES  →  REVIEW & MERGE  →  WEEKLY DELIVERY
```

- We discussed planned file changes during work sessions or on Discord.
- Both developers could revisit an existing solution when a clearer implementation emerged.
- Both of us integrated branches and resolved merge conflicts.
- Weekly delivery branches preserved working milestones throughout the five-week project.
- PlantUML diagrams evolved alongside the code instead of being produced only at the end.

Most initial UML drafts were produced by my teammate. My main focus was manual playtesting, finding edge cases, fixing the problems revealed by full playthroughs, and adapting the diagrams to the required conventions. I also created some weekly diagram files and contributed to the terminal interface, command handling, combat, card mechanics, and opponent logic. These were contributions to shared components, not claims of exclusive ownership.

## The hardest card to play

The greatest challenge was not Java syntax. It was understanding an unfamiliar game well enough to transform its rules into a smaller system that stayed consistent, playable, and testable.

We had to research mechanics from different sources, compare our interpretations, experiment through gameplay, and repeatedly adapt the design to the project requirements. A change to sacrifice rules could affect card placement; a new ability could change combat, movement, scoring, tests, and the class diagram at once.

## What I took from the table

- Unfamiliar rules become manageable when they are researched, discussed, and converted into small behaviours.
- Manual playthroughs reveal failures that isolated unit tests may never reach.
- Edge cases are part of the design, especially when loops and state transitions drive the application.
- UML is most useful when it follows the implementation throughout development.
- Shared ownership works when file changes are communicated before they collide.
- A coordinated team can finish something neither person fully understood at the beginning.

<details>
<summary><strong>Run the project</strong></summary>

### Requirements

- JDK 23
- IntelliJ IDEA, or a terminal with `javac` and `java`

### IntelliJ IDEA

1. Open the project directory.
2. Select JDK 23 as the project SDK.
3. Mark `src` as the Sources Root and `tests` as the Test Sources Root if they are not detected automatically.
4. Run `src/Main.java`.

### Terminal — macOS or Linux

From the project root:

```bash
mkdir -p out/production/project-inscryption
javac -encoding UTF-8 \
  -d out/production/project-inscryption \
  $(find src -name "*.java")
java -cp out/production/project-inscryption Main
```

To run the tests in IntelliJ IDEA, right-click the `tests` directory and select **Run 'All Tests'**.

</details>

<details>
<summary><strong>Scope and limitations</strong></summary>

The required gameplay loop was complete in the final submission, but this remains a deliberately scoped educational adaptation:

- It uses a text-based terminal interface.
- It focuses on the required card battles rather than the original game's full story, exploration, puzzles, and card collection.
- Gameplay messages and commands are available only in French.
- Dependencies are bundled as JAR files instead of being managed through Maven or Gradle.

</details>

---

<div align="center">

### The run is complete.

This repository preserves the final submitted version as a portfolio project.

<sub>Non-commercial educational project inspired by <em>Inscryption</em>.<br>Not affiliated with or endorsed by the game's developers or publishers.</sub>

</div>
