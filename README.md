import random

print("***** Welcome to the World of Letters Legend *****\n")
Stage_name = input("Enter your Stage_name: ")
print("Hey", Stage_name, "! Let's quick start our game!")

questions = {
    "Easy": [
        {"q": "National animal of India?", "a": "TIGER"},
        {"q": "Red planet?", "a": "MARS"},
        {"q": "Largest land mammal?", "a": "ELEPHANT"}
    ],
    "Medium": [
        {"q": "Largest mammal on Earth?", "a": "BLUEWHALE"},
        {"q": "Longest river in the world?", "a": "NILE"},
        {"q": "Planet known as Gas Giant?", "a": "JUPITER"}
    ],
    "Hard": [
        {"q": "Famous playwright of Romeo and Juliet?", "a": "SHAKESPEARE"},
        {"q": "Country with the largest population?", "a": "CHINA"},
        {"q": "The process by which plants make food?", "a": "PHOTOSYNTHESIS"}
    ]
}

score_rules = {"Easy": 5, "Medium": 7, "Hard": 10}
level_map = {"1": "Easy", "2": "Medium", "3": "Hard"}

print("Choose a difficulty level to start:\n1. Easy\n2. Medium\n3. Hard")
level_choice = input("Enter level number (1/2/3): ").strip()

if level_choice not in level_map:
    print("Invalid level selected. Starting with Easy level by default.\n")
    level = "Easy"
else:
    level = level_map[level_choice]

score = 0
correct_count = 0
incorrect_count = 0
round_number = 1
all_used_words = []  # List to store all new words used

while True:
    print(f"\n--- Round {round_number} ---")
    print(f"Current Level: {level}")

    q = random.choice(questions[level])
    print("\nQ:", q["q"])

    max_len = int(input("Enter the max character length of the answer: "))
    print(f"Enter the answer character by character (max {max_len} characters):")
    answer_chars = []
    for i in range(max_len):
        ch = input(f"Character {i+1}: ").upper()
        answer_chars.append(ch)

    user_answer = "".join(answer_chars)
    correct_answer = q["a"].upper()
    print("Answer Entered →", user_answer)

    # Check if the answer is correct
    if user_answer == correct_answer:
        print("Correct Answer!")
        correct_count += 1
    else:
        print("Incorrect Answer! The correct answer was: {correct_answer}")
        incorrect_count += 1

    # Word-building section (runs regardless of correct/incorrect answer)
    print("\nNow, build words using characters from the answer!")
    print("Rules:")
    print("Choose a character from the answer.")
    print("Make a new word starting with that character.")
    print(f"Each valid word gives +{score_rules[level]} points.")
    print("Reusing words is not allowed.\n")

    used_words = set()

    while True:
        chosen_char = input(f"Choose a character from '{user_answer}': ").upper()
        if chosen_char not in user_answer:
            print("Invalid choice. Pick a character from the answer.")
            continue

        new_word = input(f"Make a new word using '{chosen_char}': ").strip().upper()
        if new_word.lower() in used_words:
            print("You already used this word!")
            continue

        if new_word[0].upper() == chosen_char:
            print(f"Valid! +{score_rules[level]} points")
            score += score_rules[level]
            used_words.add(new_word.lower())
            all_used_words.append(new_word)  # Save the word to the final list
        else:
            print("Invalid word. Must start with chosen character.")

        print("Total Score =", score)

        cont = input("\nDo you want to continue building words in this round? (yes/no): ").lower()
        if cont != "yes":
            break

    # Ask if the user wants another round
    play_more = input("\nDo you want another question? (yes/no): ").lower()
    if play_more == "yes":
        # Only ask for level change if playing another round
        change_level = input("Do you want to change the level for the next round? (yes/no): ").lower()
        if change_level == "yes":
            print("Choose a difficulty level:\n1. Easy\n2. Medium\n3. Hard")
            new_choice = input("Enter level number (1/2/3): ").strip()
            if new_choice in level_map:
                level = level_map[new_choice]
                print("Level changed to {level} for the next round!")
            else:
                print("Invalid selection. Keeping previous level.")
        round_number += 1
    else:
        # Game ends, display stats
        print("\n--- Game Over ---")
        print(f"Final Score for {Stage_name}: {score}")
        print(f"Correct Answers: {correct_count}")
        print(f"Incorrect Answers: {incorrect_count}")
        print(f"Words used: {all_used_words}")  # Display as Python-style list
        print("\nThanks for playing the Crossword Word Building Game!")
        break
