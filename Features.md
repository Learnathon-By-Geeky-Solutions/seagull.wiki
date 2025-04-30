# Features

KUETX offers a comprehensive set of features tailored for students, mentors, and administrators. The platform is designed to facilitate learning, teaching, assessment, and collaboration in a seamless and organized way.

---

### Course Interaction

- **Browse Available Courses**  
  Students can explore and enroll in courses based on topics, discovering relevant learning paths with ease.

- **OTP Verification for Course Enrollment**  
  A one-time password (OTP) is generated and shown during enrollment. The user must correctly enter the OTP to enroll in a course.

- **Invoice Download**
  An invoice pdf file will be downloaded automatically after course enrollment  

- **Watch Lessons**  
  Access embedded YouTube videos for engaging, high-quality course content delivered directly in the platform.

- **Download Materials**  
  Get access to PDFs and supplementary resources for offline learning, enhancing study flexibility.

- **Instructor Course Management**  
  Instructors can create, update, and delete their courses, tailoring content to meet student needs.

- **Course Content Management**  
  Instructors can manage course materials, including lessons, PDFs, and quizzes, ensuring up-to-date and organized content.

---

### Interactive Quizzes & Evaluation

- **Timed Quiz Sessions**  
  Students take quizzes under time constraints, simulating real test conditions.

- **Auto-Graded Scoring**  
  Quiz submissions are automatically evaluated with instant feedback.

- **Detailed Result Breakdown**  
  Students receive question-wise analysis, showing correct answers.

- **Progress Tracking**  
  Quiz performance is recorded and reflected in the student's profile

- **Re-attempts & Practice**  
  Instructors can allow multiple attempts for practice and learning reinforcement.

---

### Interactive Discussion Forum

- **Post Creation and Management**  
  Users can create, edit, and delete their own posts.

- **Toxicity Detection**  
  Posts are scanned in real-time using Hugging Face’s `unitary/toxic-bert` to prevent harmful or offensive content.

- **Tagging System**  
  Categorize posts with tags (e.g., "Python", "Django") for easy discovery and filtering of relevant topics.

- **Nested Comments**  
  Engage in threaded, hierarchical comment discussions, powered by MPTT for seamless reply chains.

- **Upvote/Downvote System**  
  Users can upvote or downvote posts to highlight quality content, with a vote score calculated as upvotes minus downvotes.

- **Post Sorting Options**  
  Filter and sort posts by tags, recent activity, or most voted all-time.

- **User Authentication**  
  Secure registration and login ensure personalized interactions with posts, comments, and votes.

---

### Dashboards & Analytics

Insightful data visualization for both learners and instructors to monitor performance and progress.

---

### Admin Dashboard

- **Course and Quiz Management**  
  Admins can add, edit, and remove courses and quizzes, ensuring high-quality educational content.

- **Platform Analytics**  
  View key metrics, including active users in the last 7 days, total users, students, instructors, courses, and content count, with detailed user information (names and emails).

- **Forum Moderation**  
  Admins have delete access to all forum posts, maintaining a safe and constructive community environment.


## Authentication Features

- **JWT-Based Authentication**  
  Secure login and session management using JSON Web Tokens.

- **Email Verification**  
  Users must verify their email address before accessing the platform.

- **Password Reset**  
  Secure password reset via email with token-based validation.

- **Password Constraints**  
  Enforces strong password policies for better security.

---

## Responsive UI

- Fully responsive user interface for desktop and mobile devices
- Clean and consistent layout using Tailwind CSS
- Organized navigation across user roles

