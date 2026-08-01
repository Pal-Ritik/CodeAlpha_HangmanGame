# CodeAlpha_HangmanGame
import random

# List of predefined words
words = ["python", "computer", "college", "student", "keyboard"]

# Select a random word
word = random.choice(words)

# Store guessed letters
guessed_letters = []

# Maximum incorrect guesses
max_attempts = 6
wrong_guesses = 0

print("===== WELCOME TO HANGMAN =====")

while wrong_guesses < max_attempts:
    # Display the current word
    display = ""
    for letter in word:
        if letter in guessed_letters:
            display += letter + " "
        else:
            display += "_ "

    print("\nWord:", display)

    # Check if the word is completely guessed
    if "_" not in display:
        print("\n🎉 Congratulations! You guessed the word:", word)
        break

    # Take user input
    guess = input("Enter a letter: ").lower()

    # Validate input
    if len(guess) != 1 or not guess.isalpha():
        print("Please enter only one alphabet letter.")
        continue

    # Check if already guessed
    if guess in guessed_letters:
        print("You already guessed that letter.")
        continue

    guessed_letters.append(guess)

    # Check guess
    if guess in word:
        print("✅ Correct!")
    else:
        wrong_guesses += 1
        print("❌ Wrong guess!")
        print("Remaining attempts:", max_attempts - wrong_guesses)

# Game Over
if wrong_guesses == max_attempts:
    print("\n💀 Game Over!")
    print("The correct word was:", word)
