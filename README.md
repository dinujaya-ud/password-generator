# Password Generator

A lightweight command-line password generator written in Python. Choose how many letters, numbers, and symbols you want, and the program creates a password with those counts in a randomized order.

## Screenshot

![Password Generator running in the IDE](Screenshots/Password_Generator_cropped.png)

## Requirements

- Python 3.8 or later
- No third-party packages are required

## Run the program

Open a terminal in the project directory and run:

```bash
python generator.py
```

On some systems, use `python3` instead:

```bash
python3 generator.py
```

Enter the requested number of letters, numbers, and symbols. The generator prints a password containing those character counts, in shuffled order.

## Character sets

- **Letters:** uppercase and lowercase English letters (`A-Z`, `a-z`)
- **Numbers:** digits (`0-9`)
- **Symbols:** `! # $ % & ( ) * + @`

## Notes

The program uses Python's `random` module. It is intended as a simple learning project; for passwords protecting important accounts, use a generator designed for security-sensitive use.
