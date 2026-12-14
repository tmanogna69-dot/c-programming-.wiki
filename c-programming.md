# 📁 File Handling in C Programming — Portfolio

* **Student Name:** [Your Name]
* **Subject:** C Programming
* **Topic:** File Handling & Student Management System (STMS)

---

## 📌 Overview
In C programming, **File Handling** allows programs to create, read, update, and store data permanently on secondary storage (hard drive/SSD) instead of losing data in temporary memory (RAM) once execution ends. All operations rely on the `FILE` pointer and standard functions defined in `<stdio.h>`.

### File Opening Modes Used

| Mode | Description |
| :--- | :--- |
| `"r"` | Opens an existing text file for reading. |
| `"w"` | Creates a new text file for writing (overwrites if it exists). |
| `"ab"` | Opens a binary file to append records at the end. |
| `"rb"` | Opens a binary file for reading raw data structures. |

---

## 💻 Portfolio Programs

### 1. Write Data to a File (`01_write_file.c`)
* **Aim:** Accept a sentence from the user and store it permanently inside `notes.txt`.
* **Key Functions:** `fopen()`, `fgets()`, `fprintf()`, `fclose()`

### 2. Read Data from a File (`02_read_file.c`)
* **Aim:** Open `notes.txt` and display its contents character-by-character on the console.
* **Key Functions:** `fgetc()`, `EOF`, `putchar()`

### 3. File Copy Utility (`03_copy_file.c`)
* **Aim:** Read data from `notes.txt` and duplicate it into `backup_notes.txt`.
* **Key Functions:** Dual `FILE` pointers, `fgetc()`, `fputc()`

### 4. File Statistics Counter (`04_count_stats.c`)
* **Aim:** Analyze a text file and count the total number of characters, words, and lines.
* **Key Functions:** `fgetc()`, conditional character parsing

---

## 🎓 Mini-Project: Student Management System (`05_student_management_system.c`)
A menu-driven console application using **C Structures (`struct`)** and **Binary File Handling** (`students.dat`) to manage student records permanently.

### Features
1. **Add Student Record:** Appends Roll Number, Name, and Marks using `fwrite()`.
2. **Display All Records:** Reads and formats all stored binary records using `fread()`.
3. **Search Student:** Finds and displays a specific student record by Roll Number.

---

## 🚀 How to Run
Compile and run any program using GCC:
```bash
gcc 05_student_management_system.c -o stms
./stms
```
