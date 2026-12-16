AU Face Attendance
A lightweight, camera-based attendance system built by the AI Society at Air University Karachi Campus. The system uses a standard webcam to detect and recognize students' faces in real time, then automatically records their attendance in an Excel file, with no manual roll calls and no paperwork.

How It Works
	1. The webcam opens and detects faces in the live feed.
	2. Each detected face is matched against stored student photos in known_faces/.
	3. On a successful match, the system logs Roll No | Name | Date | Time | Status into a daily .xlsx file in attendance_logs/.
	4. Duplicate marking is blocked, so each student is recorded only once per session.
	5. Unrecognized faces are labeled "Unknown" and are never logged.

Tech Stack
	* Python 3.10 / 3.11
	* OpenCV (opencv-python) for camera capture
	* DeepFace or face_recognition for face matching
	* pandas + openpyxl for Excel output

Project Structure
au-face-attendance/
├── known_faces/        # Student photos named RollNo_FullName.jpg
├── attendance_logs/    # Generated daily Excel attendance files
├── src/                # Core modules (excel_logger, face_matcher, main)
└── tests/              # Test scripts

Scope
This is a focused, working camera-to-Excel pipeline. It intentionally has no login portals, no cloud databases, and no mobile app.

Privacy Note
Student photos are used only with explicit consent and are excluded from version control via .gitignore.

Team
Built by the AI.Hub Society, Air University Karachi Campus.
