# Student Attendance System

A web-based student attendance management system with a Java backend and HTML frontend.

## How to Run

### Step 1: Start the Java Backend Server

1. **Compile the Java file** (if not already compiled):
   ```bash
   javac AttendanceServer.java
   ```

2. **Run the server**:
   ```bash
   java AttendanceServer
   ```

   The server will start on **http://localhost:8081**

   You should see: `Student Attendance Java backend running on http://localhost:8081`

### Step 2: Open the Frontend

1. **Open `index.html`** in your web browser:
   - Double-click `index.html`, or
   - Right-click → Open with → Your preferred browser, or
   - Drag and drop `index.html` into a browser window

2. The frontend will automatically connect to the backend at `http://localhost:8081`

## Features

- Add new students to the roster
- Mark daily attendance with checkboxes
- View attendance records by date
- View attendance summary and analytics
- Export attendance data to CSV
- Search and filter students

## Requirements

- Java (JDK 8 or higher)
- A modern web browser (Chrome, Firefox, Edge, etc.)

## Notes

- The backend stores data in memory (data is lost when the server stops)
- Keep the Java server running while using the web interface
- The server runs on port 8081 by default

