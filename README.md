# reg-uni
Uni-Reg-Simulation:
A comprehensive Full-Stack web application designed to simulate and optimize academic registration processes at Jordan University of Science and Technology (JUST). The system acts as an interactive platform that bridges the gap between administrative planning and actual student needs through an intelligent voting and data analysis system.

Advanced Technical Features
1. Secure Authentication & Role-Based Access
Role-Based Portals: Separate, secure interfaces for Staff/Data Entry clerks and Students.
JWT Security: Sessions are secured using JSON Web Tokens (JWT) to manage permissions and maintain user privacy.
Smart Validation: Strict registration rules requiring official university emails (@just.edu.jo) and specific ID formats (6 digits starting with 1).
2. Intelligent Conflict Resolution Engine
Automated Auditing: A built-in logic that prevents scheduling conflicts for classrooms, instructors, and time slots.
Real-time Feedback: Staff receives immediate warnings during the scheduling process to reduce human errors.
3. Academic Logic & Prerequisites Management
Prerequisite Enforcement: The system automatically checks for "Success" or "Study" prerequisites before allowing students to vote for specific courses.
Dynamic Study Plans: Support for multiple specializations including Software Engineering (SE), Computer Science (CS), Cyber Security (CY), and Computer Information Systems (CIS).
4. Interactive Student Voting System
Data-Driven Decisions: Students vote for preferred sections, providing administrators with real-time demand data via visual progress bars.
Unified Voting Logic: Ensures students can only vote for one section per course, with the ability to withdraw or change votes easily.
🛠 Tech Stack
Frontend: React.js, Axios, Lucide-React, SweetAlert2.
Backend: Python (Flask), PyJWT, Flask-CORS.
Database: MySQL with an advanced relational schema.
Installation & Setup
Prerequisites
Python 3.10+
Node.js v16+
XAMPP Server (MySQL)
Steps
Database: Import the SQL file located in the database folder.
Backend Setup:
cd backend
pip install flask flask-cors mysql-connector-python PyJWT
python app.py
Getting Started with Create React App
This project was bootstrapped with Create React App.

Available Scripts
In the project directory, you can run:

npm start
Runs the app in the development mode.
Open http://localhost:3000 to view it in your browser.

The page will reload when you make changes.
You may also see any lint errors in the console.

npm test
Launches the test runner in the interactive watch mode.
See the section about running tests for more information.

npm run build
Builds the app for production to the build folder.
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.
Your app is ready to be deployed!

See the section about deployment for more information.

npm run eject
Note: this is a one-way operation. Once you eject, you can't go back!

If you aren't satisfied with the build tool and configuration choices, you can eject at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except eject will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use eject. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

Learn More
You can learn more in the Create React App documentation.

To learn React, check out the React documentation.
