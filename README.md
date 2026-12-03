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

| Concept | How It Is Used |
|---------|----------------|
| **Classes and Objects** | `Main`, `QueueManager`, `Ticket`, and `User` are the blueprints of the system. Each ticket created (e.g., `C-001`, `I-001`) is an object. |
| **Methods** | Define console actions such as getting a ticket, viewing the queue, logging in staff, calling the next client, finishing the current one, and skipping a no-show. |
| **Encapsulation** | Sensitive data such as staff usernames and passwords and client details (ID number, name) are `private` and accessed only through getters/setters. |
| **Inheritance** | A shared account class holds common attributes such as username and password, which the Administrator and other staff roles inherit. |
| **Polymorphism** | Methods such as the welcome message and menu behave differently depending on the logged-in role. Priority and regular tickets are also handled differently when called. |
| **Abstraction** | Ticket numbering, priority sorting, and queue updating are hidden behind simple methods; the user only sees a simple menu. |
| **Exception Handling** | `try-catch` blocks prevent crashes when a letter is typed instead of a number, or when staff try to finish or skip a client while no one is being served. |
| **Arrays / Data Handling** | `ArrayList`s store and manage the waiting lines per desk (Clinic and Faculty Office), with priority clients placed ahead of regular ones. |

### Classes

| Class | Purpose |
|-------|---------|
| `Main` | Entry point. Shows the console menus: student kiosk, staff console, display board, and staff login. |
| `QueueManager` | Handles queue logic: the list of services, issuing tickets, and the waiting lists per department. |
| `Ticket` | Represents a single queue number issued to a student or faculty member (number, service, client details, priority, status, timestamp). |
| `User` | Represents a staff account (Faculty, Clinic Staff, or Administrator) used for login and role-based access. |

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
