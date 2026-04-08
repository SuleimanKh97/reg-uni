# University Registration Simulation - Technical Deep Dive & Walkthrough

This document provides an exhaustive technical walkthrough of the University Registration Simulation project. It breaks down the architecture into three core sections: Backend & Database, Frontend Architecture, and the Full-Stack Data Life Cycle.

---

## 1. Backend & Database (Flask + MySQL)

### 1.1. Database Integration
The backend utilizes Python's **Flask** framework and connects to a relational **MySQL** database (`uni_registration_simulation`) directly via the `mysql.connector` library, prioritizing raw SQL queries over an ORM like SQLAlchemy for precise control and performance optimization.

- **Connection Management:** `backend/database.py` establishes the connection object using a centralized configuration dictionary.
- **Models/Schema:** The schema comprises several interrelated tables:
  - `department`: Departments in the university (e.g., Software Engineering).
  - `staff`: Employees with specific roles (`admin`, `hod`, `clerk`).
  - `course`: Global university course catalog.
  - `studyplan` & `plan_course`: Defines study plans and pivot links for curriculum structure.
  - `prerequisites`: Links courses to their mandatory predecessors (`Success` or `Study`).
  - `section`: Specific instantiations of courses for a term.
  - `student`: Student credentials and profile mapping to a `studyplan`.
  - `vote`: Tracking student section-votes to evaluate section demand.

*Snippet from `backend/database.py`:*
```python
import mysql.connector

db_config = {
    'host': 'localhost',
    'user': 'root',
    'password': '',
    'database': 'uni_registration_simulation'
}

def get_db_connection():
    try:
        conn = mysql.connector.connect(**db_config)
        if conn.is_connected():
            return conn
    except mysql.connector.Error as err:
        print(f"Error: {err}")
        return None
```

### 1.2. Function-by-Function Analysis (Routing & Services)
The API structure decouples the routing layer (`app.py`) from the business logic layer (`services.py`).

**Routing (`app.py`)**
This file catches HTTP paths, handles JSON parsing, and calls validators.
- `@app.route('/api/student/login', methods=['POST'])`: Takes credentials payload and invokes `login_student_service`.
- `@app.route('/api/student/vote', methods=['POST'])`: Verifies payload shape via `validators.validate_vote_data()` and invokes `submit_student_vote_service`.
- `@app.route('/api/sections', methods=['GET', 'POST'])`: Defines retrieval (GET) and creation (POST) of course sections.
- *Custom JSON Provider:* It uses `CustomJSONProvider` to serialize `datetime`, `time`, and `timedelta` objects directly from the database into JSON for the frontend.

**Services (`services.py`)**
Performs the core business logic and SQL execution.
- `login_student_service(student_id, password)`: Queries the `student` table. If credentials match, it generates a JWT token using `jwt.encode()` and returns it alongside user metadata.
- `get_student_schedule_service(student_id)`: Uses `JOIN`s to gather the published sections available specifically for the student's assigned `plan_id`.
- `submit_student_vote_service(data)`: Checks for existing votes on the same course to prevent duplicates, then `INSERT`s a new vote record. Features implicit commits (`conn.commit()`).
- `check_schedule_conflict(...)`: Runs before creating/updating sections to detect overlapping times (`start_time < %s AND end_time > %s`) for rooms and instructors.

*Snippet from `backend/services.py` (Voting Logic):*
```python
def submit_student_vote_service(data):
    conn = get_db_connection()
    cursor = conn.cursor()
    try:
        # Prevent double voting on the same course
        cursor.execute("SELECT * FROM vote WHERE student_id = %s AND course_id = %s", (data['student_id'], data['course_id']))
        if cursor.fetchone():
            return {"status": "error", "message": "لقد قمت بالتصويت لهذه المادة مسبقاً"}

        query = "INSERT INTO vote (student_id, course_id, section_id) VALUES (%s, %s, %s)"
        cursor.execute(query, (data['student_id'], data['course_id'], data.get('section_id')))
        conn.commit()
        return {"status": "success", "message": "تم تسجيل صوتك بنجاح"}
    except Exception as e:
        conn.rollback()
        return {"status": "error", "message": str(e)}
    finally:
        cursor.close()
        conn.close()
```

### 1.3. Modification Guide: Backend Extensibility
**Adding a New Field to the Database (e.g. Student Phone Number):**
1. Run SQL: `ALTER TABLE student ADD COLUMN phone_number VARCHAR(15);`
2. Update `query_insert` in `create_student_service()` to include `phone_number`.
3. Add `phone_number` to `validators.validate_student_data()` in `validators.py` for input validation.

**Adding a New Route (e.g. Get Student Profile):**
1. Add `def get_student_profile_service(student_id):` in `services.py` with the `SELECT` query.
2. In `app.py`, map the route:
```python
@app.route('/api/student/<int:student_id>/profile', methods=['GET'])
def student_profile(student_id):
    return jsonify(services.get_student_profile_service(student_id))
```

---

## 2. Frontend Architecture (React)

### 2.1. API Integration
The React application communicates with the Flask backend through **Axios**, with requests centralized in `src/api/api.js`. This creates a clean boundary and allows consistent endpoint management.
- The base URL is hardcoded locally as `http://127.0.0.1:5000/api`.
- JWT Tokens and User Data are cached in the browser's `localStorage` to persist sessions.

*Snippet from `src/api/api.js`:*
```javascript
import axios from 'axios';
const API_BASE = "http://127.0.0.1:5000/api";

export const api = {
    // Registration and Voting
    createStudent: (data) => axios.post(`${API_BASE}/students`, data),
    loginStudent: (data) => axios.post(`${API_BASE}/student/login`, data),
    submitVote: (voteData) => axios.post(`${API_BASE}/student/vote`, voteData),
    getStudentVotes: (studentId) => axios.get(`${API_BASE}/student/${studentId}/votes`),
    // ...
};
```

### 2.2. Component Logic & State
The project relies on Functional Components and Hooks (`useState`, `useEffect`).
- **Routing:** Handled via `react-router-dom` in `App.js` mapping URLs to corresponding dashboards based on the logged-in role (`/admin-dashboard`, `/hod-dashboard`, `/student`).
- **State Management:** Dashboard components aggregate states (e.g., `studyPlan`, `userVotes`, `offeredSections`). Upon mounting, `useEffect` asynchronously fetches the data.
- **Rendering Data:** Data is destructured and mapped into the DOM. For instance, in `StudentDashboard.js`, sections are mapped and grouped by `year_level` and `semester`, dynamically rendering SweetAlert2 modal popups depending on API responses.

*Snippet from `src/pages/StudentDashboard.js` (Component State):*
```javascript
const StudentDashboard = () => {
    const navigate = useNavigate();
    const [activeYear, setActiveYear] = useState(1); 
    const [studyPlan, setStudyPlan] = useState({}); 
    const [offeredSections, setOfferedSections] = useState({}); 
    const [userVotes, setUserVotes] = useState([]); 
    
    // Retrieve user from LocalStorage
    const studentUser = JSON.parse(localStorage.getItem('student_user') || '{}');

    // Mount lifecycle trigger
    useEffect(() => {
        if (!studentUser.id) {
            navigate('/');
            return;
        }
        fetchAndGroupData();
    }, []);
    // ...
};
```

### 2.3. Modification Guide: Frontend Extensibility
**Adding a New Component (e.g. Student Profile Page):**
1. Create `src/pages/StudentProfile.js` with basic scaffolding.
2. In `App.js`, import the file and add `<Route path="/student/profile" element={<StudentProfile />} />`.
3. In `StudentProfile.js`, use `useEffect` to fetch data using `api.getStudentProfile(studentUser.id)` and bind it via `useState`.

---

## 3. Full-Stack Data Life Cycle: End-to-End Flow

Let's dissect the End-to-End flow of **"A student voting for a section"**.

### Step 1: Trigger (React)
The student opens the `StudentDashboard.js` and clicks the "تصويت" (Vote) button on a specific section row. This fires `handleVoteToggle(courseId, sectionId, ...)`.

### Step 2: Prerequisite Check & API Call (React)
1. The frontend invokes `api.getPlanCoursePrereqs` to check if the course has barriers.
2. If barriers exist, it triggers a warning via `Swal.fire` ensuring the student confirms they met the conditions.
3. If confirmed, an API Call is dispatched: `api.submitVote({ student_id: '158001', course_id: 51, section_id: 1 })`.

### Step 3: Flask Processing & Business Logic (Backend)
1. Route `@app.route('/api/student/vote', methods=['POST'])` interrupts the POST request in `app.py`.
2. `validators.validate_vote_data(data)` verifies the JSON lacks empty fields properties.
3. Call descends into `services.submit_student_vote_service(data)`.
4. The service generates an SQL query: `SELECT * FROM vote WHERE student_id = %s AND course_id = %s`.
5. If no duplicate exists, it acts: `INSERT INTO vote (student_id, course_id, section_id) VALUES (%s, %s, %s);`.
6. Executes `conn.commit()`.

### Step 4: Response Handling (Backend -> Frontend)
The Flask service returns a dictionary `{"status": "success", "message": "تم تسجيل صوتك بنجاح"}`. Flask converts this implicitly to JSON and yields a `201 Created` status code to Axios.

### Step 5: UI Update (React)
The Promise in `StudentDashboard.js` resolves successfully.
1. The state updates: `setUserVotes(prev => [...prev, sectionId])`.
2. A success SweetAlert2 pops up confirming the vote.
3. `fetchAndGroupData()` is recursively called to refresh the active `totalVotes` count globally for that particular section in real-time, instantly reflecting the new percentage completion in the progress bar.
