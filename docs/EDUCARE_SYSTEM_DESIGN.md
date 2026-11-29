# EduCare – System Analysis and Design Report

**Project:** EduCare: Student Academic Risk & Early Intervention Management System  
**Repository:** [Adi1ba/Edu](https://github.com/Adi1ba/Edu)  
**Document:** System Analysis and Design – Logical DFD, Use Case, Subsystems, UML and Deployment

---

## Project Scope and System Summary

EduCare is a role-based school web application for managing student profiles, attendance, attendance-based academic risk assessment, and early interventions. It helps school staff identify students who may need additional support and record follow-up actions.

### Main modules
1. Student Profile Management
2. Attendance Management
3. Risk Assessment
4. Intervention Management

### Supporting modules
- Authentication and account approval
- Role and access management
- Overview dashboard
- Reports and CSV export

**Out of scope:** Student marks/results, subject management, grade calculation, and a separate class-management module. Class/grade level, section, and academic year are profile attributes only.

### Attendance risk calculation
`Attendance Rate = (Present + Late) / (Present + Absent + Late) × 100`

Excused attendance is excluded from the denominator.

| Risk category | Attendance rate |
|---|---:|
| Low | 90% or above |
| Medium | 75% to below 90% |
| High | Below 75% |

The automatic scan stores risk-assessment records. Risk is an attendance-based support signal, not a diagnosis or guaranteed prediction. Staff should review the student's circumstances before deciding on an intervention.

### User roles and permissions

| Function | Admin | Teacher | Advisor | Student |
|---|---|---|---|---|
| Sign in / sign out | ✓ | ✓ | ✓ | ✓ |
| Self-registration | Signup flow | Signup flow | Signup flow | Signup flow |
| Approve/reject accounts and assign roles | ✓ | — | — | — |
| View student profiles | All | Assigned students | All | Own profile context |
| Add/edit/delete student profiles | ✓ | — | — | — |
| View attendance | All | Assigned students | All | Own only |
| Add/edit/delete attendance | ✓ | ✓ | — | — |
| View risk assessments | ✓ | Assigned students | ✓ | — |
| Create/edit/delete risk assessments | ✓ | — | ✓ | — |
| Run attendance risk scan | ✓ | — | ✓ | — |
| View interventions | ✓ | Assigned students | ✓ | — |
| Create/update interventions | ✓ | Assigned students | ✓ | — |
| Delete interventions | ✓ | — | ✓ | — |
| View reports / export CSV | ✓ | ✓ | ✓ | — |
| View Overview | ✓ | ✓ | ✓ | ✓ |

New self-registered accounts start as Student/Pending. Admin approves the account, may assign a staff role, and links student login profiles to the corresponding student record. Teacher access is restricted to assigned students. Students can view only their own attendance; risk and intervention records are not available to the Student role.

---

# 1. Data Flow Diagram (DFD)

## 1.1 Context Level Diagram (Logical View) – Level 0

The Context Level DFD represents EduCare as one process (0.0). It shows external actors and the information exchanged between each actor and the system. Supabase Auth and the database are shown as supporting external services.

```mermaid
flowchart LR
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]
  System((0.0\nEduCare System))
  Auth[(Supabase Auth)]
  DB[(EduCare Database)]

  Admin -->|Account decisions, student details, attendance and support updates| System
  System -->|Dashboard, student records, reports and account status| Admin

  Teacher -->|Attendance and intervention updates for assigned students| System
  System -->|Assigned student details, attendance, permitted risk data and reports| Teacher

  Advisor -->|Risk review, risk scan request and intervention plans| System
  System -->|Student, attendance, risk and intervention information| Advisor

  Student -->|Signup / login details and own attendance request| System
  System -->|Approval status, dashboard and own attendance| Student

  System <-->|Authentication request and session result| Auth
  System <-->|Read and write application records| DB
```

**Explanation:** Admin manages the school records and accounts. Teachers maintain attendance and interventions for assigned students. Advisors review risk and manage interventions. Students register, sign in, and view their own attendance. Authentication and stored records are handled through Supabase.

## 1.2 System Level Diagram (Logical View)

The System Level DFD decomposes the single EduCare process into the major processes that perform the system's main functions.

```mermaid
flowchart TB
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]
  Auth[(Supabase Auth)]
  P1((1.0 Account and\nAuthentication Management))
  P2((2.0 Student Profile\nManagement))
  P3((3.0 Attendance\nManagement))
  P4((4.0 Risk Assessment))
  P5((5.0 Intervention\nManagement))
  P6((6.0 Dashboard and\nReport Management))
  D1[(D1 Profiles)]
  D2[(D2 Students)]
  D3[(D3 Attendance)]
  D4[(D4 Risk Assessments)]
  D5[(D5 Interventions)]

  Admin -->|Login and account administration| P1
  Teacher -->|Login details| P1
  Advisor -->|Login details| P1
  Student -->|Signup and login details| P1
  P1 <-->|Identity and session| Auth
  P1 <-->|Role and approval status| D1

  Admin -->|Student profile data and changes| P2
  P2 <-->|Student and guardian records| D2
  P2 <-->|Student login link / teacher assignment| D1

  Admin -->|Attendance entries and corrections| P3
  Teacher -->|Assigned-student attendance entries| P3
  Student -->|Own attendance request| P3
  P3 <-->|Attendance records| D3
  P3 <-->|Student and assignment details| D2
  P3 -->|Own attendance information| Student

  Admin -->|Scan request and manual review| P4
  Advisor -->|Scan request and manual review| P4
  Teacher -->|View permitted risk data| P4
  P4 <-->|Attendance history| D3
  P4 <-->|Student records| D2
  P4 <-->|Risk records| D4
  P4 -->|Risk overview| Admin
  P4 -->|Risk overview| Advisor
  P4 -->|Permitted risk details| Teacher

  Admin -->|Create, update, delete support plan| P5
  Advisor -->|Create, update, delete support plan| P5
  Teacher -->|Create/update assigned-student plan| P5
  P5 <-->|Student and staff assignment| D2
  P5 <-->|Intervention plans, status and outcomes| D5

  Admin -->|Dashboard and report request| P6
  Teacher -->|Dashboard and report request| P6
  Advisor -->|Dashboard and report request| P6
  P6 <-->|Attendance data| D3
  P6 <-->|Risk data| D4
  P6 <-->|Intervention data| D5
  P6 -->|Summary and CSV report| Admin
  P6 -->|Summary and CSV report| Teacher
  P6 -->|Summary and CSV report| Advisor
```

**Explanation:** The six major processes cover account access, student records, attendance, risk assessment, intervention tracking, and reporting. Each process reads or writes the appropriate data store, subject to role and student-assignment permissions.

## 1.3 Level 1 DFD – Account and Authentication Management

This diagram expands Process 1.0 into account registration, authentication, approval, and role/profile loading.

```mermaid
flowchart LR
  User[User]
  Admin[Admin]
  P11((1.1 Collect Signup /\nLogin Information))
  P12((1.2 Authenticate User))
  P13((1.3 Check Approval\nStatus))
  P14((1.4 Load Role and\nWorkspace))
  Auth[(Supabase Auth)]
  D1[(Profiles DB)]
  User -->|Email, password, signup details| P11
  P11 -->|Credentials| P12
  P12 <-->|Sign-in / signup and session| Auth
  P12 -->|Authenticated identity| P13
  P13 <-->|Account status| D1
  P13 -->|Pending / rejected result| User
  P13 -->|Approved account| P14
  P14 <-->|Role and profile details| D1
  P14 -->|Role-based workspace| User
  Admin -->|Approve / reject / assign role| P13
  P13 -->|Account status and role update| D1
```

**Process description**
- **1.1 Collect Signup/Login Information:** User enters email and password, or provides signup details.
- **1.2 Authenticate User:** Supabase Auth validates credentials and returns an authenticated session.
- **1.3 Check Approval Status:** The system checks whether the profile is Pending, Approved, or Rejected. Admin can update account status.
- **1.4 Load Role and Workspace:** The system reads the user's role and displays the appropriate navigation and data access.

## 1.4 Level 1 DFD – Student Profile Management

```mermaid
flowchart LR
  Admin[Admin]
  P21((2.1 Collect Student\nInformation))
  P22((2.2 Validate Profile\nInformation))
  P23((2.3 Link Student Login\nand Assign Teacher))
  P24((2.4 Save / Update\nStudent Profile))
  D1[(Profiles DB)]
  D2[(Students DB)]
  Admin -->|Name, roll, class level, section, year, guardian details| P21
  P21 -->|Profile form data| P22
  P22 -->|Validated student details| P23
  P23 <-->|Student profile link and teacher account| D1
  P23 -->|Student details and assignment| P24
  P24 <-->|Create / read / update / delete student record| D2
  P24 -->|Saved profile confirmation| Admin
```

**Process description**
- **2.1 Collect Student Information:** Admin enters student identity, roll number, class/grade level, section, academic year, and guardian details.
- **2.2 Validate Profile Information:** The system checks required fields and data formats.
- **2.3 Link Student Login and Assign Teacher:** Admin may link a student's login profile and assign a teacher.
- **2.4 Save/Update Student Profile:** The system stores or updates the student record and confirms the operation.

## 1.5 Level 1 DFD – Attendance Management

```mermaid
flowchart LR
  Admin[Admin]
  Teacher[Teacher]
  Student[Student]
  P31((3.1 Select Student\nand Date))
  P32((3.2 Enter / Validate\nAttendance))
  P33((3.3 Save Attendance\nRecord))
  P34((3.4 Retrieve Attendance\nHistory))
  D2[(Students DB)]
  D3[(Attendance DB)]
  Admin -->|Student and date| P31
  Teacher -->|Assigned student and date| P31
  Student -->|Own attendance request| P34
  P31 <-->|Student and teacher assignment| D2
  P31 -->|Selected student/date| P32
  Admin -->|Present / Absent / Late / Excused and remarks| P32
  Teacher -->|Present / Absent / Late / Excused and remarks| P32
  P32 -->|Validated attendance entry| P33
  P33 <-->|Insert / update / delete attendance| D3
  P33 -->|Save result| Admin
  P33 -->|Save result| Teacher
  P34 <-->|Attendance history| D3
  P34 -->|Own attendance history| Student
```

**Process description**
- **3.1 Select Student and Date:** Staff selects a student and attendance date. Teacher access is limited to assigned students.
- **3.2 Enter/Validate Attendance:** Staff chooses Present, Absent, Late, or Excused and may add remarks.
- **3.3 Save Attendance Record:** The system stores the attendance record.
- **3.4 Retrieve Attendance History:** The system retrieves permitted attendance records. Students can retrieve only their own attendance.

## 1.6 Level 1 DFD – Risk Assessment

```mermaid
flowchart LR
  Admin[Admin]
  Advisor[Advisor]
  Teacher[Teacher]
  P41((4.1 Retrieve Student\nAttendance))
  P42((4.2 Calculate Attendance\nPercentage))
  P43((4.3 Classify Risk\nLevel))
  P44((4.4 Save / Review Risk\nAssessment))
  D2[(Students DB)]
  D3[(Attendance DB)]
  D4[(Risk Assessments DB)]
  Admin -->|Run scan / manual review| P41
  Advisor -->|Run scan / manual review| P41
  Teacher -->|View permitted risk data| P44
  P41 <-->|Student records| D2
  P41 <-->|Attendance history| D3
  P41 -->|Assessable attendance| P42
  P42 -->|Attendance percentage| P43
  P43 -->|Low / Medium / High and reason| P44
  P44 <-->|Create / read / update / delete assessment| D4
  P44 -->|Risk overview| Admin
  P44 -->|Risk overview| Advisor
  P44 -->|Permitted risk information| Teacher
```

**Process description**
- **4.1 Retrieve Student Attendance:** Load student and attendance records for the scan.
- **4.2 Calculate Attendance Percentage:** Calculate `(Present + Late) / (Present + Absent + Late) × 100`; exclude Excused days.
- **4.3 Classify Risk Level:** Low is at least 90%; Medium is at least 75% and below 90%; High is below 75%.
- **4.4 Save/Review Risk Assessment:** Store the assessment with reason and review dates. Admin and Advisor can manage assessments; Teacher can view permitted records only.

## 1.7 Level 1 DFD – Intervention Management

```mermaid
flowchart LR
  Admin[Admin]
  Advisor[Advisor]
  Teacher[Assigned Teacher]
  P51((5.1 Identify Student\nSupport Need))
  P52((5.2 Create Action\nPlan))
  P53((5.3 Assign Staff and\nSet Dates))
  P54((5.4 Track Status and\nRecord Outcome))
  D2[(Students / Profiles DB)]
  D5[(Interventions DB)]
  Admin -->|Student support request| P51
  Advisor -->|Student support request| P51
  Teacher -->|Assigned student support request| P51
  P51 <-->|Student and staff information| D2
  P51 -->|Support need| P52
  P52 -->|Title, description and action plan| P53
  P53 <-->|Assigned staff and dates| D2
  P53 -->|Intervention details| P54
  P54 <-->|Create / update / delete permitted intervention| D5
  P54 -->|Plan and progress| Admin
  P54 -->|Plan and progress| Advisor
  P54 -->|Assigned-student plan and progress| Teacher
```

**Process description**
- **5.1 Identify Student Support Need:** Staff selects the student and records the support concern.
- **5.2 Create Action Plan:** Staff enters the intervention title, description, and action plan.
- **5.3 Assign Staff and Set Dates:** The intervention is assigned to a staff member with start and due dates.
- **5.4 Track Status and Record Outcome:** Staff updates Planned, In Progress, Completed, or Cancelled status and records the outcome. Teacher can create/update plans for assigned students but cannot delete them.

## 1.8 Level 1 DFD – Dashboard and Reporting

```mermaid
flowchart LR
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  P61((6.1 Receive Dashboard /\nReport Request))
  P62((6.2 Retrieve Permitted\nRecords))
  P63((6.3 Calculate Summary\nStatistics))
  P64((6.4 Display Report /\nExport CSV))
  D3[(Attendance DB)]
  D4[(Risk Assessments DB)]
  D5[(Interventions DB)]
  Admin -->|Dashboard / report request| P61
  Teacher -->|Dashboard / report request| P61
  Advisor -->|Dashboard / report request| P61
  P61 -->|Role and report filters| P62
  P62 <-->|Attendance data| D3
  P62 <-->|Risk data| D4
  P62 <-->|Intervention data| D5
  P62 -->|Permitted records| P63
  P63 -->|Counts and summary rows| P64
  P64 -->|Dashboard and CSV report| Admin
  P64 -->|Dashboard and CSV report| Teacher
  P64 -->|Dashboard and CSV report| Advisor
```

**Process description**
- **6.1 Receive Dashboard/Report Request:** Admin, Teacher, or Advisor opens Overview or Reports.
- **6.2 Retrieve Permitted Records:** The system loads records allowed for the signed-in role.
- **6.3 Calculate Summary Statistics:** Attendance, risk, and intervention summaries are calculated.
- **6.4 Display Report/Export CSV:** The application displays the summary and allows CSV export.

---

# 2. Use Case Diagrams

## 2.1 Context Level Use Case Diagram

The Context Level Use Case Diagram shows EduCare as one system and identifies the four main actors. External backend services are not shown as human actors.

```mermaid
flowchart LR
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]
  subgraph EduCare["EduCare – Student Academic Risk and Early Intervention System"]
    Main((EduCare System))
  end
  Admin --- Main
  Teacher --- Main
  Advisor --- Main
  Student --- Main
```

## 2.2 System Level Use Case Diagram

```mermaid
flowchart LR
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]
  subgraph System["EduCare System"]
    UC1([Sign in / Sign out])
    UC2([Register Account])
    UC3([View Overview Dashboard])
    UC4([Manage Student Profiles])
    UC5([Manage Attendance])
    UC6([View Risk Assessments])
    UC7([Manage Risk Assessments])
    UC8([Run Attendance Risk Scan])
    UC9([Manage Interventions])
    UC10([View Reports])
    UC11([Export CSV])
    UC12([Approve / Reject Accounts])
    UC13([Assign User Roles])
    UC14([View Own Attendance])
  end
  Admin --> UC1
  Teacher --> UC1
  Advisor --> UC1
  Student --> UC1
  Student --> UC2
  Admin --> UC3
  Teacher --> UC3
  Advisor --> UC3
  Student --> UC3
  Admin --> UC4
  Admin --> UC5
  Teacher --> UC5
  Admin --> UC6
  Teacher --> UC6
  Advisor --> UC6
  Admin --> UC7
  Advisor --> UC7
  Admin --> UC8
  Advisor --> UC8
  Admin --> UC9
  Teacher --> UC9
  Advisor --> UC9
  Admin --> UC10
  Teacher --> UC10
  Advisor --> UC10
  Admin --> UC11
  Teacher --> UC11
  Advisor --> UC11
  Admin --> UC12
  Admin --> UC13
  Student --> UC14
```

## 2.3 System Level Use Case Diagram – Subsystem View

This is the detailed system-level view. It groups related use cases into subsystem boundaries, similar to the reference report.

```mermaid
flowchart TB
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]
  subgraph Account["1. Account and Authentication"]
    A1([Sign in / Sign out])
    A2([Student self-registration])
    A3([Approve / reject account])
    A4([Assign role])
  end
  subgraph Profile["2. Student Profile Management"]
    S1([View student profile])
    S2([Add / edit / delete student])
    S3([Link student login / assign teacher])
  end
  subgraph Attendance["3. Attendance Management"]
    AT1([View attendance])
    AT2([Record / edit / delete attendance])
    AT3([View own attendance])
  end
  subgraph Risk["4. Risk Assessment"]
    R1([View risk assessment])
    R2([Create / edit / delete risk])
    R3([Run attendance risk scan])
  end
  subgraph Intervention["5. Intervention Management"]
    I1([View intervention])
    I2([Create / update intervention])
    I3([Delete intervention])
    I4([Track status and outcome])
  end
  subgraph Reports["6. Dashboard and Reporting"]
    D1([View Overview])
    D2([View reports])
    D3([Export CSV])
  end
  Admin --> A1
  Teacher --> A1
  Advisor --> A1
  Student --> A1
  Student --> A2
  Admin --> A3
  Admin --> A4
  Admin --> S1
  Teacher --> S1
  Advisor --> S1
  Admin --> S2
  Admin --> S3
  Admin --> AT1
  Teacher --> AT1
  Advisor --> AT1
  Student --> AT3
  Admin --> AT2
  Teacher --> AT2
  Admin --> R1
  Teacher --> R1
  Advisor --> R1
  Admin --> R2
  Advisor --> R2
  Admin --> R3
  Advisor --> R3
  Admin --> I1
  Teacher --> I1
  Advisor --> I1
  Admin --> I2
  Teacher --> I2
  Advisor --> I2
  Admin --> I3
  Advisor --> I3
  Admin --> I4
  Teacher --> I4
  Advisor --> I4
  Admin --> D1
  Teacher --> D1
  Advisor --> D1
  Student --> D1
  Admin --> D2
  Teacher --> D2
  Advisor --> D2
  Admin --> D3
  Teacher --> D3
  Advisor --> D3
```

## 2.4 Subsystem Breakdown

```mermaid
flowchart TB
  Root[EduCare System]
  Root --> A[1. Account and Authentication]
  Root --> B[2. Student Profile Management]
  Root --> C[3. Attendance Management]
  Root --> D[4. Risk Assessment]
  Root --> E[5. Intervention Management]
  Root --> F[6. Dashboard and Reporting]
  Root --> G[7. Database and Security]
  A --> A1[Sign in / Sign out]
  A --> A2[Student signup]
  A --> A3[Account approval]
  A --> A4[Role assignment]
  B --> B1[Student identity and guardian details]
  B --> B2[Student login linking]
  B --> B3[Teacher assignment]
  C --> C1[Record attendance]
  C --> C2[Edit / delete attendance]
  C --> C3[Attendance history]
  D --> D1[Attendance percentage]
  D --> D2[Risk classification]
  D --> D3[Manual review and review dates]
  E --> E1[Support need and action plan]
  E --> E2[Staff assignment]
  E --> E3[Status and due dates]
  E --> E4[Outcome tracking]
  F --> F1[Overview summaries]
  F --> F2[Attendance / risk / intervention reports]
  F --> F3[CSV export]
  G --> G1[Supabase Auth]
  G --> G2[PostgreSQL database]
  G --> G3[Row Level Security]
```

---

# 3. Use Case Descriptions

Use case descriptions follow the reference report's structure: use case name, actors, description, precondition, typical course, alternative course, and conclusion.

## UC-01: Student Self-Registration

| Field | Description |
|---|---|
| Actors | Student, Supabase Auth |
| Description | A new user creates an EduCare account through the signup form. The account is created with Student role and Pending approval status. |
| Precondition | User has a valid email address and can access the signup page. |
| Typical course | 1. User opens Sign Up. 2. User enters full name, email, and password. 3. System validates required fields. 4. Supabase Auth creates the account. 5. Profile is created as Student/Pending. 6. System displays the waiting-for-approval message. |
| Alternative course | Invalid input: system displays validation error. Existing email: signup fails and user is asked to use the correct account or sign in. |
| Conclusion | A pending student account is created and awaits Admin approval. |

## UC-02: Approve Account and Assign Role

| Field | Description |
|---|---|
| Actors | Admin |
| Description | Admin reviews new accounts and approves/rejects them or changes a profile role. |
| Precondition | Admin is signed in with an approved Admin account. |
| Typical course | 1. Admin opens Accounts. 2. System displays user accounts and current statuses. 3. Admin selects an account. 4. Admin selects Approved or Rejected and/or assigns the appropriate role. 5. System saves the profile changes. 6. User signs in again and receives access according to the approved role. |
| Alternative course | If the update fails or the Admin lacks permission, the system displays an error and leaves the existing account state unchanged. |
| Conclusion | Account status and role are updated. |

## UC-03: Manage Student Profile

| Field | Description |
|---|---|
| Actors | Admin |
| Description | Admin maintains student identity and guardian information. |
| Precondition | Admin is signed in and has permission to manage student records. |
| Typical course | 1. Admin opens Students. 2. Admin selects Add New or an existing student. 3. Admin enters/edits name, roll number, class level, section, academic year, guardian details, student profile link, and assigned teacher. 4. System validates required fields. 5. System saves the student record. 6. System refreshes the student list. |
| Alternative course | Missing or invalid fields: system shows validation feedback. Duplicate or database constraint error: system reports that the record could not be saved. |
| Conclusion | Student profile is created or updated. Admin may also delete a student record where permitted. |

## UC-04: Record Attendance

| Field | Description |
|---|---|
| Actors | Admin, Teacher |
| Description | Staff records attendance for a student on a selected date. |
| Precondition | Staff is signed in. Teacher must be assigned to the selected student. |
| Typical course | 1. Staff opens Attendance. 2. Staff selects a student and date. 3. Staff chooses Present, Absent, Late, or Excused. 4. Staff optionally enters remarks. 5. System checks access permission and validates the entry. 6. System saves the attendance record. 7. System displays the updated attendance list. |
| Alternative course | Teacher selects an unassigned student: access is denied. Invalid or duplicate data: system displays an error. |
| Conclusion | Attendance is stored and available for permitted attendance history and risk calculation. |

## UC-05: View Own Attendance

| Field | Description |
|---|---|
| Actors | Student |
| Description | A student views their own attendance history. |
| Precondition | Student has an approved account linked to a student profile and is signed in. |
| Typical course | 1. Student opens Attendance. 2. System identifies the linked student record. 3. System retrieves only that student's attendance. 4. System displays the attendance history. |
| Alternative course | If the student profile is not linked or no attendance exists, the system displays an appropriate empty/information message. |
| Conclusion | Student views their own attendance without access to other students' records. |

## UC-06: Run Attendance Risk Scan

| Field | Description |
|---|---|
| Actors | Admin, Advisor |
| Description | The system calculates attendance percentages and stores risk-assessment records for students with assessable attendance. |
| Precondition | Admin or Advisor is signed in and attendance records are available. |
| Typical course | 1. Staff opens Risk Assessment. 2. Staff selects Run Attendance Risk Scan. 3. System retrieves student attendance. 4. System excludes Excused days. 5. System calculates (Present + Late) / (Present + Absent + Late) × 100. 6. System classifies Low/Medium/High. 7. System stores risk level, reason, and review dates. 8. System refreshes the risk list. |
| Alternative course | No assessable attendance: no risk assessment is created for that student. Database permission or insert failure: system reports the error. |
| Conclusion | Attendance-based risk assessments are stored for staff review. |

## UC-07: Review Risk Assessment

| Field | Description |
|---|---|
| Actors | Admin, Advisor; Teacher can view permitted records |
| Description | Authorized staff reviews risk level, reason, and review dates and updates the assessment where permitted. |
| Precondition | Staff is signed in and the student risk record exists. |
| Typical course | 1. Staff opens Risk Assessment. 2. System displays permitted records. 3. Admin/Advisor selects a record. 4. Authorized staff updates risk level, reason, review date, or next review date. 5. System validates and saves changes. |
| Alternative course | Teacher attempts to edit: system denies the operation. Invalid dates or save failure: system displays an error. |
| Conclusion | Risk assessment remains available for follow-up by authorized staff. |

## UC-08: Create and Track Intervention

| Field | Description |
|---|---|
| Actors | Admin, Advisor, assigned Teacher |
| Description | Staff creates a support plan for a student and tracks its progress and outcome. |
| Precondition | Staff is signed in. Teacher must be assigned to the selected student. |
| Typical course | 1. Staff opens Interventions. 2. Staff selects Add New. 3. Staff selects a student and enters title, description, action plan, assignee, start date, due date, and status. 4. System checks role and student assignment. 5. System saves the intervention. 6. Staff later updates status and outcome. 7. System stores the changes and refreshes the list. |
| Alternative course | Teacher attempts to delete or manage an unassigned student's intervention: operation is denied. Invalid fields or database failure: system displays an error. |
| Conclusion | Intervention plan and progress are recorded. Admin/Advisor can delete; Teacher can create/update assigned-student plans only. |

## UC-09: View Reports and Export CSV

| Field | Description |
|---|---|
| Actors | Admin, Teacher, Advisor |
| Description | Staff reviews attendance, risk, and intervention summaries and exports report rows as CSV. |
| Precondition | Staff is signed in with an allowed role. |
| Typical course | 1. Staff opens Reports. 2. System retrieves role-permitted attendance, risk, and intervention data. 3. System calculates summary values. 4. System displays report information. 5. Staff selects CSV export. 6. System prepares and downloads the CSV file. |
| Alternative course | No records: system displays an empty state. Export or data retrieval failure: system displays an error. |
| Conclusion | Staff reviews or exports the available report data. |

---

# 4. UML Class Diagram

The class diagram models the core records used by EduCare. It excludes legacy/unused academic marks and subject entities.

```mermaid
classDiagram
  class Profile {
    +UUID id
    +string email
    +string full_name
    +Role role
    +AccountStatus account_status
    +datetime created_at
  }
  class Student {
    +UUID id
    +UUID profile_id
    +string full_name
    +string roll_number
    +string class_level
    +string section
    +string academic_year
    +string guardian_name
    +string guardian_phone
    +UUID assigned_teacher_id
  }
  class Attendance {
    +UUID id
    +UUID student_id
    +date attendance_date
    +AttendanceStatus status
    +UUID marked_by
    +string remarks
    +datetime created_at
  }
  class RiskAssessment {
    +UUID id
    +UUID student_id
    +RiskLevel risk_level
    +string reason
    +UUID reviewed_by
    +date review_date
    +date next_review_date
    +datetime created_at
  }
  class Intervention {
    +UUID id
    +UUID student_id
    +string title
    +string description
    +string action_plan
    +UUID assigned_to
    +InterventionStatus status
    +date start_date
    +date due_date
    +string outcome
    +UUID created_by
    +datetime created_at
  }
  class Role {
    <<enumeration>>
    admin
    teacher
    advisor
    student
  }
  class AccountStatus {
    <<enumeration>>
    Pending
    Approved
    Rejected
  }
  class AttendanceStatus {
    <<enumeration>>
    Present
    Absent
    Late
    Excused
  }
  class RiskLevel {
    <<enumeration>>
    Low
    Medium
    High
  }
  class InterventionStatus {
    <<enumeration>>
    Planned
    InProgress
    Completed
    Cancelled
  }
  Profile "0..1" --> "0..1" Student : student login link
  Profile "1" --> "0..*" Student : assigned teacher
  Student "1" --> "0..*" Attendance : attendance records
  Student "1" --> "0..*" RiskAssessment : risk assessments
  Student "1" --> "0..*" Intervention : intervention plans
  Profile "0..1" --> "0..*" Attendance : marked by
  Profile "0..1" --> "0..*" RiskAssessment : reviewed by
  Profile "0..1" --> "0..*" Intervention : assigned to
  Profile "0..1" --> "0..*" Intervention : created by
  Profile --> Role
  Profile --> AccountStatus
  Attendance --> AttendanceStatus
  RiskAssessment --> RiskLevel
  Intervention --> InterventionStatus
```

**Relationship explanation**
- A Student may be linked to one Profile for student login.
- A Teacher Profile may be assigned to multiple Student records.
- One Student can have multiple Attendance, RiskAssessment, and Intervention records.
- Staff Profile references identify who marked attendance, reviewed risk, created an intervention, or was assigned to deliver it.

---

# 5. Sequence Diagrams

Sequence diagrams show how actors, the React UI, Supabase Auth, and the database interact in chronological order.

## 5.1 Student Signup and Admin Approval

```mermaid
sequenceDiagram
  actor Student
  participant UI as EduCare React UI
  participant Auth as Supabase Auth
  participant DB as Supabase PostgreSQL
  actor Admin

  Student->>UI: Open Sign Up
  Student->>UI: Enter name, email and password
  UI->>UI: Validate form fields
  UI->>Auth: Create authentication account
  Auth-->>UI: Return user identity
  UI->>DB: Create/read profile through signup workflow
  DB-->>UI: Profile role=Student, status=Pending
  UI-->>Student: Show waiting for approval
  Admin->>UI: Open Accounts
  UI->>DB: Load account list
  DB-->>UI: Return account records
  Admin->>UI: Approve account / assign role
  UI->>DB: Update account status and role
  DB-->>UI: Save result
  UI-->>Admin: Show updated account
  Student->>UI: Sign in again
  UI->>Auth: Authenticate credentials
  Auth-->>UI: Authenticated session
  UI->>DB: Read profile and approval status
  DB-->>UI: Approved role and profile
  UI-->>Student: Open permitted workspace
```

## 5.2 Attendance Recording

```mermaid
sequenceDiagram
  actor Staff as Admin / Teacher
  participant UI as EduCare React UI
  participant DB as Supabase PostgreSQL

  Staff->>UI: Open Attendance
  UI->>DB: Load permitted students and attendance
  DB-->>UI: Return accessible records
  Staff->>UI: Select student, date and status
  Staff->>UI: Submit attendance
  UI->>DB: Insert or update attendance record
  DB->>DB: Check role and student assignment policies
  alt Authorized
    DB-->>UI: Attendance saved
    UI-->>Staff: Refresh attendance list
  else Not authorized
    DB-->>UI: Permission / validation error
    UI-->>Staff: Display error
  end
```

## 5.3 Automatic Attendance Risk Scan

```mermaid
sequenceDiagram
  actor Staff as Admin / Advisor
  participant UI as EduCare React UI
  participant DB as Supabase PostgreSQL

  Staff->>UI: Open Risk Assessment
  UI->>DB: Load students and attendance records
  DB-->>UI: Return permitted records
  Staff->>UI: Click Run attendance risk scan
  UI->>UI: Exclude Excused attendance
  UI->>UI: Calculate attendance percentage
  UI->>UI: Assign Low / Medium / High risk
  UI->>DB: Insert risk assessment records
  DB->>DB: Apply role-based RLS policies
  alt Insert allowed
    DB-->>UI: Saved risk assessments
    UI-->>Staff: Refresh risk list and show result
  else Insert rejected
    DB-->>UI: Permission or database error
    UI-->>Staff: Display error
  end
```

## 5.4 Intervention Creation and Follow-up

```mermaid
sequenceDiagram
  actor Staff as Admin / Advisor / Assigned Teacher
  participant UI as EduCare React UI
  participant DB as Supabase PostgreSQL

  Staff->>UI: Open Interventions
  UI->>DB: Load permitted students and interventions
  DB-->>UI: Return accessible records
  Staff->>UI: Select Add New
  UI-->>Staff: Display intervention form
  Staff->>UI: Enter student, plan, assignee and dates
  UI->>DB: Insert intervention record
  DB->>DB: Check role and student assignment
  alt Authorized
    DB-->>UI: Intervention saved
    UI-->>Staff: Refresh intervention list
    Staff->>UI: Update status and outcome later
    UI->>DB: Update intervention
    DB-->>UI: Updated intervention
    UI-->>Staff: Show latest progress
  else Not authorized
    DB-->>UI: Permission error
    UI-->>Staff: Display error
  end
```

## 5.5 Reports and CSV Export

```mermaid
sequenceDiagram
  actor Staff as Admin / Teacher / Advisor
  participant UI as EduCare React UI
  participant DB as Supabase PostgreSQL

  Staff->>UI: Open Reports
  UI->>DB: Request attendance, risk and intervention records
  DB->>DB: Apply role-based data access
  DB-->>UI: Return permitted records
  UI->>UI: Calculate dashboard and report summaries
  UI-->>Staff: Display report tables and summaries
  Staff->>UI: Select Export CSV
  UI->>UI: Convert report rows into CSV
  UI-->>Staff: Download CSV file
```

---

# 6. CRUD Matrix

The CRUD matrix shows which operations each main process performs on the core data entities.

| Process / Module | Profiles | Students | Attendance | Risk Assessments | Interventions |
|---|---|---|---|---|---|
| Account and Authentication | C/R/U | — | — | — | — |
| Student Profile Management | R/U | C/R/U/D | — | — | — |
| Attendance Management | R | R | C/R/U/D | — | — |
| Risk Assessment | R | R | R | C/R/U/D | — |
| Intervention Management | R | R | — | R | C/R/U/D |
| Dashboard and Reports | R | R | R | R | R |

**CRUD legend:** C = Create, R = Read, U = Update, D = Delete. Operations are subject to role permissions and Supabase Row Level Security. For example, Teacher cannot update Risk Assessments or delete Interventions, even though those operations exist for authorized roles.

---

# 7. Deployment Diagram

The deployment view represents the current hosting architecture: users access the React/Vite frontend hosted on Vercel, while authentication and application data are provided by Supabase Cloud.

```mermaid
flowchart TB
  subgraph Client["Client Device"]
    Browser["Web Browser\nEduCare React UI"]
  end
  subgraph Hosting["Vercel Frontend Hosting"]
    Domain["Production Domain\nwww.educare.com / configured domain"]
    Build["Vite Production Build\nHTML, CSS, JavaScript"]
    Domain --> Build
  end
  subgraph Cloud["Supabase Cloud Project"]
    Auth["Supabase Auth\nSignup, login and sessions"]
    API["Supabase API"]
    RLS["Row Level Security\nRole and student assignment rules"]
    DB[("PostgreSQL Database\nprofiles, students, attendance,\nrisk assessments, interventions")]
    API --> RLS
    RLS --> DB
    Auth --> API
  end
  Browser -->|HTTPS website request| Domain
  Build -->|Serve frontend assets| Browser
  Browser -->|HTTPS authentication| Auth
  Browser -->|HTTPS data requests| API
```

| Node / Component | Responsibility |
|---|---|
| User device / Browser | Runs the React application and displays the EduCare interface |
| Vercel | Hosts the built frontend assets |
| Production domain | Public address configured for the Vercel deployment |
| Supabase Auth | Authenticates users and manages sessions |
| Supabase API | Provides frontend access to backend data services |
| PostgreSQL | Stores profiles, students, attendance, risk assessments, and interventions |
| Row Level Security | Enforces role and student-level data access |

**Deployment configuration:** Vercel must contain `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` for the relevant deployment environment. Local `.env` values are not automatically transferred to Vercel. Never expose a Supabase service-role key in frontend environment variables.

---

# 8. Design Notes and Assumptions

1. The diagrams are tailored to the current EduCare scope and role permissions, not copied from the carpooling example.
2. Level 0 shows EduCare as one process; the System Level DFD decomposes it into major processes; each Level 1 DFD expands one major process into smaller steps and data stores.
3. The database names in DFDs are logical data stores. Actual Supabase table and column names should be checked against the applied migrations.
4. Teacher access is restricted to assigned students. Student access is restricted to their own attendance.
5. Risk assessment uses attendance only. It is not a diagnosis and does not use marks or subject results.
6. The current app uses a shared Overview page with role-conditioned navigation and data visibility; it does not have four completely separate dashboard applications.
7. Some older migration files may contain legacy tables not used by the current user-facing application. They are intentionally excluded from these diagrams.
8. Mermaid flowcharts are used for DFD and use-case-style visualizations so GitHub can render them in Markdown. The class and sequence diagrams use Mermaid's native UML diagram syntax.

## How to View the Diagrams

Open this Markdown file on GitHub. Mermaid code blocks are rendered as diagrams automatically. To export a diagram, copy its Mermaid block into [Mermaid Live Editor](https://mermaid.live/) and export it as SVG, PNG, or PDF.
