import csv
from collections import Counter


def analyze_csv(filename):
    total_rows = 0
    departments = Counter()
    statuses = Counter()

    with open(filename, mode="r", newline="", encoding="utf-8") as file:
        reader = csv.DictReader(file)
        for row in reader:
            total_rows += 1
            departments[row["department"]] += 1
            statuses[row["status"]] += 1

    print(f"Total Records: {total_rows}")
    print("\nBreakdown by Department:")
    for dept, count in departments.items():
        print(f"  - {dept}: {count}")

    print("\nBreakdown by Status:")
    for status, count in statuses.items():
        print(f"  - {status}: {count}")


if __name__ == "__main__":
    analyze_csv("data.csv")
