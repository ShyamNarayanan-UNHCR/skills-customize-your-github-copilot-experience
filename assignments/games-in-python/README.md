# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a word-guessing game in Python to practice strings, loops, conditionals, random selection, and user input.

## 📝 Tasks

### 🛠️ Select and Display the Hidden Word

#### Description
Create a predefined list of words and randomly select one for the player to guess. Display the word as underscores, with spaces between them.

#### Requirements
Completed program should:

- Store at least five words in a predefined list.
- Randomly select one word when a game starts.
- Display one underscore for each letter in the selected word.
- Reveal correctly guessed letters in their matching positions.

### 🛠️ Run the Guessing Game

#### Description
Let the player guess letters until they reveal the word or run out of attempts.

#### Requirements
Completed program should:

- Accept a letter guess from the player on each turn.
- Track and display the number of incorrect guesses remaining, starting with six.
- Reduce the remaining attempts when a guess is incorrect.
- End the game when the word is guessed or no attempts remain.
- Display a win message when the player guesses the word and a loss message when attempts run out.