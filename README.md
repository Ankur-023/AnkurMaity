import time
import sys
import os

girlfriend_name = "Shreya"

# Typing animation
def type_writer(text, speed=0.05):
    for char in text:
        sys.stdout.write(char)
        sys.stdout.flush()
        time.sleep(speed)
    print()

# Loading animation
def loading_animation(message, duration=3):
    type_writer(message)
    for _ in range(duration):
        for dot in ["   ", ".  ", ".. ", "..."]:
            sys.stdout.write("\rThinking" + dot)
            sys.stdout.flush()
            time.sleep(0.5)
    print("\n")

# Heart animation
def heart_animation():
    heart = [
        "   **     **   ",
        " ******  ****** ",
        "****************",
        " ****************",
        "  **************",
        "   ************",
        "    **********",
        "      ******",
        "       ****",
        "        **"
    ]

    for _ in range(3):
        os.system('cls' if os.name == 'nt' else 'clear')
        for line in heart:
            print(line)
        time.sleep(0.5)
        os.system('cls' if os.name == 'nt' else 'clear')
        time.sleep(0.3)

# Forgiveness simulation
def forgiveness_meter():
    forgiveness = 0
    while forgiveness < 100:
        forgiveness += 10
        sys.stdout.write(f"\rForgiveness Loading: {forgiveness}% ❤️")
        sys.stdout.flush()
        time.sleep(0.5)
    print("\nForgiveness Achieved 💕\n")

# Main Apology Script
type_writer("💔 ALERT: Shreya is angry...")
loading_animation("Analyzing mistake...")
type_writer("Conclusion: It is completely my fault. No excuses.\n")

type_writer(f"Dear {girlfriend_name},")
type_writer("I know I hurt you.")
type_writer("I accept my mistake with full responsibility.")
type_writer("Please show mercy on this foolish but loving boyfriend 🥺")
type_writer("I promise to improve and become better for you.\n")

time.sleep(1)
heart_animation()

forgiveness_meter()

type_writer("🌹 SPECIAL MESSAGE 🌹\n")
type_writer(f"Happy Rose Day, {girlfriend_name}! 🌹")
type_writer("You are the most beautiful rose in my life.")
type_writer("Even when you're angry, you are still my favorite person.")
type_writer("Thank you for being with me.")
type_writer("I love you more than words can explain ❤️")

print("\nProgram Status: Waiting for hug instead of anger 🤗")
