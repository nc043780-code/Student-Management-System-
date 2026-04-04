# 🎓 Student Management System (Python CLI)

A professional Student Management System built using **Python**. This project was developed as part of the **VI Semester B.Sc (Maths & Computer Science)** curriculum under the **NEP Syllabus**.

---

## 📌 Features
- ➕ **Add Student:** Register new records with Name, Roll No, and Course.
- 📋 **View Records:** Display all students in a clean, formatted list.
- 🔍 **Search:** Instantly locate any student using their unique Roll Number.
- ✏️ **Update:** Modify Name and Course details for existing records.
- ❌ **Delete:** Remove student records from the system permanently.
- 🚪 **Exit:** Safely close the application.

---

## 🛠️ Technical Implementation

| Component | Details |
| :--- | :--- |
| **Language** | Python 3.x |
| **Data Structure** | List of Dictionaries `[{...}, {...}]` |
| **Logic Type** | Functional Programming (Modular Functions) |
| **Interface** | Command Line Interface (CLI) |

---

## 📂 Project Structure

```text
Student-Management-System-/
│
├── student_management.py   # Main Application Logic
└── README.md               # Project Documentation
```

▶️ How to Run

1. Ensure Python is installed:
   python --version

2. Clone the repository:
   git clone [https://github.com/nc043780-code/Student-Management-System-.git](https://github.com/nc043780-code/Student-Management-System-.git)

3. Run the script:
   python student_management.py

📖 How it Works (Technical Definitions)

* Global List: The 'students' variable is a global list that acts as the 
  primary database during the program's execution.
  
* Dictionary Mapping: Each student is represented as a dictionary 
  (key-value pairs) for easy data retrieval of Name, Roll, and Course.
  
* Linear Search Logic: The search and update functions use an iterative 
  process (for loop) to scan the list until a matching Roll Number is found.
  
* In-Memory Storage: Data is stored in the RAM (Random Access Memory). 
  This ensures high-speed operations but means data is cleared when the 
  program exits.
  
* CRUD Operations: Stands for Create, Read, Update, and Delete—the 
  standard functions for any data management system.


👨‍💻 Author

Nikhil . C

B.Sc (Maths & Computer Science) - VI Semester (NEP)

GitHub: [https://github.com/nc043780-code](https://github.com/nc043780-code)



📜 License

This project is open-source and available under the MIT License.
