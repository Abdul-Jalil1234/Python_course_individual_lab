# 🚀 JustCheck Plagiarism Checker

JustCheck is a modular, menu-driven Python application designed to compare two text documents. It identifies vocabulary overlap, tracks word frequencies, calculates a plagiarism 
percentage score using mathematical set ratios, and flags whether the text passes academic standards.

---

## 📁 Repository Structure
To run the app, ensure all 4 Python files live inside the **exact same folder level**:
```text
justcheck-plagiarism/
│
├── main.py                    # App Orchestration: Coordinates menu loops and user workflows
├── filter.py                  # Text Sanitizer: Cleans paths, punctuation, and counts words
├── word_search.py             # Lookup Engine: Tracks matching word occurrences and returns booleans
└── checker_plagiarism.py      # Analytics Core: Computes vocabulary overlap percentages
```

---

## 🛠️ How to Install and Run

### Step 1: Clone the Repository
Open your Terminal (Mac/Linux) or Command Prompt (Windows) and clone the project directory from GitHub:
```bash
git clone https://github.com/Abdul-Jalil1234/Python_course_individual_lab
```

### Step 2: Enter the Folder
Move your command line window inside the downloaded project directory:
```bash
cd Python_course_individual_lab
```

### Step 3: Launch the Program
Run the main file directly using your local Python installation:
```bash
python3 main.py
```

---

## 🎮 How to Use the App

1. **Choose Source Files**: 
   * Select **Option 1** to quickly test the application using default files (`essay-1.txt` and `essay-2.txt`).
   * Select **Option 2** to type in custom file paths on your computer.
2. **Search for a Word (Menu Option 1)**: Type any word to see exactly how many times it appears in each document. It returns a final confirmation result (`True` if it appears in both documents, `False` otherwise).
3. **Run Plagiarism Check (Menu Option 2)**: Prints a complete breakdown of every matching word alongside an official percentage assessment.

---

## ⚙️ Engineering & Mathematical Details

### 1. Data Sanitization (`filter.py`)
* Strips accidental quote marks (`'` or `"`) from file paths entered by users.
* Safely skips unreadable code characters using `errors='ignore'`.
* Converts text to lowercase and strips all punctuation signs using `str.maketrans()` so text formatting mismatches do not affect results.

### 2. Fast Word Retrieval (`word_search.py`)
* Uses dictionary indexing to read word counts instantly instead of slowly counting text arrays repeatedly.
* Uses standard input protection (`.strip().lower()`) on search terms to eliminate trailing spaces.

### 3. Plagiarism Calculation (`checker_plagiarism.py`)
The system calculates plagiarism using the ratio of overlapping shared words against the total combined vocabulary:

* **Zero Safety**: Built-in logic flags empty text files to prevent "Division by Zero" application crashes.
* **Standard Verification Threshold**: If the computed vocabulary intersection matches or exceeds **50.00%**, the system triggers a warning message: `"Per the standards, there is plagiarism"`.

***




