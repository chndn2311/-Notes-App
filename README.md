# Java Notes Manager (File I/O)

## 📌 Objective
A simple text-based Notes App in Java that allows users to:
- Add notes (saved into a text file).
- View all saved notes (read from the text file).

## 🛠 Tools Used
- **Java** (JDK 8+)
- **VS Code** or any IDE
- **Terminal/Command Prompt**

##  Features
1. **Add Note** → Writes a note to `notes.txt` using `FileWriter`.
2. **View Notes** → Reads all notes from `notes.txt` using `FileReader/BufferedReader`.
3. **Exit** → Closes the app.


- `NotesApp.java` → Source code of the app.
- `notes.txt` → File where all notes are saved automatically.


1. Save the code in a file named `NotesApp.java`.
2. Open terminal in the project folder.
3. Compile the code:
   ```bash
   javac NotesApp.java
