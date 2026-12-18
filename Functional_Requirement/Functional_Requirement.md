# **WOLLO UNIVERSITY**

**Kombolcha Institute of TechnologyCollege of InformaticsDepartment of Software Engineering**

**FUNCTIONAL REQUIREMENTS SPECIFICATION**

**Student Result and Grade Management System**

**Requirements Analysis & UML Modeling**

**Document Control**

| Item             | Description                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------- |
| Document title   | Functional Requirements Specification – Student Result and Grade Management System        |
| Course           | SEng5331 – Software Engineering Tools and Practice                                        |
| Primary purpose  | Define the system's user-visible functions in a clear, testable form.                     |
| Intended readers | Project group members, course instructor, and stakeholders reviewing the proposed system. |

#### **Contents**

1. Introduction and Purpose
2. System Scope and Boundaries
3. Stakeholders and Actors
4. User Stories
5. Functional Requirements
6. Detailed Use Case Specifications
7. Business Rules and Validation
8. Requirement Priorities and Traceability
9. Assumptions, Dependencies, and Open Decisions
10. Acceptance and Verification Guidance
11. References and Source Notes
12. Introduction and Purpose

#### **1, Introduction and Purpose**

This document defines the functional requirements for the proposed Student Result and Grade Management System for a university department. It translates the project proposal into specific services that the system must provide to students, instructors, the registrar, and the department head.

The requirements are written as user stories and uniquely identified functional requirements. The detailed use cases describe the normal flow, alternative flows, preconditions, and postconditions so that the group can use them to prepare the required UML use-case diagram and select important scenarios for activity and sequence diagrams.

##### **1.1 Problem addressed**

The proposal identifies manual, paper-based result handling as a source of calculation errors, delays, repeated administrative work, and difficulty accessing academic records. The system is intended to centralize course registration, grade submission, result approval and publication, GPA/CGPA calculation, report generation, and re-evaluation handling.

##### **1.2 Intended level of detail**

The requirements specify what the system shall do, not the internal Java classes, database schema, screen layout, or implementation algorithms. Those design decisions will be developed in later project phases. Any academic rule not supplied in the proposal such as the exact grading scale or maximum credit load is deliberately left configurable or marked for confirmation rather than invented.

#### **2 , System Scope and Boundaries**

##### **2.1 In-scope capabilities**

Authenticate system users and enforce role-based access for Student, Instructor, Registrar, and Department Head.

Maintain the academic information needed to identify students, courses, course offerings, instructors, and semesters.

Allow eligible students to register for available course offerings and validate the permitted credit load.

Allow instructors to enter, validate, and submit grades for students in courses assigned to them.

Allow the registrar to review submitted grades, return invalid or incomplete submissions for correction, approve results, and publish official results.

Calculate semester GPA and cumulative GPA (CGPA) using the grading scale and credit information configured for the relevant academic period.

Allow students to view published grades, GPA/CGPA, grade reports, and available transcript information.

Allow students to submit re-evaluation requests and allow the department head to review and decide on those requests.

Generate printable grade reports and transcripts for authorized users.

Allow authorized academic administrators to maintain course offerings and the academic configuration required by the above processes.

##### **2.2 Out-of-scope for the initial version**

Online tuition payment, scholarship processing, dormitory management, library services, and other student-service modules.
Learning management functions such as uploading lecture notes, assignments, or conducting online examinations.
Automatic prediction of future student performance using data mining or artificial intelligence. Such analysis appears in related research but is not included in the group's approved project proposal.
Attendance tracking as a separate module. It is mentioned in one reference paper, but it is not listed in the group's project proposal or main functionalities.
Direct integration with an external national student information system or payment gateway.
Mobile applications and public web access. These may be considered future extensions, not required initial functions.

##### **2.3 System boundary**

The system manages the workflow from course registration through grade publication and academic reporting. It relies on authorized users to provide accurate student, course, offering, enrollment, and assessment data. The system calculates results from approved grading rules; it does not independently determine university academic policy.

#### **3 , Stakeholders and Actors**

An actor is a person or external system that interacts with the system to achieve a goal. The four primary actors below are taken directly from the group's project proposal.

| Actor           | Main goals and responsibilities                                                                                              | Access boundary                                                                                        |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Student         | Register for courses; view published grades, GPA/CGPA, and transcript; submit and track a re-evaluation request.             | May access only their own academic record and permitted registration functions.                        |
| Instructor      | View assigned course offerings and enrolled students; enter, validate, and submit grades for assigned courses.               | May manage grades only for course offerings assigned to that instructor and while grade entry is open. |
| Registrar       | Manage course offerings; review grade submissions; approve and publish official results; generate official academic records. | May manage academic records and result publication according to registrar permissions.                 |
| Department Head | Monitor departmental academic performance; review re-evaluation requests and record decisions.                               | May view authorized departmental summaries and decide re-evaluation requests.                          |

##### **3.1 Actor interaction**

· Student ↔ System: login, course registration, view published results, request re-evaluation, view reports/transcript.

· Instructor ↔ System: login, view assigned courses and class lists, enter grades, validate and submit grade sheets.

· Registrar ↔ System: login, manage course offerings, review submissions, approve/return grades, publish results, generate official reports.

· Department Head ↔ System: login, monitor performance summaries, review re-evaluation requests, approve or reject requests.


# 4. User Stories

The following user stories express requirements from each actor's perspective. Each story has an identifier that can be referenced in the functional requirement list and UML models.

| ID    | Actor           | I want to...                                            | So that...                                                                |
| ----- | --------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| US-01 | User            | Log in using my authorized account                      | I can access functions permitted for my role.                             |
| US-02 | Student         | View my academic profile                                | I can confirm my identity and academic information.                       |
| US-03 | Registrar       | Create and maintain course offerings for a semester     | Students can register and instructors can manage assigned classes.        |
| US-04 | Student         | See available course offerings and register             | I can enroll in courses for the semester.                                 |
| US-05 | Student         | See my registered courses and total credit load         | I can confirm that my registration is correct and within policy.          |
| US-06 | Instructor      | View the course offerings assigned to me                | I can work only with my authorized classes.                               |
| US-07 | Instructor      | Enter marks/grades for enrolled students                | Each student's assessment result is recorded.                             |
| US-08 | Instructor      | Validate and submit a completed grade sheet             | The registrar can review the submitted results.                           |
| US-09 | Registrar       | Review submitted grade sheets                           | I can identify missing, invalid, or inconsistent entries before approval. |
| US-10 | Registrar       | Return a grade sheet for correction                     | The instructor can fix identified issues before publication.              |
| US-11 | Registrar       | Approve and publish results                             | Students can access official results.                                     |
| US-12 | Student         | View my published course grades                         | I can understand my academic performance.                                 |
| US-13 | Student         | View my semester GPA and cumulative GPA                 | I can monitor my academic standing.                                       |
| US-14 | Student         | Generate or print my grade report/transcript            | I can keep an official or personal record of my results.                  |
| US-15 | Student         | Request re-evaluation of a published grade              | I can ask the department to review a result I believe is incorrect.       |
| US-16 | Department Head | Review a re-evaluation request and record a decision    | The request is handled through a traceable process.                       |
| US-17 | Student         | View the status and outcome of my re-evaluation request | I know whether the request is pending, approved, or rejected.             |
| US-18 | Department Head | View departmental academic performance summaries        | I can monitor student and course performance.                             |

#  **WOLLO UNIVERSITY**

  **Kombolcha Institute of TechnologyCollege of InformaticsDepartment of Software Engineering**

**FUNCTIONAL REQUIREMENTS SPECIFICATION**

**Student Result and Grade Management System**

**Requirements Analysis & UML Modeling**

**Document Control**

| Item | Description |
|---|---|
| Document title | Functional Requirements Specification – Student Result and Grade Management System |
| Course | SEng5331 – Software Engineering Tools and Practice |
| Primary purpose | Define the system's user-visible functions in a clear, testable form. |
| Intended readers | Project group members, course instructor, and stakeholders reviewing the proposed system. |

#### **Contents**

1. Introduction and Purpose
2. System Scope and Boundaries
3. Stakeholders and Actors
4. User Stories
5. Functional Requirements
6. Detailed Use Case Specifications
7. Business Rules and Validation
8. Requirement Priorities and Traceability
9. Assumptions, Dependencies, and Open Decisions
10. Acceptance and Verification Guidance
11. References and Source Notes
12. Introduction and Purpose


#### **1, Introduction and Purpose**

This document defines the functional requirements for the proposed Student Result and Grade Management System for a university department. It translates the project proposal into specific services that the system must provide to students, instructors, the registrar, and the department head.

The requirements are written as user stories and uniquely identified functional requirements. The detailed use cases describe the normal flow, alternative flows, preconditions, and postconditions so that the group can use them to prepare the required UML use-case diagram and select important scenarios for activity and sequence diagrams.

##### **1.1 Problem addressed** 

The proposal identifies manual, paper-based result handling as a source of calculation errors, delays, repeated administrative work, and difficulty accessing academic records. The system is intended to centralize course registration, grade submission, result approval and publication, GPA/CGPA calculation, report generation, and re-evaluation handling.

##### **1.2 Intended level of detail**

The requirements specify what the system shall do, not the internal Java classes, database schema, screen layout, or implementation algorithms. Those design decisions will be developed in later project phases. Any academic rule not supplied in the proposal such as the exact grading scale or maximum credit load is deliberately left configurable or marked for confirmation rather than invented.

#### **2 , System Scope and Boundaries**

##### **2.1 In-scope capabilities**

Authenticate system users and enforce role-based access for Student, Instructor, Registrar, and Department Head.

Maintain the academic information needed to identify students, courses, course offerings, instructors, and semesters.

Allow eligible students to register for available course offerings and validate the permitted credit load.

Allow instructors to enter, validate, and submit grades for students in courses assigned to them.

Allow the registrar to review submitted grades, return invalid or incomplete submissions for correction, approve results, and publish official results.

Calculate semester GPA and cumulative GPA (CGPA) using the grading scale and credit information configured for the relevant academic period.

Allow students to view published grades, GPA/CGPA, grade reports, and available transcript information.

Allow students to submit re-evaluation requests and allow the department head to review and decide on those requests.

Generate printable grade reports and transcripts for authorized users.

Allow authorized academic administrators to maintain course offerings and the academic configuration required by the above processes.

##### **2.2 Out-of-scope for the initial version**


Online tuition payment, scholarship processing, dormitory management, library services, and other student-service modules.
Learning management functions such as uploading lecture notes, assignments, or conducting online examinations.
Automatic prediction of future student performance using data mining or artificial intelligence. Such analysis appears in related research but is not included in the group's approved project proposal.
Attendance tracking as a separate module. It is mentioned in one reference paper, but it is not listed in the group's project proposal or main functionalities.
Direct integration with an external national student information system or payment gateway.
Mobile applications and public web access. These may be considered future extensions, not required initial functions.

##### **2.3 System boundary**


The system manages the workflow from course registration through grade publication and academic reporting. It relies on authorized users to provide accurate student, course, offering, enrollment, and assessment data. The system calculates results from approved grading rules; it does not independently determine university academic policy.


#### **3 , Stakeholders and Actors**


An actor is a person or external system that interacts with the system to achieve a goal. The four primary actors below are taken directly from the group's project proposal.

| Actor | Main goals and responsibilities | Access boundary |
|---|---|---|
| Student | Register for courses; view published grades, GPA/CGPA, and transcript; submit and track a re-evaluation request. | May access only their own academic record and permitted registration functions. |
| Instructor | View assigned course offerings and enrolled students; enter, validate, and submit grades for assigned courses. | May manage grades only for course offerings assigned to that instructor and while grade entry is open. |
| Registrar | Manage course offerings; review grade submissions; approve and publish official results; generate official academic records. | May manage academic records and result publication according to registrar permissions. |
| Department Head | Monitor departmental academic performance; review re-evaluation requests and record decisions. | May view authorized departmental summaries and decide re-evaluation requests. |


##### **3.1 Actor interaction**

· Student ↔ System: login, course registration, view published results, request re-evaluation, view reports/transcript.

· Instructor ↔ System: login, view assigned courses and class lists, enter grades, validate and submit grade sheets.

· Registrar ↔ System: login, manage course offerings, review submissions, approve/return grades, publish results, generate official reports.

· Department Head ↔ System: login, monitor performance summaries, review re-evaluation requests, approve or reject requests.

# 4. User Stories

The following user stories express requirements from each actor's perspective. Each story has an identifier that can be referenced in the functional requirement list and UML models.

| ID    | Actor           | I want to...                                            | So that...                                                                |
| ----- | --------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| US-01 | User            | Log in using my authorized account                      | I can access functions permitted for my role.                             |
| US-02 | Student         | View my academic profile                                | I can confirm my identity and academic information.                       |
| US-03 | Registrar       | Create and maintain course offerings for a semester     | Students can register and instructors can manage assigned classes.        |
| US-04 | Student         | See available course offerings and register             | I can enroll in courses for the semester.                                 |
| US-05 | Student         | See my registered courses and total credit load         | I can confirm that my registration is correct and within policy.          |
| US-06 | Instructor      | View the course offerings assigned to me                | I can work only with my authorized classes.                               |
| US-07 | Instructor      | Enter marks/grades for enrolled students                | Each student's assessment result is recorded.                             |
| US-08 | Instructor      | Validate and submit a completed grade sheet             | The registrar can review the submitted results.                           |
| US-09 | Registrar       | Review submitted grade sheets                           | I can identify missing, invalid, or inconsistent entries before approval. |
| US-10 | Registrar       | Return a grade sheet for correction                     | The instructor can fix identified issues before publication.              |
| US-11 | Registrar       | Approve and publish results                             | Students can access official results.                                     |
| US-12 | Student         | View my published course grades                         | I can understand my academic performance.                                 |
| US-13 | Student         | View my semester GPA and cumulative GPA                 | I can monitor my academic standing.                                       |
| US-14 | Student         | Generate or print my grade report/transcript            | I can keep an official or personal record of my results.                  |
| US-15 | Student         | Request re-evaluation of a published grade              | I can ask the department to review a result I believe is incorrect.       |
| US-16 | Department Head | Review a re-evaluation request and record a decision    | The request is handled through a traceable process.                       |
| US-17 | Student         | View the status and outcome of my re-evaluation request | I know whether the request is pending, approved, or rejected.             |
| US-18 | Department Head | View departmental academic performance summaries        | I can monitor student and course performance.                             |

# 5. Functional Requirements

The word "shall" indicates a mandatory system capability. Each requirement is independently identifiable and should be testable. Unless a requirement states otherwise, the function is available only after successful login and only to an actor with the appropriate permission.


| ID | Requirement Area | Functional Requirement Statement | Actor | Story |
|---|---|---|---|---|
| FR-01 | User authentication | The system shall allow a registered user to log in using valid credentials. | All actors | US-01 |
| FR-02 | Authentication validation | The system shall reject invalid login credentials and display a clear, non-revealing error message. | All actors | US-01 |
| FR-03 | Role identification | The system shall identify the authenticated user's role and provide the corresponding role-specific functions. | All actors | US-01 |
| FR-04 | Access control | The system shall prevent a user from viewing or modifying functions and records outside that user's assigned permissions. | All actors | US-01–US-18 |
| FR-05 | Logout | The system shall allow an authenticated user to end the active session. | All actors | US-01 |
| FR-06 | Student record retrieval | The system shall allow a student to view their own academic profile and registered-course information. | Student | US-02 |
| FR-07 | Course offering management | The system shall allow the registrar to create, view, update, and deactivate course offerings for an academic semester. | Registrar | US-03 |
| FR-08 | Offering details | The system shall store and display the course code, course title, credit value, semester, academic year, assigned instructor, and registration status for each offering. | Registrar | US-03 |
| FR-09 | Available course listing | The system shall show students the course offerings open for registration in the relevant semester. | Student | US-04 |
| FR-10 | Course registration | The system shall allow a student to register for one or more available course offerings. | Student | US-04 |
| FR-11 | Registration validation | The system shall prevent registration in a course offering that is closed, inactive, or otherwise not available to the student. | Student | US-04 |
| FR-12 | Credit-load validation | The system shall calculate the total registered credits and prevent a registration action that exceeds the maximum credit load configured for the applicable academic period. | Student | US-05 |
| FR-13 | Duplicate registration prevention | The system shall prevent the same student from registering more than once in the same course offering. | Student | US-04 |
| FR-14 | Registration summary | The system shall display the student's registered course list and total credit load after registration changes. | Student | US-05 |
| FR-15 | Assigned course list | The system shall allow an instructor to view only the course offerings assigned to that instructor. | Instructor | US-06 |
| FR-16 | Enrolled student list | The system shall display the students registered in an instructor's selected course offering. | Instructor | US-06 |
| FR-17 | Grade entry | The system shall allow an instructor to enter assessment marks or final grades for students enrolled in an assigned course offering. | Instructor | US-07 |
| FR-18 | Grade validation | The system shall validate entered marks/grades against the configured grading rules and reject values outside the permitted range or format. | Instructor | US-07 |
| FR-19 | Grade completeness check | The system shall identify enrolled students whose required grade information has not been entered before submission. | Instructor | US-08 |
| FR-20 | Grade sheet submission | The system shall allow an instructor to submit a completed grade sheet for registrar review. | Instructor | US-08 |
| FR-21 | Submission status | The system shall record and display the grade sheet status, such as Draft, Submitted, Returned for Correction, Approved, or Published. | Instructor, Registrar | US-08–US-11 |