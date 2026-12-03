# FASTagram 
### A Desktop Social Media Application for Campus Life

FASTagram is a C++ desktop-based social media application developed as a semester project for the **Object-Oriented Programming (OOP)** course at FAST National University.

The application provides a campus-focused social networking experience where users can create accounts, share posts, interact with other users, explore content, and communicate through a graphical interface.

The application uses **raylib** for graphics and user interaction, while C++17 and Object-Oriented Programming principles are used to organize its functionality.

---

## Features

### 1. Account Management
- User registration and login.
- Profile management.
- Password validation.
- Account switching.
- Private account functionality.
- Follow and unfollow users.
- Follow requests and account permissions.

### 2. Posts and Content
- Create photo and text posts.
- Upload and display images.
- Like and unlike posts.
- Edit and delete posts.
- Comments and nested replies.
- Save and share posts.
- Hashtags and mentions.
- Post timestamps.

### 3. Feed and Explore
- Home feed displaying posts.
- Explore page for discovering content.
- Search posts and hashtags.
- Trending content.
- Post sorting and navigation.

### 4. User Profiles
- Profile pictures and biographies.
- Followers and following counts.
- User posts and saved content.
- Profile editing.

### 5. Social Interaction
- Follow and unfollow functionality.
- Private accounts and follow requests.
- Notifications.
- Comments and replies.
- User interactions.

### 6. Additional Functionality
- Messaging system.
- Notification management.
- Permanent data storage.
- Image management.
- Responsive desktop interface.
- Butter-yellow themed interface.
- Smooth screen navigation.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| C++17 | Main programming language |
| OOP | Application architecture |
| raylib | Graphics and GUI |
| Visual Studio | Development environment |
| File Handling | Permanent data storage |
| Binary Serialization | Saving and loading objects |
| Git & GitHub | Version control and collaboration |

---

## Object-Oriented Programming Concepts

FASTagram demonstrates several important OOP concepts:

- **Encapsulation:** Protecting data through private members and public methods.
- **Inheritance:** Creating related classes using base and derived classes.
- **Polymorphism:** Using virtual functions and overridden methods.
- **Abstraction:** Defining common interfaces for related objects.
- **Composition:** Building complex objects using other objects.
- **Aggregation:** Managing relationships between independent objects.
- **Operator Overloading:** Defining custom operators for project classes.
- **Dynamic Memory Management:** Managing dynamically allocated objects.
- **Functors:** Implementing reusable callable objects.
- **File Handling:** Storing and retrieving application data.

---

## Project Structure

```text
FASTagram/
│
├── src/
│   ├── app/
│   │   ├── Application.h
│   │   ├── Application.cpp
│   │   └── main.cpp
│   │
│   ├── core/
│   │   ├── Time
│   │   ├── RollNumber
│   │   ├── Serializable
│   │   ├── Theme
│   │   └── Session
│   │
│   ├── models/
│   │   ├── Accounts
│   │   ├── Posts
│   │   ├── Comments
│   │   ├── Messages
│   │   └── Notifications
│   │
│   ├── services/
│   │   ├── UserManager
│   │   ├── PostManager
│   │   ├── FileManager
│   │   ├── ImageStore
│   │   └── NotificationManager
│   │
│   └── ui/
│       ├── widgets/
│       └── screens/
│
├── resources/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── data/
│
├── README.md
└── CREDITS.txt
```

---

## Data Storage

FASTagram uses local file-based storage to maintain application data.

- Text files store configuration, indexes and activity logs.
- Binary files store application objects.
- Serialization and deserialization are used for object persistence.
- Application data is saved when changes occur and when the application closes.

The application operates locally on a single computer and does not require a remote server or database.

---

## Installation and Execution

### Requirements

- Windows operating system
- Visual Studio with C++ development tools
- C++17 support
- raylib library

### Steps

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the FASTagram Visual Studio solution (`.sln`).

3. Make sure raylib is correctly configured in the project.

4. Build the project using Visual Studio.

5. Run the application.

---

## 👥 Team Contributions

The project work is divided into three main modules:

| Member | Responsibilities |
|---|---|
| Member A | Accounts and Social Graph |
| Member B | Posts, Feed and Content |
| Member C | Infrastructure, Chat and Campus |

Each member is responsible for developing and integrating their assigned modules.

**Team Members:**
- Member A: Laiba Mubashir (25i-0722)
- Member B: Ayesha Hassan (25i-0800)
- Member C: Meshaim Abbasi (25i-0531)

---

## Application Screenshots

Screenshots of the application can be added here to demonstrate its interface and functionality.

Example:

```text
screenshots/
├── login.png
├── home.png
├── explore.png
├── profile.png
└── notifications.png
```

---

## Project Information

- **Project Name:** FASTagram
- **Course:** Object-Oriented Programming
- **University:** FAST National University
- **Language:** C++17
- **Graphics Library:** raylib
- **Project Type:** Desktop Application

---

## Credits

All project assets, images, icons and external libraries should be acknowledged in `CREDITS.txt`, including their respective authors, sources and licences.

---

**FASTagram — Connecting Campus Life, One Post at a Time.**
