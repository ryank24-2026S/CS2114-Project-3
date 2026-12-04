# Project 3 - Individual Reflection

**Elias Dejene**

## 1. What changed from the spec, and why?

Originally, we planned for BettingRound to manage betting-round information. However, we ended up managing this information directly within PokerModel because it was closely connected to the turn queue and overall game state. We also replaced the planned HandRank enum with numerical categories to simplify hand comparisons.

## 2. What does separation of concerns mean to you after this project?

Initially, I understood separation of concerns as simply dividing code into different classes. After this project, I understand that it is more about giving each class a specific responsibility. This makes the program easier to understand, test, and modify without affecting unrelated parts of the code.

## 3. Where did keeping the model and view apart pay off?

My contributions included implementing Card and Deck, writing tests for TurnQueue, and working on documentation. Keeping the model and view separate allowed these classes to be developed and tested without relying on the user interface. ModelDriver also allowed us to simulate a complete hand without using ConsoleView.

## 4. What did adding your D4 feature reveal about your design, and what would you draw differently if you started over?

Adding player statistics showed that our design could support new features without restructuring the entire program. Classes such as Card, Deck, and TurnQueue did not require statistics-specific changes. However, Player became responsible for both storing and formatting statistics. If I started over, I would consider creating a separate PlayerStatistics class and leaving the formatting to the view.

## 5. Where did MVC feel like overhead, and how did you handle it?

MVC sometimes made simple features require more work because information had to pass through multiple classes. Adding statistics required changes to the model, controller, and view. We handled this by keeping each component responsible for its own part of the feature. Although it required additional work, it made the overall implementation more organized.

## 6. How did your approach to using GenAI shift across all three projects?

Across the three projects, I became more intentional about how I used GenAI. Rather than focusing solely on getting an output, I used it to understand concepts, review code, identify potential issues, and organize documentation. During Project 3, it helped identify gaps in our testing coverage and review our work against the deliverable requirements. I also learned that generated suggestions need to be verified against the actual implementation.
