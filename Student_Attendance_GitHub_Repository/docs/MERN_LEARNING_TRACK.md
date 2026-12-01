# MERN Learning Track — Attendance System Design Exercises

This is a separate learning track alongside the implemented Flask + SQLite application. It does not claim that the current application has been converted to MERN.

## Stack responsibilities
- **MongoDB:** document database for user, course, enrolment and attendance data.
- **Express.js:** backend API routes and middleware.
- **React.js:** reusable interface components and state management.
- **Node.js:** JavaScript runtime for the backend.
- **Mongoose:** schema and model layer for MongoDB.

## Example REST API design exercise
| Method | Example endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/courses` | List courses |
| POST | `/api/courses` | Create a course (administrator) |
| GET | `/api/courses/:courseId/attendance` | View course attendance |
| POST | `/api/attendance` | Record attendance |
| PUT | `/api/attendance/:attendanceId` | Update attendance |
| GET | `/api/students/:studentId/summary` | View attendance summary |

These are design examples, not live Flask routes or deployed endpoints.

## Conceptual MongoDB collections
- `users`: name, username/email, password hash, role and account status.
- `courses`: course code, title and assigned teacher reference.
- `enrollments`: student reference, course reference and enrolment date.
- `attendance`: student reference, course reference, date, status and recorded-by reference.

## React component ideas
`LoginForm`, `AdminDashboard`, `TeacherDashboard`, `StudentDashboard`, `CourseList`, `AttendanceForm`, `AttendanceTable`, `AttendanceSummary`.

## Evidence to attach only after completing the exercise
- [ ] Node.js/npm setup and package.json
- [ ] Express server and route exercise
- [ ] MongoDB CRUD output
- [ ] Mongoose schema/model exercise
- [ ] React component, props and state exercise
- [ ] React API-fetching exercise
- [ ] Small end-to-end MERN practice app, if actually built

Do not mark an item complete unless it has been performed and can be demonstrated.
