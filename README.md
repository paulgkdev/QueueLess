# QueueLess: Smart Queue Management System

> A Java console application that replaces physical waiting lines in campus offices and clinics with a fair, organized digital ticketing system.

**Course:** OOP 101 – Object-Oriented Programming
**Section:** IT-2111 | **Team:** abakaDAKS (Team 6)
**School:** College of Informatics and Computing Sciences, Batangas State University – Alangilan Campus
**Semester:** 1st Semester, AY 2026–2027

---

## Table of Contents
1. [Project Description](#1-project-description)
2. [Problem Being Addressed](#2-problem-being-addressed)
3. [Project Objectives](#3-project-objectives)
4. [Target Users](#4-target-users)
5. [Main Features](#5-main-features)
6. [Technologies Used](#6-technologies-used)
7. [Team Members and Roles](#7-team-members-and-roles)
8. [OOP Concepts Demonstrated](#8-oop-concepts-demonstrated)
9. [Instructions for Running the Program](#9-instructions-for-running-the-program)
10. [Sample Screenshots](#10-sample-screenshots)
11. [Known Limitations](#11-known-limitations)
12. [Future Improvements](#12-future-improvements)
13. [Project Contributors](#13-project-contributors)

---

## 1. Project Description

**QueueLess** is a Java-based console application that digitizes queue management for school offices and campus clinics. Instead of standing in a physical line, students and clients get a digital queue ticket, then check the display board to see who is currently being served. Staff can call, complete, or skip clients from a secure, role-based console, and the system automatically records waiting times and service durations.

## 2. Problem Being Addressed

Long waiting lines, overcrowded service areas, and inefficient queue management are common in school offices and campus clinics. Students, faculty members, and clinic staff run into these problems when handling inquiries, requesting documents, processing transactions, and seeking medical attention. Traditional queuing is time-consuming and inconvenient, especially when many people need the same service at once, and it can delay assistance for people who need immediate attention.

QueueLess addresses this by reducing overcrowding, saving time, organizing service processes, and giving students, faculty, and clinic patients a more convenient experience.

## 3. Project Objectives

### General Objective
To develop a Java-based system that improves queue management in schools by organizing student and faculty queues for school offices and clinics. The system aims to organize queues, reduce waiting time, and prioritize senior citizens and persons with disabilities (PWDs) for faster and more accessible service.

### Specific Objectives
1. Automatically assign queue numbers to students and faculty.
2. Allow faculty and clinic staff to call and manage the next person in the queue.
3. Track queue status, including waiting, being served, and completed.

## 4. Target Users

| User | How They Use the System |
|------|-------------------------|
| **Students** | Get a digital queue ticket for services (clinic visits or office transactions) and wait comfortably instead of standing in a physical line until their number is called. |
| **Faculty Members** | Manage student inquiries, handle document requests, and organize administrative services. |
| **Clinic Staff** | Organize patient queues, prioritize urgent cases, and provide a more comfortable and organized waiting experience for students and faculty seeking medical attention. |
| **Administrators** | Log in with administrator access and serve either the Clinic or Faculty Office desk. |

## 5. Main Features

- **Ticket Generation and Numbering** – Automatically generates a unique, department-coded queue ticket (e.g., `C-001`, `I-001`) after the client selects a service, enters their ID number and full name, and indicates priority eligibility.
- **Queue Display and Calling System** – A real-time console board shows who is currently being served and the active waiting lists for the Clinic and Faculty Office desks. Staff can call the next client, complete the active transaction, or skip clients who do not respond.
- **Priority Queue Management** – Senior citizens, persons with disabilities, and pregnant individuals are automatically placed ahead of regular clients. Within each group, tickets stay in strict first-come, first-served order.
- **Service Tracking and Reporting** – Timestamps are captured when a ticket is issued, when the client is called, and when the transaction ends. The system computes and displays waiting time and service duration in minutes and seconds.
- **User Management and Access** – Staff login with role-based access directs clinic staff, faculty members, and administrators to their authorized service desks.

## 6. Technologies Used

| Technology | Purpose |
|------------|---------|
| **Java** | Core programming language |
| `java.util.Scanner` | Console input |
| `java.util.ArrayList` / `List` | Storing tickets and waiting lines |
| `java.time.LocalDateTime` | Ticket timestamps and duration tracking |
| **Git & GitHub** | Version control and collaboration |

## 7. Team Members and Roles

| Member | Role | Responsibilities |
|--------|------|------------------|
| Fatima M. De Torres | Project Leader | Coordinates tasks, monitors deadlines, communicates with the instructor, and facilitates team meetings. |
| Paul Raven S. Conti | Lead Programmer | Coordinates the implementation of Java classes, methods, and OOP features. |
| John Dave R. Baes | System/Design Lead | Develops system requirements, class designs, UML diagram, and overall application structure. |
| Bien Mark B. Gonda | Documentation | Maintains the README, testing documentation, screenshots, and assists in checking the application's functionality. |

## 8. OOP Concepts Demonstrated

## 8. OOP Concepts Demonstrated

### 1. Encapsulation
**Files:** `Ticket.java`, `User.java`

The fields of a class are `private`, so other classes can only reach them through methods. A ticket's number, name, and priority cannot be changed from outside, and its status changes only through `startServing()` and `finish()`. Staff passwords are never stored as plain text. Only a SHA-256 hash is kept, and the only way to check a password is `checkPassword()`, so other classes can never read the password itself.

```java
// Ticket.java
private final String number;
private final boolean priority;
private Status status = Status.WAITING;

public String getNumber() { return number; }
public boolean isPriority() { return priority; }

// User.java
private final String passwordHash;

public boolean checkPassword(String password) { return passwordHash.equals(hash(password)); }
```

### 2. Abstraction
**File:** `User.java`

`User` is an `abstract` class, so a plain `User` object cannot be created. The program must create a real kind of account, such as a clinic, faculty, or administrator account. The abstract methods `getTitle()` and `getDesks()` say what every user must provide but not how, so each kind of user must write its own version, or the program will not compile.

```java
// User.java
public abstract class User {
    public abstract String getTitle();
    public abstract Department[] getDesks();
}
```

### 3. Inheritance
**File:** `User.java`

`Administrator`, `ClinicStaff`, and `FacultyStaff` all `extend` `User`. They automatically get the username, full name, and `checkPassword()` from the parent class without rewriting them. `super(...)` passes the data up to the parent's constructor, so this shared code is written only once.

```java
// User.java
public static class Administrator extends User {
    public Administrator(String username, String fullName, String password) {
        super(username, fullName, password);
    }
}

public static class ClinicStaff extends User { ... }
public static class FacultyStaff extends User { ... }
```

### 4. Polymorphism
**Files:** `User.java`, `QueueManager.java`, `Main.java`

The same method call gives a different result depending on the object. Each kind of user overrides `getTitle()` and `getDesks()` with `@Override`, and all accounts are stored in one `List<User>`. When a user logs in, `Main` calls `user.getTitle()` for the welcome message, which prints "Clinic Staff", "Faculty Member", or "Administrator" depending on who logged in. It also calls `staff.getDesks()`, which returns one desk for clinic and faculty staff and two desks for the administrator, so only the administrator is asked which desk to serve. `Main` never checks which kind of user it is, because each object already knows its own answer.

```java
// User.java (each child answers in its own way)
@Override public String getTitle() { return "Clinic Staff"; }      // ClinicStaff
@Override public String getTitle() { return "Faculty Member"; }    // FacultyStaff
@Override public String getTitle() { return "Administrator"; }     // Administrator

// QueueManager.java (one list holds all kinds of users)
private final List<User> users = new ArrayList<>();
users.add(new User.Administrator("admin", "System Administrator", "admin123"));
users.add(new User.ClinicStaff("clinic", "Clinic Nurse", "clinic123"));
users.add(new User.FacultyStaff("faculty", "Faculty Member", "faculty123"));

// Main.java (same call, different result)
System.out.println("Welcome, " + user.getFullName() + " (" + user.getTitle() + ")");
User.Department[] desks = staff.getDesks();
```

### Classes

| Class | Purpose |
|-------|---------|
| `Main` | Entry point. Shows the console menus (get a ticket, view queue, staff login) and the staff console. |
| `QueueManager` | Handles the queue logic: the list of services, issuing tickets, staff login, the waiting lists per department, and calling or finishing clients. Also contains `QueueException`. |
| `Ticket` | Represents a single queue number issued to a student or faculty member (number, service, department, client details, priority, status, timestamps). |
| `User` | Abstract class for staff accounts. Its subclasses `Administrator`, `ClinicStaff`, and `FacultyStaff` are used for login and role-based access. It also contains the `Department` enum (Clinic, Faculty Office). |

## 9. Instructions for Running the Program

### Project Structure
```
queueless/
├── docs/          # Project documents
├── screenshots/   # Sample screenshots used in this README
├── src/           # Java source files
└── README.md
```

### Requirements
- Java Development Kit (JDK) 11 or higher
- A terminal / command prompt (or an IDE such as IntelliJ IDEA, Eclipse, NetBeans, or VS Code)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/paulgkdev/queueless.git
   cd queueless
   ```

2. **Go to the source folder and compile**
   ```bash
   cd src
   javac *.java
   ```

3. **Run the program**
   ```bash
   java Main
   ```

> Using an IDE instead? Open the project, mark `src` as the source folder, and run `Main.java`.

### Using the System

**Students / Clients (public menu)**
1. Choose `[1] Get a ticket`, then select a service (Clinic Visit, Student Inquiry, Document Request, or Administrative Services).
2. Enter your ID number and name, and answer whether you are a senior citizen, PWD, or pregnant.
3. Note your queue number, then choose `[2] View queue` to see if your number is called.

**Staff**
1. Choose `[3] Staff login` and enter your credentials.
2. Select the desk you will serve (Clinic or Faculty Office).
3. Use the staff console: `[1] Call next`, `[2] Finish current (done)`, `[3] Skip current (did not show up)`, `[0] Logout`.

**Default administrator account (for testing):** `admin` / `admin123`

## 10. Sample Screenshots

The screenshots below show a full run of the program, from getting a ticket to staff serving clients and exiting.

### A. Student / Client Side

**1. Main menu and getting a regular ticket (Clinic Visit)**
The client picks a service, enters an ID number and name, and answers `N` to the priority question.

<img src="screenshots/Screenshot%20(1).jpg" alt="Main menu and getting a regular ticket" width="700">

**2. Getting a priority ticket (Student Inquiry)**
A client who answers `y` to the senior citizen / PWD / pregnant question is placed in the priority lane.

<img src="screenshots/Screenshot%20(2).jpg" alt="Priority ticket" width="700">

**3. Viewing the queue**
The display board shows who is now being served and the waiting lists for the Clinic and Faculty Office.

<img src="screenshots/Screenshot%20(3).jpg" alt="View queue" width="700">

### B. Staff Side: Clinic Desk

**4. Staff login and desk selection**
The staff member logs in and chooses the Clinic desk.

<img src="screenshots/Screenshot%20(4).jpg" alt="Staff login and desk selection" width="700">

**5. Calling the next client**
`Call next` shows the client's name and how long they waited.

<img src="screenshots/Screenshot%20(5).jpg" alt="Calling the next client" width="700">

**6. Finishing the current client**
`Finish current` completes the transaction and shows the service time.

<img src="screenshots/Screenshot%20(6).jpg" alt="Finishing the current client" width="700">

### C. Staff Side: Faculty Office Desk

**7. Staff login for the Faculty Office desk**

<img src="screenshots/Screenshot%20(7).jpg" alt="Faculty Office desk login" width="700">

**8. Calling the priority client**
The priority client is called first.

<img src="screenshots/Screenshot%20(8).jpg" alt="Calling the priority client" width="700">

**9. Finishing the priority client**

<img src="screenshots/Screenshot%20(9).jpg" alt="Finishing the priority client" width="700">

### D. Logout and Exit

**10. Staff logout**

<img src="screenshots/Screenshot%20(10).jpg" alt="Staff logout" width="700">

**11. Exiting the program**

<img src="screenshots/Screenshot%20(11).jpg" alt="Exiting the program" width="700">

## 11. Known Limitations

1. **Command-line only** – There is no graphical user interface; users navigate entirely through text and keyboard input.
2. **Single-device operation** – The system runs locally on one machine and cannot be accessed remotely or across multiple networked counters.
3. **Manual kiosk input** – The kiosk is not a self-service touchscreen; clients must type their details into the terminal.
4. **No push notifications** – There are no SMS or mobile alerts; users must monitor the display board to know when their number is called.
5. **No persistent database** – Queue data and user accounts exist only in memory, so data is lost when the program closes or crashes.
6. **Basic authentication** – Logins rely on simple, hardcoded credentials (e.g., `admin/admin123`) without secure database encryption.

## 12. Future Improvements

- Add a graphical user interface (JavaFX/Swing) or a web/mobile version.
- Integrate a database (e.g., MySQL or SQLite) for persistent tickets and accounts.
- Support multiple networked counters and remote ticket requests via smartphones.
- Send SMS or app notifications when a client's number is about to be called.
- Use secure password hashing and proper account management for staff.
- Generate reports and analytics on waiting times and service efficiency.
- Provide a self-service touchscreen kiosk and a public display screen.

## 13. Project Contributors

| Name | GitHub | Role |
|------|--------|------|
| Fatima M. De Torres | [@25-06804-HUE](https://github.com/25-06804-HUE) | Project Leader |
| Paul Raven S. Conti | [@paulgkdev](https://github.com/paulgkdev) | Lead Programmer |
| John Dave R. Baes | [@25-05427-baes](https://github.com/25-05427-baes) | System/Design Lead |
| Bien Mark B. Gonda | [@bien0903](https://github.com/bien0903) | Documentation |

---

*Submitted to Mr. Dominic Miko Valdez – OOP 101, Batangas State University – Alangilan Campus.*
