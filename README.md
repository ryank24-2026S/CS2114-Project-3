# Poker Night — CS 2114 Project 3

## Deliverable 5: Final Build

Poker Night is a local multiplayer Texas Hold'em game written in Java. Players join a table, receive two private cards, and compete through betting, checking, calling, raising, folding, and going all-in. The program manages betting turns, blinds, community cards, hand evaluation, chip distribution, and session-level player statistics.

## Running the Project

From the repository root, compile the application:

```bash
mkdir -p out
javac -d out $(find src/poker -maxdepth 1 -name "*.java" ! -name "*Test.java")
```

### Run the Model Independently

```bash
java -cp out poker.ModelDriver
```

ModelDriver simulates a complete poker hand independently of the controller and view. It displays the community cards, player cards, results, and final chip balances.

### Run the Console View

```bash
java -cp out poker.ConsoleView
```

The project can also be imported into Eclipse, where `ModelDriver` and `ConsoleView` can be run as Java applications.

### Available Commands

| Command | Description |
|---|---|
| `join NAME` | Add a player |
| `start` | Start a hand |
| `status` | Display the current game state |
| `hand` | View the current player's cards |
| `check` | Check |
| `call` | Match the current bet |
| `bet AMOUNT` | Place a bet |
| `raise AMOUNT` | Raise the total bet |
| `fold` | Fold the current hand |
| `allin` | Bet all remaining chips |
| `stats` | Display statistics for all players |
| `stats NAME` | Display individual player statistics |
| `next` | Start the next hand |
| `help` | Display available commands |
| `quit` | Exit the program |

Players start with 100 chips by default. The game supports up to six players and uses blinds of 1 and 2 chips.

The correct action depends on the current betting situation. A raise amount represents the total bet for the current betting round.

## Minimum Viable Product

- Adding players to a poker table
- Creating, shuffling, and dealing cards
- Managing player chip balances
- Managing betting rounds and player turns
- Supporting standard poker actions
- Dealing community cards
- Evaluating poker hands
- Determining winners and distributing chips
- Starting additional hands
- Handling invalid commands and inputs

## System Architecture

The project follows the Model-View-Controller (MVC) design pattern.

### Model

`PokerModel` manages the main game logic, including player management, betting, blinds, community cards, turn progression, pot distribution, and player statistics.

Supporting model classes include:

- `Player`: Stores player information, cards, chip balances, betting state, and statistics.
- `Card`: Represents a playing card with a rank and suit.
- `Deck`: Creates, shuffles, and deals cards.
- `TurnQueue`: Manages the order of player turns.
- `HandEvaluator`: Evaluates and compares poker hands.

The project also contains `BettingRound`, which represents betting-round information and has dedicated unit tests. However, it is not integrated into the final `PokerModel` implementation because betting-round information is managed directly within the model.

### Controller

`PokerController` processes user commands, validates input, calls the appropriate model methods, and returns responses or error messages.

### View

`ConsoleView` provides the user interface and displays menus, cards, player information, and game results.

`CardRenderer` formats playing cards for display in the console.

The view displays game information without being responsible for the underlying poker rules.

### System Diagram

```text
              User
                |
                v
           ConsoleView <--- CardRenderer
                |
                v
         PokerController
                |
                v
           PokerModel <--- ModelDriver
                |
    +-----------+-----------+---------------+
    |           |           |               |
  Player       Deck     TurnQueue     HandEvaluator
    |           |
    +-- Card ---+

ConsoleView also reads game state from PokerModel.

BettingRound exists as a separate tested class but
is not integrated into PokerModel.
```

## Queue Implementation

`TurnQueue` uses Java's `Queue` interface with a `LinkedList` implementation.

Players are added to the queue based on betting order. After a player acts, the model determines which players still need to act and manages the queue accordingly.

This keeps turn management separate from the user interface and provides a structured way to manage betting rounds.

## D4 Change Feature: Player Statistics

Our non-trivial change feature was the addition of session-level player statistics.

The feature tracks:

- Hands played
- Hands won
- Net chips gained or lost

`Player` stores the statistics and provides methods for updating and retrieving them, including `recordHandPlayed()`, `recordHandWon()`, `getNetChips()`, and `getStatistics()`.

`PokerModel` updates the statistics when hands finish and provides the `getPlayerStats()` and `getAllPlayerStats()` methods.

`PokerController` processes the `stats` and `stats NAME` commands, while `ConsoleView` makes these commands accessible to users.

Net chips are calculated using the difference between a player's current chip balance and starting chip balance.

Statistics are maintained throughout the current session but are not saved after the program closes.

## Changes From the Original Specification

Our overall MVC structure remained consistent, but several implementation decisions changed during development.

Originally, we planned for `BettingRound` to manage the current bet, minimum raise, and completion of betting rounds. We instead managed these values directly within `PokerModel` because they were closely connected to turn management and game state.

We also originally planned to use a `HandRank` enum. Instead, `HandEvaluator.HandValue` uses numerical categories to simplify hand comparisons.

For the player statistics feature, we calculated net chips using the player's starting and current balances rather than maintaining a separate variable. We also added support for viewing statistics for either an individual player or the entire table.

Our testing expanded beyond the initial prototype to include dedicated JUnit test classes for the major model components.

These changes simplified the implementation while maintaining the overall MVC structure.

## Error Handling

The program includes validation for invalid inputs and actions, including:

- Blank or duplicate player names
- Invalid chip amounts
- Starting a game without enough players
- Invalid betting actions
- Unknown commands
- Requests for nonexistent players
- Actions attempted at inappropriate points in the game

The controller catches common invalid-input exceptions and returns error messages instead of allowing those exceptions to crash the program.

## Testing

The project includes the following JUnit 4 test files:

- `BettingRoundTest.java`
- `CardTest.java`
- `DeckTest.java`
- `HandEvaluatorTest.java`
- `PlayerTest.java`
- `PokerModelTest.java`
- `TurnQueueTest.java`

The tests cover normal operations and invalid inputs, including card validation, deck operations, chip management, hand evaluation, player creation, betting-round information, and turn queue behavior.

### Running the Tests

1. Import the project into Eclipse.
2. Ensure JUnit 4 is included in the project's build path.
3. Right-click the project or individual test class.
4. Select **Run As > JUnit Test**.

### Testing Player Statistics

The player statistics feature can be tested manually by completing a hand and using the `stats` and `stats NAME` commands.

The previous deliverable included manual verification of the statistics feature through the console. Additional dedicated unit tests for the statistics methods would improve automated test coverage.

## What Went Well

Separating the model, controller, and view made it easier for team members to work on different parts of the project.

The model could be developed and tested independently without requiring a completed user interface. This was particularly useful when testing classes such as `Card`, `Deck`, and `TurnQueue`.

`ModelDriver` also allowed us to simulate a complete poker hand without interacting with the console interface. Changes to the console layout and card rendering could be made without modifying the underlying poker rules.

Adding player statistics demonstrated the benefits of separation of concerns. The model handled the statistics, the controller processed the commands, and the view displayed the information.

Supporting classes such as `Deck`, `Card`, `TurnQueue`, and `HandEvaluator` did not require statistics-specific changes.

## What Could Be Improved

MVC occasionally introduced additional complexity because even relatively simple features required communication between multiple classes.

For example, numbered menu selections in `ConsoleView` are converted into text commands that `PokerController` then parses. Using structured actions instead of strings could simplify communication between these components.

The controller and view also have some access to `Player` objects, which creates additional dependencies on the model's internal structure.

Another area for improvement is `Player.getStatistics()`, which formats statistics into text within the model. Returning the raw statistical values and allowing the view to format them would improve separation of concerns.

If we were starting over, we would consider creating a separate `PlayerStatistics` class. This would reduce the responsibilities of `Player` and make it easier to expand and test the statistics feature independently.

We would also prioritize additional testing for complete hands, repeated hands, ties, side pots, and other complicated gameplay situations.

## Stretch Goals and Limitations

Session-level player statistics were completed as the required D4 change feature.

The model also includes logic for all-in betting, side pots, ties, and pot distribution. Additional testing would improve confidence in these more complicated gameplay situations.

The console interface includes formatted card displays and menus to improve the user experience.

Online multiplayer, computer-controlled opponents, persistent statistics, and a graphical poker table were not implemented.

## Final Demonstration

The final demonstration will show:

1. Launching the console application and adding players.
2. Starting a poker hand.
3. Performing betting actions and demonstrating turn management.
4. Entering invalid input and showing how the program handles it.
5. Completing a hand and displaying individual and table-wide statistics.
6. Demonstrating the JUnit test suite.

## Work Attribution

| Class or Test File | Team Member(s) | Contribution |
|---|---|---|
| `PokerModel.java` | Ryan | Wrote main model implementation |
| `PokerModelTest.java` | Mayank | Wrote model tests |
| `Player.java` | Aaron | Wrote player implementation |
| `PlayerTest.java` | Mayank | Wrote player tests |
| `Card.java` | Elias | Wrote card implementation |
| `CardRenderer.java` | Ryan | Wrote card rendering implementation |
| `CardTest.java` | Mayank | Wrote card tests |
| `ConsoleView.java` | Ryan | Wrote console view implementation |
| `Deck.java` | Elias | Wrote deck implementation |
| `DeckTest.java` | Mayank | Wrote deck tests |
| `BettingRound.java` | Mayank | Wrote betting-round implementation |
| `BettingRoundTest.java` | Mayank | Wrote betting-round tests |
| `TurnQueue.java` | Aaron | Wrote turn queue implementation |
| `TurnQueueTest.java` | Elias | Wrote turn queue tests |
| `HandEvaluator.java` | Mayank | Wrote hand evaluation implementation |
| `HandEvaluatorTest.java` | Mayank | Wrote hand evaluation tests |
| `PokerController.java` | Mayank | Wrote controller implementation |
| `ModelDriver.java` | Ryan | Wrote independent model driver |

The team also collaborated on integration, debugging, testing, and the implementation of the player statistics feature.

## GenAI Usage

Since Deliverable 4, GenAI (ChatGPT) has been used to review the final deliverable requirements, identify potential gaps in testing coverage, and assist with organizing and revising the final README.

GenAI was also used to assist with drafting an individual reflection and creating the final presentation.

AI-generated suggestions were compared against the existing repository and implementation to identify inaccuracies and areas requiring further verification.

## Individual Reflections

Individual project reflections are located in the [writeups](writeups/) directory.
