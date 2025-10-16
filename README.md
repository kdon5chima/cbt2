📝 Computer-Based Test (CBT) Application Description

A Computer-Based Test (CBT) application is a web-based system designed to administer, manage, and grade exams automatically. In a LAN environment (like XAMPP), it operates using a classic client-server architecture: the server hosts the application, question bank, and results (PHP/MySQL), and the clients (candidates) access it via a standard web browser.

I. Server-Side Interface: The Administrator Panel

The Administrator Panel is the secured back-end used by the instructor or test coordinator. Since this panel contains sensitive data (questions, user accounts, and results), access to these specific URLs must be protected (as covered in the security guide).

Key Administrative Functions:

Question Bank Management (QBM):

CRUD Operations: Create, Read, Update, and Delete individual test questions.

Categorization: Grouping questions by subject, topic, difficulty level, or intended course.

Media Support: Ability to upload and attach images, audio, or video to questions (e.g., for visual or listening comprehension tests).

Test Creation and Configuration:

Test Assembly: Selecting questions from the QBM to create a new exam instance.

Settings: Defining crucial test parameters such as:

Total time limit (e.g., 60 minutes).

Passing score or grading criteria.

Question order randomization (per candidate, to reduce cheating).

The number of attempts allowed.

User and Enrollment Management:

Candidate Registration: Importing candidate lists or allowing self-registration (in a secure environment).

Credential Assignment: Generating unique test IDs or passwords for each candidate.

Test Assignment: Mapping specific exams to specific groups of candidates.

Results and Analytics:

Automatic Grading: The server automatically grades objective questions immediately upon submission.

Reporting: Generating detailed reports on candidate performance (scores, time taken, questions skipped).

Item Analysis: Analyzing the performance of individual questions to assess difficulty and validity.

II. Client-Side Interface: The Candidate Environment

This is the front-end interface accessed by the candidate's browser. It must be user-friendly, clean, and highly stable to prevent distraction or technical failure during the test.

Key Candidate Features:

Secure Authentication:

A clean login page requiring the unique Test ID and password assigned by the administrator.

Once logged in, the system prevents the same credentials from being used on another machine simultaneously.

Test Environment:

Question Area: Displays the current question and associated options (Multiple Choice, True/False, Fill-in-the-Blank, etc.).

Prominent Timer: A clear, non-distracting countdown timer showing the remaining time.

Navigation Panel: A sidebar or footer allowing candidates to jump directly to any question number.

Flag for Review: A toggle button allowing candidates to mark a question for later review before final submission.

Data Integrity Features:

Auto-Save: The system automatically saves the candidate's responses to the server's database every 30-60 seconds (or upon navigation). This prevents major data loss if the browser or client machine crashes.

Session Lock: Upon submission or time expiration, the candidate is locked out, and the test status is permanently marked as "Submitted."

III. Integrity and Security Considerations (Crucial for LAN)

For a CBT application on a LAN, the design must account for academic integrity:

No Right-Click/Copying: The front-end code (JavaScript) often disables right-click context menus and common keyboard shortcuts (e.g., Ctrl+C, Ctrl+P) to prevent content theft.

Full-Screen Requirement: Many CBTs utilize browser APIs to force the test into full-screen mode, minimizing the ability to switch to other applications or websites.

Question Randomization: As mentioned above, questions and answer options are often shuffled for each candidate.

IP Logging: The server logs the IP address of the client that took the test, adding a layer of auditability.
