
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

Authenticate system users and enforce role-based access for Student, Instructor, Registrar, and Department Head.

Maintain the academic information needed to identify students, courses, course offerings, instructors, and semesters.

Allow eligible students to register for available course offerings and validate the permitted credit load.

Allow instructors to enter, validate, and submit grades for students in courses assigned to them.

Allow the registrar to review submitted grades, return invalid or incomplete submissions for correction, approve results, and publish official results.

Calculate semester GPA and cumulative GPA (CGPA) using the grading scale and credit information configured for the relevant academic period.

Allow students to view published grades, GPA/CGPA, grade reports, and available transcript information.

Allow students to submit re-evaluation requests and allow the department head to review and decide on those requests.

Generate printable grade reports and transcripts for authorized users.

Allow authorized academic administrators to maintain course offerings and the academic configuration required by the above processes.

##### **2.2 Out-of-scope for the initial version**


Online tuition payment, scholarship processing, dormitory management, library services, and other student-service modules.
Learning management functions such as uploading lecture notes, assignments, or conducting online examinations.
Automatic prediction of future student performance using data mining or artificial intelligence. Such analysis appears in related research but is not included in the group's approved project proposal.
Attendance tracking as a separate module. It is mentioned in one reference paper, but it is not listed in the group's project proposal or main functionalities.
Direct integration with an external national student information system or payment gateway.
Mobile applications and public web access. These may be considered future extensions, not required initial functions.

##### **2.3 System boundary**


The system manages the workflow from course registration through grade publication and academic reporting. It relies on authorized users to provide accurate student, course, offering, enrollment, and assessment data. The system calculates results from approved grading rules; it does not independently determine university academic policy.


#### **3 , Stakeholders and Actors**


An actor is a person or external system that interacts with the system to achieve a goal. The four primary actors below are taken directly from the group's project proposal.

| Actor | Main goals and responsibilities | Access boundary |
|---|---|---|
| Student | Register for courses; view published grades, GPA/CGPA, and transcript; submit and track a re-evaluation request. | May access only their own academic record and permitted registration functions. |
| Instructor | View assigned course offerings and enrolled students; enter, validate, and submit grades for assigned courses. | May manage grades only for course offerings assigned to that instructor and while grade entry is open. |
| Registrar | Manage course offerings; configure the grading scale, credit limit, and academic rules; review grade submissions; approve and publish official results; generate official academic records. | May manage academic records, academic configuration, and result publication according to registrar permissions. |
| Department Head | Monitor departmental academic performance; review re-evaluation requests and record decisions. | May view authorized departmental summaries and decide re-evaluation requests. |


##### **3.1 Actor interaction**

· Student ↔ System: login, course registration, view published results, request re-evaluation, view reports/transcript.

· Instructor ↔ System: login, view assigned courses and class lists, enter grades, validate and submit grade sheets.

· Registrar ↔ System: login, manage course offerings, configure academic rules, review submissions, approve/return grades, publish results, generate official reports.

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
| US-19 | Registrar       | Configure the grading scale, credit limit, CGPA rules, and academic periods | Validation and GPA calculation follow official university policy. |

# 5. Functional Requirements

The word "shall" indicates a mandatory system capability. Each requirement is independently identifiable and should be testable. Unless a requirement states otherwise, the function is available only after successful login and only to an actor with the appropriate permission.


| ID | Requirement Area | Functional Requirement Statement | Actor | Story |
|---|---|---|---|---|
| FR-01 | User authentication | The system shall allow a registered user to log in using valid credentials. | All actors | US-01 |
| FR-02 | Authentication validation | The system shall reject invalid login credentials and display a clear, non-revealing error message. | All actors | US-01 |
| FR-03 | Role identification | The system shall identify the authenticated user's role and provide the corresponding role-specific functions. | All actors | US-01 |
| FR-04 | Access control | The system shall prevent a user from viewing or modifying functions and records outside that user's assigned permissions. | All actors | US-01–US-19 |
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
| FR-22 | Registrar review | The system shall allow the registrar to view submitted grade sheets and their student-level grade entries. | Registrar | US-09 |
| FR-23 | Grade sheet return | The system shall allow the registrar to return a submission to the responsible instructor with a recorded reason for correction. | Registrar | US-10 |
| FR-24 | Grade approval | The system shall allow the registrar to approve a grade sheet after the required review and validation are completed. | Registrar | US-11 |
| FR-25 | Result publication | The system shall allow the registrar to publish approved results for the relevant course offering or semester. | Registrar | US-11 |
| FR-26 | Publication control | The system shall not make an unapproved or returned grade sheet visible to students as an official result. | Registrar | US-11 |
| FR-27 | Published grade viewing | The system shall allow a student to view grades only for their own course registrations and only after the results have been published. | Student | US-12 |
| FR-28 | Grade-point mapping | The system shall map a published course grade to its corresponding grade point using the grading scale configured by the authorized institution. | System / Registrar configuration | US-13 |
| FR-29 | Semester GPA calculation | The system shall calculate a student's semester GPA using the applicable course credit values and grade points for that semester. | System | US-13 |
| FR-30 | CGPA calculation | The system shall calculate a student's cumulative GPA using the applicable completed course records and the institution's approved CGPA policy. | System | US-13 |
| FR-31 | GPA display | The system shall display semester GPA and CGPA with the academic period to which each value applies. | Student | US-13 |
| FR-32 | Grade report generation | The system shall generate a grade report for a student containing the relevant course, credit, grade, grade-point, and GPA information available for the selected period. | Student, Registrar | US-14 |
| FR-33 | Transcript generation | The system shall generate a transcript containing the student's available published academic results across applicable semesters. | Student, Registrar | US-14 |
| FR-34 | Printable output | The system shall provide grade reports and transcripts in a print-friendly format. | Student, Registrar | US-14 |
| FR-35 | Re-evaluation request | The system shall allow a student to submit a re-evaluation request for an eligible published course result. | Student | US-15 |
| FR-36 | Request reason | The system shall require the student to provide the course/result concerned and a reason for requesting re-evaluation. | Student | US-15 |
| FR-37 | Request tracking | The system shall assign a unique reference and status to each re-evaluation request. | Student, Department Head | US-15–US-17 |
| FR-38 | Request review | The system shall allow the department head to view submitted re-evaluation requests and their supporting details. | Department Head | US-16 |
| FR-39 | Request decision | The system shall allow the department head to approve or reject a re-evaluation request and record the decision and explanation. | Department Head | US-16 |
| FR-40 | Request outcome visibility | The system shall allow the student to view the status and recorded outcome of their own re-evaluation request. | Student | US-17 |
| FR-41 | Academic performance monitoring | The system shall allow the department head to view academic performance summaries for authorized departmental courses and semesters. | Department Head | US-18 |
| FR-42 | Record consistency | The system shall maintain consistent links between students, course offerings, registrations, grade records, and published reports. | System | US-02–US-18 |
| FR-43 | Change traceability | The system shall retain the status and relevant history of grade submission, approval, publication, and re-evaluation decisions for accountability. | Registrar, Department Head | US-08–US-17 |
| FR-44 | Grading scale configuration | The system shall allow the registrar to define and update the grading scale for an academic period, including mark ranges, letter grades, grade points, and the pass/fail threshold. | Registrar | US-19 |
| FR-45 | Credit and CGPA policy configuration | The system shall allow the registrar to configure the maximum credit load and the CGPA policy parameters (such as rounding and repeated-course treatment) for an academic period. | Registrar | US-19 |
| FR-46 | Academic period configuration | The system shall allow an authorized user to configure the registration, grade-entry, and re-evaluation periods. The user who controls these periods is to be confirmed (see Section 9.2). | Registrar (to be confirmed) | US-19 |

# 6. Detailed Use Case Specifications

The following use cases provide the main behavioral descriptions for the system. They are suitable candidates for the complete use-case diagram. The group should select three or four high-value use cases for the required activity and sequence diagrams.

### UC-01: Authenticate User

| Field | Specification |
|---|---|
| **Primary actor** | Student, Instructor, Registrar, Department Head |
| **Goal** | Enter the system and access functions allowed for the user's role. |
| **Preconditions** | The user has an active account; the system is available. |
| **Trigger** | The user opens the login function and submits credentials. |
| **Main flow** | 1. System displays the login form.<br>2. User enters username and password.<br>3. System validates the credentials.<br>4. System identifies the user's role.<br>5. System opens the relevant dashboard. |
| **Alternative flow** | A1. If credentials are invalid, the system rejects the attempt and displays an error.<br>A2. If the account is inactive or access is blocked, the system denies access and informs the user. |
| **Postconditions** | A valid user has an authenticated session; an invalid user remains unauthenticated. |
| **Related requirements** | FR-01 to FR-05 |

### UC-02: Register for Courses

| Field | Specification |
|---|---|
| **Primary actor** | Student |
| **Goal** | Register for available course offerings in the current semester. |
| **Preconditions** | Student is authenticated; registration period is open; course offerings are available. |
| **Trigger** | Student selects Course Registration. |
| **Main flow** | 1. System lists available offerings.<br>2. Student selects desired courses.<br>3. System checks offering availability and duplicate enrollment.<br>4. System calculates the total credit load including the selected courses.<br>5. System compares the total with the configured maximum.<br>6. If valid, system saves the registration.<br>7. System displays the registered courses and total credits. |
| **Alternative flow** | A1. An offering is closed or inactive: system rejects that selection and explains why.<br>A2. Student is already registered: system prevents duplicate registration.<br>A3. Credit load exceeds the configured maximum: system rejects the change and displays the permitted limit and current total.<br>A4. Registration period is closed: system does not accept registration. |
| **Postconditions** | Successful registrations are saved and visible in the student's registration summary; rejected selections do not change the registration. |
| **Related requirements** | FR-09 to FR-14 |

### UC-03: Enter and Submit Grades

| Field | Specification |
|---|---|
| **Primary actor** | Instructor |
| **Goal** | Record grades for students enrolled in an assigned course and submit the grade sheet. |
| **Preconditions** | Instructor is authenticated; course offering is assigned to the instructor; grade-entry period is open. |
| **Trigger** | Instructor opens a selected assigned course offering. |
| **Main flow** | 1. System displays the enrolled student list.<br>2. Instructor enters the required marks/grades.<br>3. System validates each value against configured rules.<br>4. System identifies missing required entries.<br>5. Instructor corrects invalid or missing entries.<br>6. Instructor submits the completed grade sheet.<br>7. System records the submission and changes its status to Submitted.<br>8. System makes the submission available to the registrar for review. |
| **Alternative flow** | A1. Instructor attempts to access a course not assigned to them: system denies access.<br><br>A2. A grade is outside the permitted range or format: system highlights the entry and requests correction.<br><br>A3. Required grades are missing: system prevents submission and identifies missing records.<br><br>A4. A technical failure occurs: system reports that submission was not completed and must not show a false Submitted status. |
| **Postconditions** | A complete submission is stored with Submitted status, or the grade sheet remains unsubmitted for correction. |
| **Related requirements** | FR-15 to FR-21 |

### UC-04: Review, Approve, and Publish Results

| Field | Specification |
|---|---|
| **Primary actor** | Registrar |
| **Goal** | Check submitted grade sheets, approve valid results, and publish official results. |
| **Preconditions** | Registrar is authenticated; at least one instructor grade sheet has been submitted. |
| **Trigger** | Registrar opens the pending grade-submission queue. |
| **Main flow** | 1. System lists submitted grade sheets.<br>2. Registrar selects a submission.<br>3. System displays course, semester, instructor, enrolled students, and entered grades.<br>4. Registrar checks completeness and validity.<br>5. If corrections are required, registrar returns the sheet with a reason.<br>6. If acceptable, registrar approves the sheet.<br>7. Registrar initiates publication.<br>8. System changes the result status to Published and makes it visible to the relevant students. |
| **Alternative flow** | A1. Missing or invalid data is found: registrar returns the sheet with a reason; instructor must correct and resubmit.<br><br>A2. The submission is already published: system prevents duplicate publication.<br><br>A3. Registrar lacks permission: system denies the action.<br><br>A4. Publication fails: system retains the non-published state and informs the registrar. |
| **Postconditions** | The grade sheet is either returned for correction, approved but not yet published, or published as an official result. |
| **Related requirements** | FR-21 to FR-27, FR-43 |

### UC-05: Calculate and View GPA/CGPA

| Field | Specification |
|---|---|
| **Primary actor** | Student (calculation is performed by the system) |
| **Goal** | View semester GPA and cumulative GPA calculated from published academic results. |
| **Preconditions** | Student is authenticated; relevant results have been published; grading scale and credit values are configured. |
| **Trigger** | Student opens Academic Results or GPA Summary. |
| **Main flow** | 1. Student selects a semester or cumulative summary.<br>2. System retrieves the student's published course results and credit values.<br>3. System maps grades to grade points using the configured scale.<br>4. System calculates semester GPA and/or CGPA according to the approved institutional formula.<br>5. System displays the values and the academic period covered. |
| **Alternative flow** | A1. No published results exist for the selected period: system explains that no GPA is available yet.<br><br>A2. A required grade-point mapping or credit value is missing: system does not produce a misleading GPA and flags the record for authorized correction. |
| **Postconditions** | The student sees a calculated GPA/CGPA based on available eligible published records. |
| **Related requirements** | FR-27 to FR-31 |

### UC-06: Request Re-evaluation

| Field | Specification |
|---|---|
| **Primary actor** | Student |
| **Supporting actor** | Department Head |
| **Goal** | Ask for a review of a published course result and track the decision. |
| **Preconditions** | Student is authenticated; the result is published; request is within the re-evaluation period defined by the institution. |
| **Trigger** | Student selects Request Re-evaluation for an eligible result. |
| **Main flow** | 1. System displays eligible published course results.<br>2. Student selects the course/result.<br>3. Student enters the reason.<br>4. System validates required information and eligibility.<br>5. System creates a uniquely identified request with Pending status.<br>6. System makes the request available to the department head.<br>7. Department head reviews the request and records an approval or rejection with an explanation.<br>8. System updates the request status.<br>9. Student views the decision and explanation. |
| **Alternative flow** | A1. The selected result is not published or is outside the allowed request period: system rejects the request.<br><br>A2. Required reason is missing: system asks the student to complete it.<br><br>A3. A duplicate active request exists for the same result: system prevents duplicate submission or informs the student of the existing request.<br><br>A4. The department head has not yet decided: request remains Pending. |
| **Postconditions** | A request is stored with a traceable status and decision history; the student can view their own request outcome. |
| **Related requirements** | FR-35 to FR-40, FR-43 |

### UC-07: Generate Grade Report or Transcript

| Field | Specification |
|---|---|
| **Primary actor** | Student or Registrar |
| **Goal** | Produce a readable, printable record of published academic results. |
| **Preconditions** | Student is authenticated, or registrar has authorized access; academic results exist. |
| **Trigger** | Actor selects Generate Grade Report or Generate Transcript. |
| **Main flow** | 1. Actor selects the student and, where relevant, academic period.<br>2. System retrieves eligible published results.<br>3. System prepares the report with student identification, course details, credits, grades, and GPA information available.<br>4. System displays a preview.<br>5. Actor prints or saves the print-friendly output. |
| **Alternative flow** | A1. No published results exist: system informs the actor that there is no report data.<br><br>A2. Student attempts to access another student's report: system denies access.<br><br>A3. Registrar requests an unauthorized record: system denies access. |
| **Postconditions** | A report is displayed in a print-friendly format; no unpublished result is exposed as official. |
| **Related requirements** | FR-32 to FR-34 |

### UC-08: Configure Academic Rules

| Field | Specification |
|---|---|
| **Primary actor** | Registrar |
| **Goal** | Maintain the grading scale, credit limit, and CGPA parameters used by validation and GPA calculation. |
| **Preconditions** | Registrar is authenticated and has configuration permission. |
| **Trigger** | Registrar opens Academic Configuration. |
| **Main flow** | 1. System displays the current settings for the selected academic period.<br>2. Registrar selects an item to edit.<br>3. Registrar enters the new values.<br>4. System validates the values.<br>5. Registrar confirms the change.<br>6. System saves the settings and records who made the change and when.<br>7. System displays the updated configuration. |
| **Alternative flow** | A1. Mark ranges overlap or leave gaps, or a value is non-numeric: system rejects the change and highlights the problem.<br><br>A2. The change would affect results that are already published: handling is a policy decision to be confirmed (see Section 9.2). |
| **Postconditions** | The new configuration is stored and applies to later validation and calculation. |
| **Related requirements** | FR-12, FR-18, FR-28 to FR-30, FR-43 to FR-46 |

## 7. Business Rules and Validation

Business rules constrain how the system processes academic data. The proposal explicitly requires credit-load validation, valid grade ranges, pass/fail thresholds, and calculation based on a defined grading scale. The exact numerical policies are not included in the supplied project proposal; they must be obtained from the department or registrar before implementation.

| Rule ID | Business rule |
|---|---|
| BR-01 | Only authenticated users may access protected functions. |
| BR-02 | A user may perform only the operations permitted by the user's role. |
| BR-03 | A student may view only their own academic results and transcript. |
| BR-04 | An instructor may enter or submit grades only for course offerings assigned to that instructor. |
| BR-05 | A student may register only during an open registration period and in an available course offering. |
| BR-06 | A student must not be registered more than once in the same course offering. |
| BR-07 | The sum of registered course credits must not exceed the maximum credit load configured for the relevant academic period. |
| BR-08 | Grade values must follow the grading range and format configured by the institution. |
| BR-09 | A grade sheet with missing required entries must not be submitted as complete. |
| BR-10 | Only a registrar-authorized approval and publication makes a result official and visible to students. |
| BR-11 | GPA and CGPA must be calculated using the applicable institutional grading scale, grade-point mapping, course credits, and CGPA policy. |
| BR-12 | The system must not calculate or display an official GPA from incomplete or unpublished results as though it were final. |
| BR-13 | A re-evaluation request must refer to an eligible published course result and include a reason. |
| BR-14 | A re-evaluation request decision must be recorded with the decision-maker, status, and explanation. |
| BR-15 | The system must preserve the relationship between student, course offering, registration, grade, and report records. |
| BR-16 | Changes to the grading or credit configuration must be recorded with the user and time of the change, and must apply by academic period. |

### 7.1 GPA/CGPA policy note

The system must support the university's approved GPA/CGPA method. A commonly used weighted calculation may be expressed as GPA = sum(grade point × course credit) / sum(course credits), but the group must confirm the institution's official treatment of repeated courses, withdrawals, incomplete grades, pass/fail courses, exclusions, and rounding before implementing this formula. This expression is a design clarification, not a confirmed university policy.

### 7.2 Grade scale note

Do not hard-code a grading scale from the research papers. One supplied paper gives an example letter-grade scale for its own proposed quarterly system, but that is not evidence that Wollo University uses the same scale. The grade-to-point mapping, pass/fail threshold, minimum/maximum mark, and rounding rule must be confirmed by the registrar or the course instructor.

## 8. Requirement Priorities and Traceability

The priorities below are proposed for planning. They do not change the requirement statements. "Must" items are essential to the core workflow; "Should" items improve administration and reporting but can be scheduled after the main workflow if time is limited.

| Priority | Requirement IDs | Reason |
|---|---|---|
| Must have | FR-01–FR-05 | Authentication and role-based access protect all system operations. |
| Must have | FR-07–FR-14 | Course offering and registration functions implement the registration part of the proposal. |
| Must have | FR-15–FR-27 | Grade entry, review, approval, publication, and student result viewing form the core result workflow. |
| Must have | FR-28–FR-31, FR-44–FR-45 | GPA/CGPA calculation is an explicit project objective and functionality; it depends on a configurable grading scale, credit limit, and CGPA policy. |
| Must have | FR-35–FR-40 | Re-evaluation request and review are listed in the proposal. |
| Should have | FR-32–FR-34 | Printable grade reports and transcripts are explicit outputs; they can follow core result processing. |
| Should have | FR-41–FR-43 | Department-level monitoring and traceability support oversight and accountability. |
| Should have | FR-46 | Configurable registration, grade-entry, and re-evaluation periods support the "period is open" preconditions; fixed periods can be used until the owner of these periods is confirmed. |

### 8.1 Traceability from proposal to requirements

| Proposal objective / functionality | Covered by requirements |
|---|---|
| Automate course registration | FR-07–FR-14 |
| Automate grade entry and submission | FR-15–FR-21 |
| Result approval and publication | FR-22–FR-27 |
| Semester GPA and CGPA computation | FR-28–FR-31 |
| Configurable grading scale, credit limit, and academic policies | FR-44–FR-46 |
| Grade report and transcript generation | FR-32–FR-34 |
| Re-evaluation request and review | FR-35–FR-40 |
| Role-based access | FR-01–FR-06 and FR-15, FR-27, FR-38 |
| Academic performance monitoring | FR-41 |
| Accuracy, validation, and consistent records | FR-18, FR-19, FR-42, BR-07–BR-16 |

## 9. Assumptions, Dependencies, and Open Decisions

### 9.1 Assumptions used in this specification

- The system is intended for a university department and uses the four actors listed in the group's proposal.
- Each student has a unique institutional identity and each course offering can be identified within an academic semester.
- Instructors are assigned to specific course offerings by an authorized academic administrator.
- The registrar is responsible for course offering management, grade review, approval, and official result publication.
- The department head is responsible for monitoring departmental performance and deciding re-evaluation requests, as stated in the proposal.
- The institution has an approved grading scale, credit policy, maximum credit load, and re-evaluation policy that can be supplied to the system.
- The initial implementation will be a Java application, developed in NetBeans and tested with JUnit 4, as stated in the group proposal.

### 9.2 Decisions that must be confirmed

| Open item | Question for the group / department | Why it matters |
|---|---|---|
| Maximum credit load | What is the maximum allowed credit load for each semester, and are exceptions permitted? | Required to implement FR-12, FR-45, and BR-07. |
| Grading scale | What mark ranges map to letter grades and grade points? | Required for FR-18, FR-28, FR-44, GPA/CGPA. |
| GPA/CGPA formula | What is the official formula, rounding precision, and repeat-course policy? | Required for FR-29, FR-30, and FR-45. |
| Assessment structure | Are instructors entering component marks (assignment, quiz, midterm, final) or a final course mark? What are the weights? | Defines the data captured in FR-17 and validation in FR-18. |
| Registration eligibility | Are prerequisites, year/semester restrictions, or course retake rules enforced? | Could add validation to UC-02. |
| Registration period | Who opens/closes registration and what are the exact dates? | Determines whether course registration is permitted; also decides who controls FR-46. |
| Grade correction | Can an instructor edit a submitted grade sheet, or must the registrar return it first? | Clarifies the grade-sheet state workflow. |
| Publication scope | Are results published per course, per semester, or both? | Determines publication workflow and visibility. |
| Re-evaluation period | How many days after publication may a student request re-evaluation? | Required to enforce eligibility in FR-35 and to configure FR-46. |
| Re-evaluation outcome | If a request is approved, who may change the grade and what additional approval is required? | The proposal assigns request approval to the department head but does not specify the grade-change workflow. |
| Configuration changes after publication | May the grading or credit configuration be changed after results are published, and how are existing results handled? | Affects UC-08 (A2), FR-44, FR-45, and BR-16. |
| Transcript authority | Is a student-generated transcript unofficial, while only registrar-generated copies are official? | Clarifies access and report labeling. |
| Data retention | How long must academic records and decision histories be retained? | Affects record management and audit requirements. |

### 9.3 Dependency

The functional requirements depend on receiving accurate academic data and official policy values from the responsible university office. The system can be modeled with configurable values before those values are confirmed, but implementation and test cases for numeric boundaries must use the approved policies.

## 10. Acceptance and Verification Guidance

A requirement is acceptable when the group can demonstrate its expected behavior through a use-case walkthrough, a test case, or a JUnit test for the relevant business logic. The following examples provide a starting point for test design.

| Requirement area | Example verification scenario | Expected result |
|---|---|---|
| Authentication / access | A student attempts to open a registrar-only grade approval function. | System denies access and does not expose registrar functions. |
| Credit-load validation | A student selects courses whose combined credits exceed the configured maximum. | System rejects the registration change and displays a clear validation message. |
| Duplicate registration | A student attempts to add the same course offering twice. | System prevents the duplicate registration. |
| Grade validation | An instructor enters a mark below the minimum or above the maximum configured mark. | System rejects or flags the invalid value and does not accept it as valid. |
| Grade submission | An instructor attempts to submit while a required student grade is missing. | System blocks submission and identifies missing entries. |
| Approval / publication | Registrar tries to publish a grade sheet that has not been approved. | System prevents publication. |
| Student result access | A student requests another student's published grade report. | System denies access. |
| GPA calculation | Use a test dataset with known course credits and approved grade points. | Calculated GPA matches the expected result under the approved university formula. |
| Re-evaluation | Student submits a request without a reason or for an ineligible result. | System rejects the incomplete/ineligible request. |
| Report generation | Generate a transcript for a student with multiple published semesters. | Report includes only eligible published results and correct GPA details. |
| Academic configuration | Registrar saves a grading scale whose mark ranges overlap or leave gaps. | System rejects the change, highlights the problem, and keeps the previous configuration. |

### 10.1 UML modeling

- **Use Case Diagram:** include the four actors and the major use cases represented by UC-01 through UC-08. Show role-specific associations clearly.
- **Activity Diagrams:** recommended candidates are Register for Courses, Enter and Submit Grades, Review/Approve/Publish Results, and Request Re-evaluation. These contain meaningful decisions and alternative flows.
- **Sequence Diagrams:** model interactions among the actor, user interface/boundary, controller/service, and data access/entity objects. These are design-level participants; the current document does not prescribe class names.
- **Class Diagram:** derive classes from the domain concepts in the requirements, such as `User`, `Student`, `Instructor`, `Registrar`, `DepartmentHead`, `Course`, `CourseOffering`, `Semester`, `Registration`, `Grade`, `GradeScale`, `ResultReport`, `Transcript`, and `ReEvaluationRequest`. Confirm the final classes as a group.

### 10.2 JUnit test planning

The purpose of Phase 5 is to demonstrate that the methods implemented by each group member during Phase 4 work correctly by writing and executing automated unit tests with JUnit 4. The tests must verify expected behavior for normal inputs and invalid or boundary conditions. Each member is responsible for testing the methods they personally implemented.

#### 10.2.1 JUnit setup in NetBeans

1. Select a class implemented by the group member in NetBeans.
2. Choose `Tools > Create/Update Tests` (`Ctrl+Shift+U`).
3. Select JUnit as the testing framework. NetBeans should generate the corresponding test class under Test Packages (the `/test` folder).
4. Use JUnit 4. If the package `org.junit` cannot be found, add JUnit 4.x and Hamcrest 1.x through `Project Properties > Libraries`.

The generated test class should correspond to the class being tested. Keep test code in the project's `/test` folder and keep production code in the appropriate source folder.

#### 10.2.2 Test coverage and required test methods

Each group member shall write at least three (3) test methods for the methods they implemented. For every tested method, include at least one normal case and at least one invalid or boundary case. The minimum of three test methods applies to each member; it is not a total of three tests for the entire group.

- **Normal case:** provide valid input and verify that the method returns or produces the expected result.
- **Invalid case:** provide input that violates a rule, such as an incorrect password, an invalid grade, or a registration request that exceeds the allowed credit load.
- **Boundary case:** test a value at or near a permitted limit, such as zero days late, the maximum credit load, or the minimum/maximum valid mark.

For this project, suitable test targets include credit-load validation, duplicate course registration prevention, grade-range validation, grade-sheet completeness, grade-point mapping, semester GPA and CGPA calculation, and re-evaluation eligibility. Select targets that match the actual methods implemented by each member; do not write tests for methods that do not exist in the implementation.

#### 10.2.3 Assertions and expected exceptions

Use JUnit assertions to compare actual behavior with the expected behavior. The course handout identifies `assertEquals`, `assertTrue`, `assertFalse`, and `assertNull` as suitable examples. Use `@Test(expected = ...)` when a method is expected to throw a specific exception for invalid input.

- `assertEquals`: verify that an actual value equals the expected value.
- `assertTrue` / `assertFalse`: verify that a condition is true or false.
- `assertNull`: verify that a result is null when null is the expected outcome.
- `@Test(expected = ...)`: verify that the method throws the expected exception.

#### 10.2.4 Test independence and setup

Tests must be independent. Each test should create the objects and test data it needs so that the result of one test does not depend on another test having run first. Use `@Before` for shared setup when appropriate. Avoid relying on test execution order or on data left behind by a previous test.

#### 10.2.5 Run tests, correct defects, and merge

1. Run the complete project test suite using `Run > Test Project` (`Alt+F6`).
2. If a test fails, inspect the failure and correct the production code when the implementation is wrong. Change the test only when the test itself contains an incorrect expectation or setup.
3. Run the tests again after fixing the defect. Continue until all tests pass.
4. Follow the Phase 4 Git workflow: create and use your own branch, commit test classes with clear messages (for example, `"Add tests for calculateGPA"`), and open a Pull Request.
5. The reviewer must run the tests before approving the Pull Request. A Pull Request with failing tests must not be merged.

The final test classes must be committed under the `/test` folder of the repository, and every test must pass on the main branch.

#### 10.2.6 Report deliverable

Create a short report named `Phase_5_Report.md` in the `docs` folder of the repository. The report must include all of the following evidence:

1. A screenshot of the NetBeans Test Results window showing that all tests pass.
2. One bug discovered by a test, including the failing test method, the error message or failure output, and the commit that fixed the bug. If no defect is found during testing, do not invent one; report honestly what was observed and confirm this with the instructor.
3. A table listing every group member and the test classes and test methods written by that member.

The test report, test classes, and passing test results together provide evidence that the implemented methods were verified and that the group followed the required testing and collaboration workflow.

## 11. References and Source Notes

The requirements in this document are primarily derived from the group's project proposal and the two accessible research papers supplied with the request. The project proposal controls the system scope, named actors, principal functionalities, and course deliverables.

1. Wollo University, Kombolcha Institute of Technology, Department of Software Engineering. *Software Engineering Tools and Practice (SEng5331) Project handout*. Six pages. Requirements-analysis phase specifies actors, user stories/use cases, one complete use-case diagram, and three to four activity and sequence diagram pairs.
2. Kalbande, R. M., Jadhav, A., Dhekane, S., and Patil, P. (2025). "Student Grading System." *International Journal of Creative Research Thoughts (IJCRT)*, Vol. 13, Issue 5, May 2025. Used for supporting context on authentication, student records, assessment marks, automatic grade calculation, MySQL-backed records, and reports.
3. Janakiraman, S., and Puttaraju, M. (2026). "Design and Development of a Web-Based Student Quarterly Grading Management System." *International Explore Journal of Computer Science and Applications*, Vol. 4, No. 2, March–April 2026, pp. 138–144. Used for supporting context on student/teacher/subject management, grade validation, centralized records, secure access, reports, and performance summaries.
