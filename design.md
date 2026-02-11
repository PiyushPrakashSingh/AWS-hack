# Design Document: SEMS Platform

## 1. System Architecture

### 1.1 Architecture Overview

SEMS follows a three-tier architecture:

```
┌─────────────────────────────────────────┐
│         Presentation Layer              │
│  (HTML/CSS/JS - Static Files)           │
│  - index.html (Landing/Auth)            │
│  - dashboard.html (Main App)            │
│  - login.js, app.js                     │
└─────────────────┬───────────────────────┘
                  │ HTTP/REST API
┌─────────────────▼───────────────────────┐
│         Application Layer               │
│  (FastAPI Backend - main.py)            │
│  - REST API Endpoints                   │
│  - Request Validation                   │
│  - Business Logic Orchestration         │
└─────────────────┬───────────────────────┘
                  │
        ┌─────────┴─────────┐
        │                   │
┌───────▼────────┐  ┌──────▼──────────┐
│  Data Layer    │  │  AI Engine      │
│  (SQLAlchemy)  │  │  (ai_engine.py) │
│  - models.py   │  │  - Analytics    │
│  - database.py │  │  - Scheduling   │
│  - sems.db     │  │  - Flashcards   │
└────────────────┘  └─────────────────┘
```

### 1.2 Technology Stack

**Backend:**
- FastAPI 0.128.0 - Web framework
- SQLAlchemy 2.0.46 - ORM
- Uvicorn 0.40.0 - ASGI server
- Pydantic 2.12.5 - Data validation

**Frontend:**
- Vanilla JavaScript (ES6+)
- CSS3 with custom properties
- Font Awesome 6.0.0 - Icons
- Google Fonts - Typography

**AI/ML:**
- Pandas 2.3.3 - Data manipulation
- YouTube Transcript API - Video transcripts
- Regex - Pattern matching

**Database:**
- SQLite (default) - File-based database
- PostgreSQL support (optional)

## 2. Database Design

### 2.1 Entity Relationship Diagram

```
┌─────────────────────┐
│      Student        │
├─────────────────────┤
│ id (PK)             │
│ name                │
│ email (UNIQUE)      │
│ password            │
│ average_grade       │
│ attendance_rate     │
│ study_hours_per_week│
│ stress_level        │
└──────┬──────────────┘
       │ 1
       │
       │ N
┌──────▼──────────────┐       ┌─────────────────────┐
│       Task          │       │      Schedule       │
├─────────────────────┤       ├─────────────────────┤
│ id (PK)             │       │ id (PK)             │
│ content             │       │ student_id (FK)     │
│ is_completed        │       │ json_data           │
│ student_id (FK)     │       └─────────────────────┘
└─────────────────────┘
```

### 2.2 Table Schemas

**students**
```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR NOT NULL,
    email VARCHAR UNIQUE NOT NULL,
    password VARCHAR NOT NULL,
    average_grade FLOAT DEFAULT 0.0,
    attendance_rate FLOAT DEFAULT 0.0,
    study_hours_per_week FLOAT DEFAULT 0.0,
    stress_level INTEGER DEFAULT 5
);
```

**tasks**
```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    content VARCHAR NOT NULL,
    is_completed BOOLEAN DEFAULT FALSE,
    student_id INTEGER NOT NULL,
    FOREIGN KEY (student_id) REFERENCES students(id)
);
```

**schedules**
```sql
CREATE TABLE schedules (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    student_id INTEGER NOT NULL,
    json_data TEXT,
    FOREIGN KEY (student_id) REFERENCES students(id)
);
```

## 3. API Design

### 3.1 Authentication Endpoints

**POST /students/**
- Purpose: Register new student
- Request Body:
```json
{
  "name": "string",
  "email": "string",
  "password": "string",
  "average_grade": 0.0,
  "study_hours_per_week": 10.0
}
```
- Response: StudentResponse (200) or Error (400)

**POST /login/**
- Purpose: Authenticate student
- Request Body:
```json
{
  "email": "string",
  "password": "string"
}
```
- Response:
```json
{
  "id": 1,
  "name": "string",
  "email": "string"
}
```
- Status Codes: 200 (success), 404 (user not found), 401 (incorrect password)

### 3.2 Student Data Endpoints

**GET /students/{student_id}**
- Purpose: Retrieve student information
- Response: StudentResponse with all fields
- Status Codes: 200 (success), 404 (not found)

**POST /students/{student_id}/analyze**
- Purpose: Get AI-powered performance analysis
- Response:
```json
{
  "status": "Success",
  "analysis": "Current Grade: 75%",
  "recommendation": "Good progress. Identify weak spots..."
}
```

### 3.3 Task Management Endpoints

**POST /tasks/**
- Purpose: Create new task
- Request Body:
```json
{
  "content": "string",
  "student_id": 1
}
```
- Response: Task object with id

**GET /students/{student_id}/tasks**
- Purpose: Retrieve all tasks for student
- Response: Array of Task objects

**PUT /tasks/{task_id}**
- Purpose: Update task completion status
- Request Body:
```json
{
  "is_completed": true
}
```
- Response: {"status": "Updated"}

**DELETE /tasks/{task_id}**
- Purpose: Delete task
- Response: {"status": "Deleted"}

### 3.4 AI Feature Endpoints

**POST /generate-schedule/**
- Purpose: Generate AI-powered study timetable
- Request Body:
```json
{
  "subjects": [
    {"subject": "Math", "difficulty": "Hard"},
    {"subject": "Physics", "difficulty": "Medium"}
  ],
  "student_id": 1
}
```
- Response: Array of schedule objects
```json
[
  {
    "Day": "Monday",
    "Slot 1": "Math (Hard)",
    "Slot 2": "Physics (Medium)"
  }
]
```

**POST /generate-flashcards/**
- Purpose: Generate flashcards from text or YouTube video
- Request Body:
```json
{
  "topic": "https://youtube.com/watch?v=..." or "text content"
}
```
- Response: Array of flashcard objects
```json
[
  {
    "question": "What concept is: '...'?",
    "answer": "Concept Name"
  }
]
```

### 3.5 File Management Endpoints

**POST /upload/**
- Purpose: Upload study material
- Request: multipart/form-data with file
- Response: {"status": "Saved"}

**GET /files/**
- Purpose: List all uploaded files
- Response: Array of filenames

### 3.6 Static Routes

**GET /**
- Purpose: Serve landing/login page
- Response: index.html

**GET /dashboard**
- Purpose: Serve dashboard page
- Response: dashboard.html

## 4. Frontend Design

### 4.1 Page Structure

**index.html (Landing Page)**
- Hero section with value proposition
- Feature cards (AI Analytics, Smart Scheduling, Focus Mode)
- Modal overlay for login/signup
- Responsive navigation

**dashboard.html (Main Application)**
- Grid layout: Header + Left Column + Right Column
- Header: Welcome message, current date, logout button
- Left Column: Focus timer, task list
- Right Column: Progress stats, schedule generator, library

### 4.2 Component Design

**Focus Timer Component**
- Large display showing MM:SS format
- Duration input (1-120 minutes)
- Start/Stop controls
- Alert on completion
- Auto-reset after completion

**Task List Component**
- Input field for new tasks
- Task items with checkbox and delete button
- Completion summary (X/Y Done)
- Real-time updates via API

**Schedule Generator Component**
- Subject input with difficulty selector
- Subject list with remove option
- Generate button triggering AI endpoint
- Schedule display grouped by day
- Visual styling with color-coded difficulty

**Stats Dashboard Component**
- Day streak counter
- Focus time today
- Average grade display
- Grid layout for responsive design

**Library Component**
- File upload input
- Upload button
- Grid display of uploaded files
- File icons for visual representation

### 4.3 State Management

**Client-Side State (localStorage)**
- user_id: Current logged-in user ID
- user_name: User's display name

**Application State (JavaScript variables)**
- subjects: Array of subject objects for schedule generation
- timerInterval: Interval ID for timer
- timerSeconds: Remaining time in seconds

### 4.4 User Flow

**Authentication Flow:**
1. User lands on index.html
2. Clicks "Get Started" or "Log In"
3. Modal opens with login/signup form
4. On successful auth, user_id and user_name saved to localStorage
5. Redirect to /dashboard

**Dashboard Flow:**
1. Check localStorage for user_id
2. If not found, redirect to /
3. Load user data via GET /students/{id}
4. Load tasks via GET /students/{id}/tasks
5. Load files via GET /files/
6. Render all components with data

**Task Management Flow:**
1. User types task content
2. Clicks add button
3. POST /tasks/ with content and student_id
4. Reload tasks and update UI

**Schedule Generation Flow:**
1. User adds subjects with difficulty
2. Subjects stored in local array
3. User clicks "Recalculate"
4. POST /generate-schedule/ with subjects array
5. Render returned schedule grouped by day

## 5. AI Engine Design

### 5.1 Performance Analysis Algorithm

```python
def analyze_student_performance(data):
    grade = data.get("average_grade", 0)
    
    if grade < 50:
        recommendation = "Focus on reviewing basics. Try short, frequent study sessions."
    elif grade < 75:
        recommendation = "Good progress. Identify weak spots and practice more problems."
    else:
        recommendation = "Excellent! Challenge yourself with advanced topics."
    
    return {
        "status": "Success",
        "analysis": f"Current Grade: {grade}%",
        "recommendation": recommendation
    }
```

**Logic:**
- Rule-based system using grade thresholds
- Three performance tiers: <50%, 50-75%, >75%
- Personalized recommendations per tier

### 5.2 Schedule Generation Algorithm

```python
def generate_smart_timetable(subjects):
    schedule = []
    days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
    
    # Duplicate subjects to fill week
    subject_pool = subjects * 2
    random.shuffle(subject_pool)
    
    slot_counter = 0
    for day in days:
        day_schedule = {"Day": day}
        
        for i in range(1, 3):  # 2 slots per day
            if slot_counter < len(subject_pool):
                sub = subject_pool[slot_counter]
                day_schedule[f"Slot {i}"] = f"{sub['subject']} ({sub['difficulty']})"
                slot_counter += 1
            else:
                day_schedule[f"Slot {i}"] = "Free Time"
        
        schedule.append(day_schedule)
    
    return schedule
```

**Logic:**
- Distribute subjects across 7 days
- 2 time slots per day
- Random shuffling for variety
- Fill remaining slots with "Free Time"

### 5.3 Flashcard Generation Algorithm

**Step 1: Text Preprocessing**
- Remove newlines, split into sentences
- Filter sentences with minimum 20 characters

**Step 2: Pattern Matching**
- Definition pattern: "X is/are/refers to/defined as Y"
- Extract subject and definition
- Generate question: "What concept is: 'definition'?"

**Step 3: Keyword Extraction**
- Identify capitalized words (proper nouns, concepts)
- Replace keyword with blank in sentence
- Generate fill-in-the-blank question

**Step 4: Limit Results**
- Return maximum 10 flashcards
- Prioritize definition-based cards

### 5.4 YouTube Transcript Extraction

```python
def get_youtube_transcript(video_url):
    # Extract video ID from URL
    if "v=" in video_url:
        video_id = video_url.split("v=")[1].split("&")[0]
    elif "youtu.be" in video_url:
        video_id = video_url.split("/")[-1]
    
    # Fetch transcript list
    transcript_list = YouTubeTranscriptApi.list_transcripts(video_id)
    
    # Try English first, fallback to translation
    try:
        transcript = transcript_list.find_transcript(['en', 'en-US', 'en-GB'])
    except:
        transcript = transcript_list.find_transcript(['hi', 'es', 'fr', 'de', 'ja', 'ko'])
        transcript = transcript.translate('en')
    
    # Concatenate all text
    full_text = " ".join([t['text'] for t in transcript.fetch()])
    return full_text
```

**Error Handling:**
- TranscriptsDisabled: Return user-friendly message
- NoTranscriptFound: Return appropriate error
- Invalid URL: Return None

## 6. Security Considerations

### 6.1 Current Implementation

**Authentication:**
- Plain text password storage (INSECURE)
- Simple email/password validation
- localStorage for session management

**API Security:**
- No authentication tokens
- No rate limiting
- CORS enabled for all origins

### 6.2 Recommended Improvements

**Priority 1 (Critical):**
1. Implement password hashing with bcrypt
2. Add JWT-based authentication
3. Implement HTTPS/TLS
4. Add CSRF protection

**Priority 2 (Important):**
1. Implement rate limiting
2. Add input sanitization
3. Restrict CORS to specific origins
4. Add SQL injection protection (SQLAlchemy provides this)

**Priority 3 (Nice to have):**
1. Add email verification
2. Implement 2FA
3. Add session timeout
4. Implement audit logging

## 7. Styling and Theming

### 7.1 Color Palette

**Landing Page (style.css):**
- Primary Blue: #4ecdc4
- Secondary Red: #ff6b6b
- Accent Yellow: #ffe66d
- Background: #f7fff7
- Text: #2d3436
- Card Background: #ffffff

**Dashboard (dashboard.css):**
- Background Base: #FCFCFD
- Card Background: #FFFFFF
- Primary Accent: #8BA888 (sage green)
- Secondary Accent: #A6C4E0 (soft blue)
- Text Main: #4A4A4A
- Text Light: #8C8C8C
- Border: #F0F0F0

### 7.2 Typography

**Fonts:**
- Poppins: Landing page (400, 600, 700)
- Nunito: Dashboard body text (400, 600, 700)
- Quicksand: Dashboard headings (400, 500, 600)

**Hierarchy:**
- H1: 2-3.5rem, gradient text effect
- H2: 1.5-2rem
- H3: 1.25rem
- Body: 1rem
- Small: 0.9-0.95rem

### 7.3 Component Styling

**Cards:**
- Border radius: 24px
- Padding: 30-40px
- Box shadow: 0 8px 30px rgba(0,0,0,0.03)
- Border: 1px solid #F0F0F0

**Buttons:**
- Border radius: 50px (pill shape)
- Padding: 10-15px 24-30px
- Font weight: 600
- Transition: transform 0.1s, background 0.2s
- Hover: translateY(-2px) with enhanced shadow

**Inputs:**
- Border radius: 12px (standard) or 50px (search/task)
- Padding: 10-12px 15-20px
- Border: 1px or 2px solid
- Focus: Border color change to accent

## 8. Performance Optimization

### 8.1 Backend Optimization

**Database:**
- Index on email field for fast lookups
- Index on student_id foreign keys
- Connection pooling via SQLAlchemy

**API:**
- Async/await support via FastAPI
- Efficient query patterns (avoid N+1)
- Response caching for static data

### 8.2 Frontend Optimization

**Loading:**
- Minimize initial JavaScript execution
- Lazy load library files
- Defer non-critical scripts

**Rendering:**
- Batch DOM updates
- Use document fragments for lists
- Minimize reflows and repaints

**Network:**
- Combine API calls where possible
- Cache user data in memory
- Debounce input events

## 9. Error Handling

### 9.1 Backend Error Responses

**Standard Error Format:**
```json
{
  "detail": "Error message"
}
```

**HTTP Status Codes:**
- 200: Success
- 400: Bad request (validation error, duplicate email)
- 401: Unauthorized (incorrect password)
- 404: Not found (user, task, file)
- 500: Internal server error

### 9.2 Frontend Error Handling

**Network Errors:**
- Display user-friendly message
- Log error to console
- Provide retry option

**Validation Errors:**
- Show inline error messages
- Highlight invalid fields
- Prevent form submission

**Authentication Errors:**
- Display error below form
- Clear password field
- Maintain email field value

## 10. Testing Strategy

### 10.1 Backend Testing

**Unit Tests:**
- Test each AI function independently
- Test database models and relationships
- Test API endpoint logic

**Integration Tests:**
- Test API endpoints with database
- Test file upload/download flow
- Test authentication flow

### 10.2 Frontend Testing

**Manual Testing:**
- Test all user flows
- Test responsive design
- Test browser compatibility

**Automated Testing (Future):**
- E2E tests with Playwright/Cypress
- Component tests with Jest
- Visual regression tests

## 11. Deployment

### 11.1 Development Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Run server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 11.2 Production Considerations

**Server:**
- Use production ASGI server (Uvicorn with workers)
- Set up reverse proxy (Nginx)
- Enable HTTPS with SSL certificate

**Database:**
- Migrate to PostgreSQL for production
- Set up regular backups
- Implement connection pooling

**Monitoring:**
- Add application logging
- Set up error tracking (Sentry)
- Monitor performance metrics

## 12. Future Enhancements

### 12.1 Feature Roadmap

**Phase 1: Security & Stability**
- Password hashing
- JWT authentication
- Input validation improvements
- Error handling enhancements

**Phase 2: Enhanced AI**
- Machine learning models for predictions
- Personalized study recommendations
- Adaptive scheduling based on performance
- Natural language processing for flashcards

**Phase 3: Collaboration**
- Study groups
- Shared schedules
- Peer task sharing
- Discussion forums

**Phase 4: Integration**
- Calendar sync (Google, Outlook)
- LMS integration (Canvas, Moodle)
- Mobile app development
- Browser extensions

### 12.2 Technical Debt

**Current Issues:**
- Plain text password storage
- No authentication middleware
- Limited error handling in AI engine
- No data validation on frontend
- No automated tests
- Hardcoded configuration values

**Refactoring Priorities:**
1. Implement proper authentication system
2. Add comprehensive error handling
3. Create configuration management
4. Add input validation layer
5. Implement automated testing
6. Optimize database queries
