# Python Feedback Analysis

A beginner-friendly Python program that collects, cleans, and analyzes textual survey feedback using core Python concepts (dictionaries, lists, loops, string methods, sets, and functions).

## Features
* **Preloaded Dataset:** Starts with 10 sample survey entries (`S_No`, `Name`, `Feedback`, and `Rating`).
* **Add New Feedback:** Prompts the user to add more entries with automatic serial numbering starting from 11.
* **Text Cleaning:** Removes punctuation (`.`, `,`, `!`, `?`), converts text to lowercase, and trims extra spaces using `.replace()`, `.split()`, and `' '.join()`.
* **Word Count Insights:** Counts how many feedbacks contain specific keywords (`good`, `poor`, `excellent`) using a case-insensitive function.
* **Summary & Sorting:** Displays the cleaned data, average rating, longest feedback (by word count), unique words used, and entries sorted by rating (highest to lowest).
