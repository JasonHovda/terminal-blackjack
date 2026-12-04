
# Terminal Blackjack - Improved Edition

## Project Overview

This project was completed individually as part of the GitHub Repository Improvement Project. The objective was to adopt an existing Python application, identify opportunities for improvement, and implement new functionality using a GitHub development workflow.

## Original Repository

- Repository: terminal-blackjack
- Original Author: Harkin-13
- Original Repository: https://github.com/Harkin-13/terminal-blackjack

The original application is a terminal-based Blackjack game written in Python. It allows users to play against a dealer, draw cards, stand, and play multiple rounds. However, the original application did not track player performance, provide a betting system, or display game statistics.

## Implemented Improvements

### 1. Win/Loss Tracking System

A tracking system was implemented to record the player's wins, losses, and ties throughout a gaming session. The player's record is displayed after each completed round and carries over between rounds.

Feature branch: feature/win-loss-tracker

### 2. Virtual Betting System

A virtual betting system was implemented to make the game more interactive. Players begin with a virtual balance of $1,000 and can enter a wager before each round.

The system includes:
- A starting virtual balance of $1,000.
- User-defined wagers.
- Validation to prevent invalid wagers.
- Automatic balance updates after each round.
- A game-over condition when the balance reaches zero.

Feature branch: feature/betting-system

### 3. Game Statistics

A statistics feature was implemented to display the total number of games played and the player's overall winning percentage.

The total number of games is calculated by adding wins, losses, and ties. The winning percentage is calculated by dividing wins by total games played and multiplying by 100.

Feature branch: feature/game-statistics

## Installation and Run Instructions

### Requirements

- Python 3
- Git
- A terminal or Python development environment such as Visual Studio Code

### Installation

Clone this repository using the HTTPS URL available under the green Code button on GitHub.

Open the cloned repository in Visual Studio Code or navigate to the repository folder using a terminal.

Run the following command:

    python blackjack.py

Enter "play" when prompted to begin the game.

## Project Files

- blackjack.py: Contains the main gameplay logic, betting system, win/loss tracking, and game statistics.
- deck.py: Handles card deck functionality.
- player.py: Handles player and dealer functionality.
- README.md: Provides project documentation.

## Development Process

Each major improvement was developed on a separate GitHub feature branch. Changes were implemented and tested locally using Visual Studio Code.

Meaningful commits were created for each improvement, and the feature branches were pushed to GitHub. Pull requests were then created and merged into the main branch.

## Testing

Manual testing was performed throughout the development process using Visual Studio Code.

Testing focused on:
- Win, loss, and tie tracking.
- Preservation of player records between rounds.
- Starting virtual balance.
- Balance updates following game outcomes.
- Wager input validation.
- Total games played calculations.
- Winning percentage calculations.
- Compatibility between the three improvements.

## Known Limitations

- Player records and statistics reset when the application is closed.
- Virtual balances are not saved between sessions.
- All winning wagers use a simplified 1:1 payout.
- The application does not implement every traditional Blackjack rule.
- Winning percentage measures player performance but does not directly calculate the mathematical house edge.
- Testing was performed manually rather than through an automated testing suite.

## Generative AI Usage

ChatGPT was used throughout the development process to assist with planning improvements, generating and modifying Python code, troubleshooting errors, understanding GitHub commands, and preparing documentation.

I implemented the suggested changes in Visual Studio Code, ran the application, tested the functionality, and managed the GitHub branches, commits, pull requests, and merges.

## Conclusion

The improved Terminal Blackjack application successfully expands upon the original project by introducing performance tracking, virtual betting, and game statistics. These improvements provide a more interactive experience while maintaining the original application's terminal-based structure.

This project also provided practical experience with Python development, debugging, GitHub version control, feature branches, pull requests, and software documentation.
