import json
from pathlib import Path
from datetime import date

FILE = Path("tasks.json")


def load_tasks():
    if FILE.exists():
        try:
            data = json.loads(FILE.read_text(encoding="utf-8"))
            return data if isinstance(data, list) else []
        except (json.JSONDecodeError, OSError):
            print("Error loading tasks.")
    return []


def save_tasks(tasks):
    FILE.write_text(
        json.dumps(tasks, indent=4),
        encoding="utf-8"
    )


def add_task(tasks):
    title = input("Task title: ").strip()

    if not title:
        print("Task title is required.")
        return

    if any(task["title"].lower() == title.lower() for task in tasks):
        print("This task already exists.")
        return

    try:
        deadline = input("Deadline (YYYY-MM-DD): ").strip()
        date.fromisoformat(deadline)
    except ValueError:
        print("Invalid deadline.")
        return

    priority = input("Priority (low/medium/high): ").strip().lower()

    if priority not in ("low", "medium", "high"):
        print("Invalid priority.")
        return

    tasks.append({
        "title": title,
        "deadline": deadline,
        "priority": priority,
        "completed": False
    })

    save_tasks(tasks)
    print("Task added successfully.")


def complete_task(tasks):
    show_tasks(tasks)

    if not tasks:
        return

    try:
        index = int(input("Task number: ")) - 1
        if not 0 <= index < len(tasks):
            raise IndexError
    except (ValueError, IndexError):
        print("Invalid selection.")
        return

    tasks[index]["completed"] = True
    save_tasks(tasks)
    print("Task marked as completed.")


def show_tasks(tasks):
    if not tasks:
        print("No tasks available.")
        return

    print("\n--- Task List ---")

    for index, task in enumerate(tasks, 1):
        status = "Completed" if task["completed"] else "Pending"

        print(
            f"{index}. {task['title']} | "
            f"Deadline: {task['deadline']} | "
            f"Priority: {task['priority']} | {status}"
        )


def show_overdue(tasks):
    today = date.today()
    overdue = []

    for task in tasks:
        if not task["completed"]:
            deadline = date.fromisoformat(task["deadline"])
            if deadline < today:
                overdue.append(task)

    print("\n--- Overdue Tasks ---")

    if not overdue:
        print("No overdue tasks.")
        return

    for task in overdue:
        print(f"{task['title']} - Deadline: {task['deadline']}")


def show_report(tasks):
    total = len(tasks)
    completed = sum(task["completed"] for task in tasks)
    pending = total - completed

    print("\n--- Productivity Report ---")
    print(f"Total tasks: {total}")
    print(f"Completed tasks: {completed}")
    print(f"Pending tasks: {pending}")

    if total:
        print(f"Completion rate: {completed / total * 100:.1f}%")


def main():
    tasks = load_tasks()

    while True:
        print("\n1. Add task")
        print("2. Complete task")
        print("3. View tasks")
        print("4. View overdue tasks")
        print("5. Productivity report")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_task(tasks)
        elif choice == "2":
            complete_task(tasks)
        elif choice == "3":
            show_tasks(tasks)
        elif choice == "4":
            show_overdue(tasks)
        elif choice == "5":
            show_report(tasks)
        elif choice == "6":
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
    
