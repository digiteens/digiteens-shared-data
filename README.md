# DIGI-Teens

A digital education system focused on promoting digital wellbeing in Italian schools. Through a dedicated teacher application, educators can design personalized learning paths by selecting from a range of structured activities, while students engage with them through a separate interactive application enhanced with gamification elements. Both applications support classroom discussion and critical reflection by providing results, theoretical insights, and practical guidance to stimulate collective dialogue. This repository is focused on the database configuration.

---

## 📌 Overview

This project is composed of two independent applications that operate synchronously within a unified system architecture, sharing a common Firebase Realtime Database.

The system is designed to:

- Enable teachers to plan and customize digital wellbeing learning paths by selecting activities organized into topics and modules  
- Allow students to complete assigned activities through a dedicated interactive application enhanced with gamification elements  
- Synchronize activity planning, execution, and results in real time between teacher and student applications  

---

## 🏗 System Architecture

### High-Level Description

The system consists of:

- **Teacher Application** – Allows educators to design and configure personalized digital wellbeing learning paths by selecting activities organized into topics and modules, choosing cooperative or competitive modes, and monitoring student progress and results.Everything about the teacher application is available in [this repository](https://github.com/digiteens/digiteens-teachers).

- **Student Application** – Enables students to complete assigned activities in an interactive and gamified environment, view their results, and engage in structured reflection supported by classroom discussion. Everything about the student application is available in [this repository](https://github.com/digiteens/digiteens-students).

- **Firebase Realtime Database** – Serves as the shared persistence layer that stores activities, planning configurations, results, user data, class information, and gamification-related elements, ensuring real-time synchronization between both applications.

---

### How It Works

1. The teacher creates and configures a learning path using the Teacher Application, selecting activities and defining their execution mode.

2. The configured activities are saved to the Firebase Realtime Database, making them immediately available to the Student Application.

3. Students access and complete the assigned activities through the Student Application. Upon completion, results and related data are stored in the database.

4. The Teacher Application retrieves updated results and progress data from the database, enabling monitoring, discussion, and reflection in the classroom. Synchronization between applications occurs through real-time database updates.

```
+-------------+        +-------------+
|   Student   |        |   Teacher   |
| Application |        | Application |
+-------------+        +-------------+
        \                    /
         \                  /
          \                /
           +--------------+
           |   Firebase   |
           |   Database   |
           +--------------+
```

You can find more details about the Student Application at this link: [Student Application](https://github.com/digiteens/digiteens-students).
You can find more details about the Teacher Application at this link: [Teacher Application](https://github.com/digiteens/digiteens-teachers).

## 📂 Repository Structure

This repository contains JSON files representing sample data for various database nodes. It's intended for reference and to assist with initial database seeding or testing.

```
root/
│
├── _fullDBStructureWithSamples.json   # Full example of the Realtime Database structure with populated sample data
├── argomenti.json                     # Topics data used by learning path organization
├── badge.json                         # Badge definitions and metadata
├── classe(sample).json                # Example class node containing class-level configuration
├── programmate(sampleClass).json      # Sample planning/assigned activities for a class
├── shop.json                          # Item definitions available in the in‑app shop
├── utenti(sampleClass).json           # Sample users (students) for a class
└── LICENSE                            # License governing example data usage
```

Each file mirrors the structure of a corresponding node in the Firebase Realtime Database. You can open them to understand expected fields and nested objects.

Below is a brief description of the purpose of each example file:

- **_fullDBStructureWithSamples.json** – comprehensive snapshot showing how all data nodes relate; useful for quickly importing a mock database or visualizing the schema.
- **argomenti.json** – holds topic definitions used by both teacher and student applications to group activities by subject matter.
- **badge.json** – contains badge configurations used in the gamification system (name, icon, requirements).
- **classe(sample).json** – example representation of a class record, including class name, teacher uid, and settings.
- **programmate(sampleClass).json** – illustrates how learning paths and scheduled activities are stored for a sample class.
- **shop.json** – items available in the student shop, including avatars, backgrounds, and cost information.
- **utenti(sampleClass).json** – shows the format for storing user profiles belonging to a sample class, with fields such as name, uid, and class assignment.

> ⚠️ Note: The JSON files are purely illustrative and should not be used in production without adaptation. Always back up your real database before importing sample data.

## 🗄 Database Configuration

The system uses **Firebase Realtime Database** as its shared persistence layer. The following steps outline how to configure the database for use with both applications.

---

### 1️⃣ Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Enable **Realtime Database** in the project.
3. Enable **Authentication** and configure sign-in methods (e.g., email/password).

---

### 3️⃣ Define Database Rules

Set up appropriate security rules in Firebase Realtime Database to control read/write access.  
> ⚠️ Rules are not fully specified in this documentation, but they should ensure that users can only access their own data where necessary and that teacher/student permissions are properly enforced.

---

### 4️⃣ Create Users

Users can be added manually in Firebase Authentication:

1. Specify username (email) and password for each user.
2. Use the Firebase Authentication `uid` to create a corresponding node in the Realtime Database for the user profile.

Example node structure:

```
users/
<uid>/
nome: "User Name"
classe: "Class ID"
...
```

> Alternatively, scripts can be configured to batch import multiple users, but this process is outside the scope of this documentation.

---

### 🔄 Application Synchronization

The two applications interact via the shared Firebase Realtime Database. Interactions with database are designed to overcome possible problems of concurrency.

---

### 🛠 Troubleshooting

Common issues:

**Database Connection Error**

- Verify Firebase credentials in `.env`
- Ensure Firebase project is active and properly configured
- Check network connectivity

**Synchronization Issues**

- Ensure both applications are connected to the same Firebase database
- Verify correct environment variables in both projects
- Check Firebase Realtime Database rules and Authentication setup

---

## 🤝 Contributing

This project is concluded, so external contributions are not actively managed and may not be considered.

---

## 📝 License

This project is licensed under the Apache License 2.0 – see the LICENSE file for details.

---

## 👤 Acknowledgments

This study was carried out within the “Improving digital wellbeing with and for teens: a gamified and personalized intelligent system” project – funded by the European Union – Next Generation EU, Mission 4 Component 1, within the PRIN 2022 program (CUP E53D23007840006).
We also want to truly thank Andrea Sillano, Giuseppe Arbore and Chiara Ceccarini who collaborated with us.