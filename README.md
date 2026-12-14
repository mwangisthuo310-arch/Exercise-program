# Exercise-program
A simple program to help organize my daily exercise routine

import json
import os
from datetime import datetime, date

DATA_FILE = "exercise_data.json"

# Default weekly exercise routine
DEFAULT_ROUTINE = {
    "Monday": ["Walking - 20 minutes", "Push-ups - comfortable sets",
               "Squats - comfortable sets"],
    "Tuesday": ["Walking - 20 minutes", "Plank - comfortable holds",
                "Stretching - 10 minutes"],
    "Wednesday": ["Walking - 20 minutes", "Lunges - comfortable sets",
                  "Push-ups - comfortable sets"],
    "Thursday": ["Light walking - 20 minutes",
                 "Stretching - 10 minutes"],
    "Friday": ["Walking - 20 minutes", "Squats - comfortable sets",
               "Plank - comfortable holds"],
    "Saturday": ["Cycling or walking - 30 minutes",
                 "Full-body mobility"],
    "Sunday": ["Rest and recovery"]
}


def load_data():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r") as file:
            return json.load(file)

    return {
        "routine": DEFAULT_ROUTINE,
        "history": []
    }


def save_data():
    with open(DATA_FILE, "w") as file:
        json.dump(data, file, indent=4)


data = load_data()


def show_routine():
    print("\n====== WEEKLY EXERCISE PLAN ======")

    for day, exercises in data["routine"].items():
        print(f"\n{day}:")
        for exercise in exercises:
            print(f"  - {exercise}")


def log_workout():
    print("\n====== LOG YOUR WORKOUT ======")

    today = date.today()
    day = today.strftime("%A")

    exercises = data["routine"].get(day, [])

    print(f"\nToday is {day}")
    print("Today's exercises:")

    completed = []

    for exercise in exercises:
        answer = input(f"\nDid you complete {exercise}? (y/n): ")
        if answer.lower() == "y":
            completed.append(exercise)

    record = {
        "date": str(today),
        "day": day,
        "completed": completed,
        "total": len(exercises)
    }

    data["history"].append(record)
    save_data()

    print("\nWorkout record saved!")
    print(f"Completed: {len(completed)}/{len(exercises)}")


def add_exercise():
    print("\n====== ADD NEW EXERCISE ======")

    days = list(data["routine"].keys())

    for index, day in enumerate(days, 1):
        print(f"{index}. {day}")

    try:
        choice = int(input("\nChoose a day: "))

        if choice < 1 or choice > len(days):
            print("Invalid day.")
            return

        selected_day = days[choice - 1]

        exercise = input("Enter exercise name: ").strip()

        if exercise:
            data["routine"][selected_day].append(exercise)
            save_data()
            print("Exercise added successfully!")
        else:
            print("Exercise name cannot be empty.")

    except ValueError:
        print("Please enter a valid number.")


def show_progress():
    print("\n====== YOUR EXERCISE PROGRESS ======")

    history = data["history"]

    if not history:
        print("No workouts recorded yet.")
        return

    total_sessions = len(history)
    total_completed = sum(len(x["completed"]) for x in history)
    total_planned = sum(x["total"] for x in history)

    print(f"Recorded sessions: {total_sessions}")
    print(f"Exercises completed: {total_completed}")
    print(f"Exercises planned: {total_planned}")

    if total_planned > 0:
        percentage = (total_completed / total_planned) * 100
        print(f"Completion rate: {percentage:.1f}%")

    print("\nRecent workout history:")

    for record in history[-7:]:
        print(
            f"{record['date']} | "
            f"{len(record['completed'])}/"
            f"{record['total']} completed"
        )


def show_history():
    print("\n====== WORKOUT HISTORY ======")

    if not data["history"]:
        print("No workout history available.")
        return

    for record in data["history"]:
        print(f"\nDate: {record['date']}")
        print(f"Day: {record['day']}")
        print("Completed exercises:")

        if record["completed"]:
            for exercise in record["completed"]:
                print(f"  ✓ {exercise}")
        else:
            print("  No exercises recorded.")


def main():
    while True:
        print("\n================================")
        print("      EXERCISE ROUTINE MANAGER")
        print("================================")
        print("1. View weekly routine")
        print("2. Log today's workout")
        print("3. Add a new exercise")
        print("4. View exercise progress")
        print("5. View workout history")
        print("6. Exit")

        choice = input("\nSelect an option (1-6): ")

        if choice == "1":
            show_routine()

        elif choice == "2":
            log_workout()

        elif choice == "3":
            add_exercise()

        elif choice == "4":
            show_progress()

        elif choice == "5":
            show_history()

        elif choice == "6":
            print("\nYour exercise data has been saved.")
            print("Keep moving and stay consistent!")
            break

        else:
            print("Invalid choice. Please try again.")


if __name__ == "__main__":
    main()
