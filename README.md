# EduGate: Student Course Registration System (Analysis & Design)

The full analysis and design of a university course registration portal, done the Agile way: from discovery and requirements to user stories, UML models, low-fidelity prototypes and a traceability matrix.

The project starts from real problems with registration portals: they crash at peak time, course details are missing, and admin changes don't reach students straight away. It ends with a layered design where every requirement can be traced to a model and a screen.

> Group project for **IS231 – Systems Analysis and Design** at Prince Sultan University (Group 4).
> Team: Faisal Alenezi, Yazeed Alalwan, Jawad Mofareh.
> This is a design project: it contains models and prototypes, not a running application.

## The problem

| Problem | Effect |
|---|---|
| The portal fails when many students register at once | Students lose seats and the registration office gets flooded with complaints |
| Courses don't show enough detail (room, time) | Students build schedules with conflicts |
| Admin changes are not synchronized | Students see out-of-date sections |

**Goal:** a fast, stable portal where students register with no errors and faculty see live updates.

## Who uses it

| Stakeholder | Interest |
|---|---|
| Student | Search courses, view schedules, enroll, drop, get confirmation |
| Faculty member | View assigned sections and publish approved changes |
| Database administrator | Keep course, section and capacity data correct and in sync |
| Registration office | Set registration periods, eligibility and policies |

## Requirements (FURPS+)

| ID | Requirement |
|---|---|
| F1 | Reject enrollment when the student already has a course at an overlapping time |
| F2 | Let eligible students search, enroll in and drop sections |
| U1 | Responsive interface on desktop, tablet and mobile |
| U2 | Show code, section, instructor, room, time, seats and status in one consistent layout |
| R1 | Keep confirmed registrations after a service restart |
| R2 | Automated backups and recovery of enrollment records |
| P1 | 95% of course searches return within 3 seconds under the agreed test load |
| P2 | Handle concurrent enrollments **without oversubscribing a section** |
| **S1** | **Encrypt all browser-to-server traffic with HTTPS** |
| **S2** | **Role-based access control for students, faculty and administrators** |
| A1 | Scale out horizontally during peak registration |
| A2 | Log registration failures and admin updates for troubleshooting and **audit** |

## User stories and acceptance criteria

| Story | Priority | Key acceptance criteria |
|---|---|---|
| **US1** As a student, I want to search for courses by code or name | Must | Matching sections are listed; results within 3 s; "No courses found" when nothing matches |
| **US2** As a student, I want to register for courses so I can secure a seat | Must | Enrollment confirmed and seat count reduced; **rejected on time conflict**; **rejected when the section is full** |
| **US3** As a faculty member, I want to view my courses | Must | Assigned sections listed; "No assigned courses" when empty; **access denied to another instructor's sections** |

## Models

### Use cases and system context

![Use case diagram](images/use-case-diagram.png)

The C4 level 1 context: EduGate depends on the university identity service (login) and the student records system (eligibility).

![C4 system context](images/c4-system-context.png)

### System sequence diagrams

<table>
<tr>
<td width="33%"><img src="images/ssd-1-search.png" alt="SSD 1: search courses" /><br><sub>SSD 1: search courses</sub></td>
<td width="33%"><img src="images/ssd-2-register.png" alt="SSD 2: register for a section" /><br><sub>SSD 2: register (conflict and full-section paths)</sub></td>
<td width="33%"><img src="images/ssd-3-faculty-courses.png" alt="SSD 3: faculty views courses" /><br><sub>SSD 3: faculty courses (access denied path)</sub></td>
</tr>
</table>

### Activity diagram (search)

<img src="images/activity-search.png" alt="Activity diagram for course search" width="70%" />

### Design class diagram

Classes were found from the nouns and messages in the user stories and SSDs, then organised into **UI, controller and entity layers**. `Student` and `FacultyMember` inherit from `User`, and a `Course` is composed of `Section`s.

![Design class diagram](images/design-class-diagram.png)

Key responsibilities from the CRC cards:

| Class | Responsibilities |
|---|---|
| `RegistrationController` | Check the registration window, eligibility, seat availability and time conflicts, then create the enrollment |
| `Section` | Report seat availability, detect overlap with another section, update the seat count |
| `FacultyCourseController` | Return assigned sections, **verify section ownership and deny unauthorized access** |
| `CourseSearchController` | Find matching sections and return their details |

## Prototypes

Low-fidelity screens for login, course search, section details and registration, and the faculty "My Courses" page. Each element is numbered and linked to the class method that handles it (for example, the Register button calls `RegistrationController.register(studentId, sectionId)`). The screens are in the [final report](docs/EduGate-Final-Report.pdf).

## Traceability and validation

Every user story is traced through the use-case diagram, C4 context, SSD or activity diagram, CRC cards and class diagram, and its UI screen. Each FURPS+ requirement is then checked against the design and marked honestly as *covered in design*, *to verify by testing* or *not yet modeled* (audit logging, A2).

## Files

| File | Contents |
|---|---|
| [`docs/EduGate-Final-Report.pdf`](docs/EduGate-Final-Report.pdf) | Full report: discovery, vision, FURPS+, glossary, stories, SSDs, CRC cards, class diagram, prototypes, traceability |
| [`docs/EduGate-Presentation.pdf`](docs/EduGate-Presentation.pdf) | 11-slide final presentation |
| [`images/`](images) | The diagrams used in this README |

## Skills shown

Requirements engineering (FURPS+) · Agile user stories with Given/When/Then criteria · UML (use case, sequence, activity, class) · C4 modeling · CRC cards · UI prototyping · requirements traceability · security requirements (HTTPS, RBAC, audit logging)
