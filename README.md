# 📱 Issue Tracker App

A native Android app that serves as our department's case reporting and tracking system. Staff report cases, department managers assign them, and everyone can follow each case from the first report to its resolution, so nothing gets lost in chats, calls or paper notes.

## Why it exists

Before this app, cases were reported and followed up informally, which made it hard to know who was handling what and how long things were taking. The app gives the department:

One place to report every case, with a clear description and a timestamp.
Clear assignment: each case is assigned to a department and a responsible person.
Control: managers see what is open, what is assigned and what is still waiting, and can only assign work within their own scope.
Tracking: every case has a status, so the team and management can see progress and spot delays.

## Who uses it

Staff:	Report new cases and follow their status, 
Department manager:	Review incoming cases, assign them within their department, track progress, 
Admin: (confirm)	Manage users and departments
## Key features
Secure sign-in and registration with Firebase Authentication
Report a case and follow it through its status
Case assignment by department managers, limited to their own department
Case lists sorted with the newest case first
Smooth navigation with custom screen animations and swipe gestures
Responsive layouts for different screen sizes

## 🛠️ Tech Stack

**Language:** Java  
**IDE:** Android Studio  
**UI Design:** XML Layouts, ConstraintLayout  
**Navigation:** Intent-based transitions, Swipe Gestures  
**Backend:** Firebase Authentication (for login & registration)  
**Binding:** ViewBinding / ActivityMainBinding 



## Getting started
Clone the repository:
bash
git clone <your-repository-url>
Open the project in Android Studio.
Create a Firebase project and add your own google-services.json to the app/ folder.
Enable Email/Password sign-in in Firebase Authentication.
Build and run on an emulator or a physical device.
