# ☕ Java Intensive (8-Week · 2×/Week · 1-Hour Sessions)

Welcome to the **Java Intensive Course Repository** — a full 8-week learning plan designed to take you from **beginner to confident intermediate** Java developer through short lessons, practical katas, and projects.

---

## 📘 Overview

**Course Length:** 8 weeks (16 sessions · 1 hour each)  
**Schedule:** 2 sessions per week  
**Format:** Lecture + Guided Coding + Weekly Katas  
**Goal:** Learn core Java programming and object-oriented design by building small, tested programs.

---

## 🧩 Folder Structure

```
java-intensive-8w/
│
├── pom.xml                     # Maven project configuration (Java 21, JUnit 5)
├── src/
│   ├── main/java/app/          # Sample starter code
│   └── test/java/app/          # Example unit tests (JUnit 5)
│
├── exercises/
│   ├── week1/ ... week8/       # Weekly kata folders
│   │   ├── Kata1_*.java        # Starter kata class
│   │   ├── Kata1_*Test.java    # Test skeleton (commented out)
│   │   └── katas-progress.md   # Tracker table (check off completion)
│
├── sessions/week*/             # Session guides (quizzes + katas)
├── projects/
│   ├── mini/tasktracker/       # Mini-project brief (TaskTracker CLI)
│   └── capstone/               # Final projects: Library / Expense Tracker
│
├── .github/workflows/maven.yml # GitHub Actions CI (build + test)
├── README.md                   # You are here
└── KATAS_PROGRESS_INDEX.md     # Overview tracker for all katas
```

---

## ⚙️ Getting Started

### 1️⃣ Requirements
- **Java 21 (LTS)** → [Download JDK](https://www.oracle.com/java/technologies/downloads/)
- **Maven 3.9+** → [Download Maven](https://maven.apache.org/download.cgi)
- **Editor** → IntelliJ IDEA Community Edition or VS Code with *Extension Pack for Java*

---

### 2️⃣ Run the Example Project

```bash
# Build and test
mvn test

# Package and run the demo app
mvn package
java -jar target/java-intensive-8w-jar-with-dependencies.jar
```

You should see:

```
Java Intensive 8W — Starter App
== Demo: Word lengths with streams ==
Words: [hello, java, intensive, course]
Total length = 21
```

---

### 3️⃣ Using IntelliJ IDEA

1. Open **IntelliJ → File > Open >** select this folder.  
2. Wait for Maven to import dependencies.  
3. Run any class with a green triangle ▶️ (e.g. `app.Main`).  
4. Run tests in `src/test/java`.

---

### 4️⃣ Using VS Code

1. Install **Extension Pack for Java**.  
2. Open this folder → VS Code detects Maven.  
3. Use the **Testing sidebar** to run tests or “Run Java” to execute `Main`.

---

## 🧠 Weekly Learning Flow

| Week | Focus                          | Key Topics                                   |
|------|---------------------------------|----------------------------------------------|
| 1 | Java Basics | Variables, loops, I/O |
| 2 | Methods & Testing | Functions, JUnit 5, TDD |
| 3 | OOP I | Classes, constructors, encapsulation |
| 4 | OOP II | Inheritance, interfaces, exceptions |
| 5 | Collections & Generics | Lists, Maps, Sets, generics |
| 6 | Files & Streams | File I/O, lambdas, Stream API |
| 7 | Clean Code & Errors | Refactoring, logging, exception design |
| 8 | Capstone & Review | Integrate, polish, final demo |

---

## 🧩 Mini-Project (Weeks 4–7)

**🧱 TaskTracker CLI**

Build a command-line task manager that supports:
- Add / edit / delete tasks
- CSV persistence
- Custom exceptions for invalid data
- Unit tests with JUnit 5

See: [`projects/mini/tasktracker/README.md`](projects/mini/tasktracker/README.md)

---

## 🏁 Capstone Projects (Weeks 7–8)

Choose one:

1. **StudyBuddy Library** — model books, members, loans, due dates  
2. **Expense Tracker** — track transactions, categories, analytics using streams  

Each capstone requires ≥ 15 tests and a README with usage instructions.

---

## 🧾 Tracking Progress

Use the trackers inside `exercises/week*/katas-progress.md` to tick off your work:

```
| Kata ID | Class | Description | Status | Notes |
|----------|--------|--------------|---------|--------|
| 1 | Kata1_UnitConverter | Convert °C↔°F | ☒ Done | Reviewed |
```

Or view all weeks at once in [`KATAS_PROGRESS_INDEX.md`](KATAS_PROGRESS_INDEX.md).

---

## ☁️ GitHub Setup (Optional)

If you have **Git**:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/java-intensive-8w.git
git push -u origin main
```

GitHub will automatically run tests via **GitHub Actions** (see the *Actions* tab).

No Git?  
You can simply **upload the unzipped folder** directly on [GitHub.com](https://github.com) using the “Upload files” button — it’ll still run CI.

---

## 🧑🏽‍🏫 Tutor Workflow

1. Clone student repos locally.
2. Review their `katas-progress.md` each week.
3. Run tests with:
   ```bash
   mvn test
   ```
4. Leave inline comments on GitHub PRs for feedback.

---

## 📜 License
MIT — free for educational and personal use.

---

### 💡 Credits
Created for intensive Java tutoring sessions — built to balance theory, hands-on coding, and iterative practice.
