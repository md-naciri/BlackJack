# Blackjack

A console Blackjack game in Java. You play against the dealer: draw cards, stand, and see who gets closer to 21.

## Classes

- `CardDesign`: draws the cards in the terminal
- `Shuffle`: builds and shuffles the deck
- `Game`: game rules and turns
- `GameMessages`: text shown to the player
- `Main`: entry point

## Run it

Compile and run `Main` from your IDE, or:

```bash
javac -d out $(find . -name "*.java")
java -cp out Main
```
