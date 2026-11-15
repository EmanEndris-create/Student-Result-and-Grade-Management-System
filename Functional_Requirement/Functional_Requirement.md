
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
