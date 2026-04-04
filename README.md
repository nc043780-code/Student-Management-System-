🚀 Python Student Management System (CLI)

This is a versatile Command Line application engineered in Python for managing student databases. It provides a streamlined way to handle records through an interactive menu-driven interface. By utilizing core Python data structures, the system performs all essential CRUD tasks—registering new students, browsing the directory, locating specific IDs, and modifying or removing entries.

📌 System Capabilities

    ➕ New Entries: Register student data including ID, Name, and Course.

    📋 Record Display: Fetch and view the entire list of stored profiles.

    🔍 Targeted Search: Locate a specific student instantly using their unique ID.

    ✏️ Data Modification: Edit and update details for any existing entry.

    ❌ Data Removal: Permanently clear specific records from the list.

    🚪 Safe Shutdown: Close the interface without errors.

    🧠 Dynamic Storage: Built using optimized Python dictionaries for fast access.

🛠️ Development Stack

    💻 Primary Language: Python 3.13.5

    ⚙️ Programming Logic: Functional Programming with Python Dictionaries

    🖥️ Development Environment: Visual Studio Code (VS Code)

    ⌨️ User Interface: Terminal-based Command Line Interface (CLI)

📂 Project Structure

     Student-Management-System-/
    │
    ├── student_management.py   # Main Python Source Code
    └── README.md               # Project Documentation
🚀 Execution & Interaction

▶️ How to Launch

1).Verify Python Environment: Ensure your system has Python 3.13.5 or higher active.

    python --version

2).Execute the Script: Run the following command in your terminal or VS Code:

    python student_management.py

🖥️ Menu Options & Function Descriptions

1. Add Student

    This function captures a new entry by prompting for the student's Roll Number, Name, Age, and Course, then stores the data as a dictionary in the system.

2. View Student

    Generates a complete display of every registered student currently held in the program's memory.

3. Search Student

    Implements a lookup process to quickly locate and display a specific student's profile using their unique Roll Number.

4. Update Student

    Provides a way to edit and save new details (like Name or Course) for any record already existing in the system.

5. Delete Student

    Permanently removes a specific student's data entry from the active database.

6. Exit

    Shuts down the command line interface and terminates the application session safely.

💡 Implementation Example

Input/Output Demonstration:

    Enter your choice: 1
    Enter roll number: 101
    Enter name: Nikhil . C
    Enter age: 21
    Enter course: Python Programming
    Student added successfully!!

⚠️ Project Constraints

- Volatile Storage:
         
   All records are stored in RAM, data is not saved permanently to the hard drive.


- Session Persistence: 
      
   All entered data will be cleared automatically once the program is terminated.


- No Database Backend: 
   
   The current version does not utilize SQL, JSON, or CSV file integration.


🔮 Roadmap & Future Enhancements

- Persistent Storage: 
   
   Implement File I/O to save records to JSON or CSV formats.

- Database Integration: 
   
   Transition from in-memory lists to a robust SQLite database.

- User Interface: 
   
   Develop a Graphical User Interface (GUI) using the Tkinter library.

- Data Integrity: 
   
   Incorporate advanced input validation to prevent duplicate Roll Numbers.


👨‍💻 Developer Profile

Nikhil . C 

B.Sc Final Year

GitHub: https://github.com/nc043780-code


📜 Usage License

This project is open-source and intended for educational and personal use.

