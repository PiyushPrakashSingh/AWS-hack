# Requirements Document: SEMS Platform

## 1. Overview

SEMS (Smart Education Management System) is a full-stack web application designed to help students manage their academic life through AI-powered analytics, smart scheduling, task management, and focus tools. The system provides personalized recommendations and insights to improve student performance and productivity.

## 2. User Stories

### 2.1 Authentication & User Management

**US-1.1**: As a new student, I want to create an account with my name, email, and password so that I can access the platform.

**US-1.2**: As a registered student, I want to log in with my email and password so that I can access my personalized dashboard.

**US-1.3**: As a logged-in student, I want to log out securely so that my data remains protected.

### 2.2 Task Management

**US-2.1**: As a student, I want to create tasks with descriptive content so that I can track my to-do items.

**US-2.2**: As a student, I want to mark tasks as completed so that I can track my progress.

**US-2.3**: As a student, I want to delete tasks so that I can remove items I no longer need.

**US-2.4**: As a student, I want to see a summary of completed vs total tasks so that I can understand my productivity.

### 2.3 Focus Timer

**US-3.1**: As a student, I want to set a custom focus timer duration so that I can use the Pomodoro technique effectively.

**US-3.2**: As a student, I want to start and stop the timer so that I can control my focus sessions.

**US-3.3**: As a student, I want to be notified when the timer completes so that I know when to take a break.

### 2.4 AI-Powered Schedule Generation

**US-4.1**: As a student, I want to add subjects with difficulty levels so that the AI can generate an appropriate schedule.

**US-4.2**: As a student, I want the system to generate a weekly study timetable based on my subjects and their difficulty so that I can optimize my study time.

**US-4.3**: As a student, I want to regenerate my schedule when I add or remove subjects so that my plan stays current.

### 2.5 Performance Analytics

**US-5.1**: As a student, I want to view my average grade so that I can track my academic performance.

**US-5.2**: As a student, I want to receive AI-generated recommendations based on my performance so that I can improve my study habits.

**US-5.3**: As a student, I want to see my study statistics (streak, focus time) so that I can stay motivated.

### 2.6 Library Management

**US-6.1**: As a student, I want to upload study materials to my library so that I can organize my resources.

**US-6.2**: As a student, I want to view all uploaded files so that I can access my materials easily.

### 2.7 AI Flashcard Generation

**US-7.1**: As a student, I want to generate flashcards from YouTube video transcripts so that I can study video content efficiently.

**US-7.2**: As a student, I want to generate flashcards from text content so that I can create study materials from any source.

## 3. Acceptance Criteria

### 3.1 Authentication

**AC-1.1**: User registration must validate unique email addresses and return an error if email already exists.

**AC-1.2**: Login must verify password correctness and return appropriate error messages for invalid credentials.

**AC-1.3**: User session must persist using localStorage with user_id and user_name.

**AC-1.4**: Unauthenticated users must be redirected to the login page when accessing protected routes.

### 3.2 Task Management

**AC-2.1**: Tasks must be associated with a specific student via student_id foreign key.

**AC-2.2**: Task completion status must toggle correctly and persist in the database.

**AC-2.3**: Deleted tasks must be removed from the database and UI immediately.

**AC-2.4**: Task summary must display accurate count of completed vs total tasks.

### 3.3 Focus Timer

**AC-3.1**: Timer must accept duration input between 1 and 120 minutes.

**AC-3.2**: Timer display must show MM:SS format with leading zeros.

**AC-3.3**: Timer must count down accurately at 1-second intervals.

**AC-3.4**: Timer must alert user when time expires and reset to input duration.

**AC-3.5**: Stop button must pause timer and clear interval.

### 3.4 Schedule Generation

**AC-4.1**: Schedule generation must accept a list of subjects with difficulty levels (Easy, Medium, Hard).

**AC-4.2**: Generated schedule must distribute subjects across 7 days with 2 slots per day.

**AC-4.3**: Schedule must return JSON format compatible with frontend rendering.

**AC-4.4**: Schedule display must group slots by day with clear visual separation.

### 3.5 Performance Analytics

**AC-5.1**: Student model must track average_grade, attendance_rate, study_hours_per_week, and stress_level.

**AC-5.2**: AI analysis must provide grade-based recommendations:
- Grade < 50%: Focus on basics with short study sessions
- Grade 50-75%: Identify weak spots and practice more
- Grade > 75%: Challenge with advanced topics

**AC-5.3**: Dashboard must display current average grade percentage.

### 3.6 Library Management

**AC-6.1**: File upload must save files to the "library" directory with original filename.

**AC-6.2**: File list endpoint must return array of filenames in the library directory.

**AC-6.3**: Uploaded files must be accessible and displayed in the UI.

### 3.7 Flashcard Generation

**AC-7.1**: System must extract video ID from YouTube URLs (both youtube.com/watch?v= and youtu.be/ formats).

**AC-7.2**: System must fetch transcripts in English or translate from available languages.

**AC-7.3**: Flashcard generation must create question-answer pairs from text using pattern matching.

**AC-7.4**: System must return maximum 10 flashcards per request.

**AC-7.5**: Flashcards must identify definitions and keywords for question generation.

## 4. Technical Requirements

### 4.1 Backend

**TR-1.1**: FastAPI framework for REST API implementation.

**TR-1.2**: SQLAlchemy ORM for database operations.

**TR-1.3**: SQLite database for data persistence (with PostgreSQL support option).

**TR-1.4**: CORS middleware enabled for cross-origin requests.

**TR-1.5**: Static file serving for CSS, JS, and uploaded files.

### 4.2 Frontend

**TR-2.1**: Vanilla JavaScript for client-side logic (no framework dependencies).

**TR-2.2**: Responsive CSS with custom properties for theming.

**TR-2.3**: Font Awesome icons for UI elements.

**TR-2.4**: Google Fonts (Poppins, Nunito, Quicksand) for typography.

### 4.3 AI Engine

**TR-3.1**: YouTube Transcript API for video transcript extraction.

**TR-3.2**: Pandas for data manipulation in analytics.

**TR-3.3**: Rule-based AI for performance analysis and recommendations.

**TR-3.4**: Pattern matching with regex for flashcard generation.

### 4.4 Security

**TR-4.1**: Password storage (currently plain text - requires hashing implementation).

**TR-4.2**: Input validation for all API endpoints.

**TR-4.3**: Error handling with appropriate HTTP status codes.

## 5. Non-Functional Requirements

### 5.1 Performance

**NFR-1.1**: API responses must complete within 2 seconds for standard operations.

**NFR-1.2**: File uploads must support files up to 50MB.

**NFR-1.3**: Timer must update display with minimal lag (<100ms).

### 5.2 Usability

**NFR-2.1**: UI must be intuitive with clear visual hierarchy.

**NFR-2.2**: Error messages must be user-friendly and actionable.

**NFR-2.3**: Dashboard must load user data automatically on page load.

### 5.3 Reliability

**NFR-3.1**: Database operations must handle connection failures gracefully.

**NFR-3.2**: File upload must validate file existence before processing.

**NFR-3.3**: YouTube transcript fetching must handle disabled transcripts and missing videos.

### 5.4 Maintainability

**NFR-4.1**: Code must follow consistent naming conventions.

**NFR-4.2**: API endpoints must follow RESTful principles.

**NFR-4.3**: Frontend and backend must be loosely coupled via API.

## 6. Constraints

**C-1**: Application must run on Windows platform with cmd shell.

**C-2**: Database must be file-based (SQLite) for easy deployment.

**C-3**: AI features must work without external API dependencies (except YouTube Transcript API).

**C-4**: Frontend must work in modern browsers (Chrome, Firefox, Edge, Safari).

## 7. Future Enhancements

**FE-1**: Implement password hashing with bcrypt.

**FE-2**: Add email verification for registration.

**FE-3**: Implement JWT-based authentication.

**FE-4**: Add collaborative study groups.

**FE-5**: Integrate calendar synchronization.

**FE-6**: Implement mobile-responsive design improvements.

**FE-7**: Add data export functionality.

**FE-8**: Implement real-time notifications.
