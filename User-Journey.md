# User Journey

This page walks through the typical user experiences within the KUETX Learning Management System. Each role — student, mentor, and admin — follows a distinct path in terms of features, access, and interactions.

---

## Student Journey

**1. Sign Up and Email Verification**  
- The student registers with a valid email and password.
- An email is sent with a verification link.
- After verification, the account is activated.

**2. Login and Dashboard Access**  
- The student logs in using JWT-based authentication.
- The dashboard displays available courses, newsfeed, and exam notifications.

**3. Enroll and Learn**  
- The student browses or searches for courses.
- Enrolls in a course and views structured content (text, files, videos).
- Navigates through ordered sections.

**4. Take Exams**  
- Student sees available exams for enrolled courses.
- Takes the exam and receives instant feedback.
- Past results are accessible for review.

**5. Community Interaction**  
- Views announcements and updates in the public newsfeed.
- Engages passively with mentor and admin posts.

---

## Mentor Journey

**1. Onboarded by Admin**  
- The admin assigns the mentor role after initial sign-up.
- Mentor gains access to mentor-specific dashboard.

**2. Create Courses and Content**  
- Mentor creates new courses with title, description, and categories.
- Adds and organizes course content (text, links, files).

**3. Publish Exams**  
- Mentor creates exams with multiple-choice questions.
- Can view students' scores after submissions.

**4. Post Updates**  
- Mentor posts announcements or learning materials in the newsfeed.

---

## Admin Journey

**1. Full System Access**  
- Admins can access all parts of the system via a secure dashboard.

**2. Manage Users and Roles**  
- Can view all registered users.
- Promote users to mentors or restrict access if needed.

**3. Moderate Content**  
- View and manage all courses and content submissions.
- Approve or delete posts from the newsfeed.

**4. Platform Oversight**  
- Monitor exam activity, user engagement, and database usage.
- Oversee deployment and maintenance through CI/CD tools.

---

## Summary

Each user journey is tailored for a specific role, ensuring a smooth and efficient experience for learning, teaching, or administration. The system adapts dynamically based on the authenticated user's role and permissions.
