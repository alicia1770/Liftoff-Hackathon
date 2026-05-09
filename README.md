# Liftoff-Hackathon

# Get the player's choice
player_choice = "None"
choices=["rock","paper","scissors"]
while player_choice not in choices:
    player_choice = input("Chose, rock, paper or scissors: ").lower().strip()

# Get the computer's choice
from random import choice
computer_choice = choice(choices)

# Print the choices
print(f"You played {player_choice}")
print(f"I played {computer_choice}")

# Decide who wins
if player_choice == "rock" and computer_choice == "scissors":
    print("You win!")

if player_choice == "paper" and computer_choice == "scissors":
    print("You lose!")

if player_choice == "scissors" and computer_choice == "paper":
    print("You win!")

if player_choice == "rock" and computer_choice == "paper":
    print("You lose!")

if player_choice == "paper" and computer_choice == "rock":
    print("You win!")

if player_choice == "scissors" and computer_choice == "rock":
    print("You lose!")

if player_choice == computer_choice:
    print("We tied!")


