

# User Guide: Syllabus & Curriculum Map

Welcome to the end-user guide. This document will walk you through navigating the system, tracking your progress, and understanding the curriculum mapping.

## 1. Getting Started: Authentication
The system uses **Google OAuth** for secure access.

1.  Navigate to the [Deployment Link](https://pe-2-km-syllabus-curriculum-map.vercel.app/login).
2.  Click the **"Sign in with Google"** button.
    * *Note: You must use your `@student.neu.edu` account to access student features.*
3.  If your account is not registered or is marked as "is_deleted," you will see an error notification.

<img alt="image" src="https://github.com/user-attachments/assets/e94e9afa-a709-495a-bd50-3774132c1a6d" />


---

## 2. Navigating the Dashboard
Once logged in, you will land on the **Curriculum Tracker Dashboard**.

* **Header:** Access your profile and logout options.
* **Sidebar:** Switch between the "Map View," "Progress Tracker").
* **Main View:** Displays the visual representation of your degree program.
<img alt="image" src="https://github.com/user-attachments/assets/7d272189-2649-4e00-bbaa-3b0e217ca792" />

---

## 3. Using the Curriculum Map
The Map allows you to see the "flow" of your subjects across semesters.

1.  **Select Year/Semester:** Use the buttons to switch between Year 1 to Year 4 (You can Edit term by clicking "Edit Term".
<img alt="image" src="https://github.com/user-attachments/assets/dbbfd4e4-ad43-4184-9239-63d73b65c998" />

2.  **Course Cards:** Each card displays the Subject Code, Description, and Units.
3.  **Prerequisite Notes:** Subjects with Prerequisite can't be checked (Knowledge flow).

---

## 4. Progress Tracking (Step-by-Step)
This feature allows students to manage their academic journey.

1.  **Locate a Course:** Find the subject you have completed.
2.  **Mark as Passed:** Click the "Check" icon or "Mark as Completed" button.
3.  **Handling Prerequisites:** * If you haven't finished the prerequisite for a subject, the system will **lock** that course.
    * You will see a **"Prerequisites not done"** badge.
<img alt="image" src="https://github.com/user-attachments/assets/ee3f5ce1-b824-4b10-b4a9-3c223419de03" />
<img alt="image" src="https://github.com/user-attachments/assets/164bb4e7-2726-43fc-9e2b-9f91b62b9a54" />
---

## 5. Troubleshooting Common Issues

| Issue | Solution |
| :--- | :--- |
| **Infinite Loading Spinner** | Refresh the page or check your internet connection. We fixed a bug regarding tab switching in #78. |
| **"Access Denied"** | Ensure you are logged in with the correct institutional email. |
| **Progress Not Saving** | Ensure you didn't log out immediately after clicking. The system saves on change (#77). |

---

*This will be further developed*