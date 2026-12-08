# Number guessing game

The computer picks a number between 1 and 100 and gives you a limited number of guesses, with "too high" / "too low" feedback after each attempt.

## Features

- Easy mode (10 guesses) and hard mode (5 guesses)
- Input validation for the mode and for out-of-range guesses
- Replay loop, ASCII banner from `art.py`

## Run

```bash
python3 guess_the_number.py
```

## Example

```
Select gamemode: type 'e' for easy or 'h' for hard: e
You have 10 attempts remaining to guess the number.
Make a guess: 50
Too high.
```
