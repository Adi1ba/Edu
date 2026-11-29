# EduCare – System Design, DFD and UML Diagrams

**Project:** EduCare: Student Academic Risk & Early Intervention Management System  
**Repository:** [Adi1ba/Edu](https://github.com/Adi1ba/Edu)  
**Scope:** Student profiles, attendance, attendance-based risk assessment, and interventions. Student marks, subject management, and class-management workflows are outside the current application scope.

> These are logical/design diagrams aligned with the current EduCare React application and Supabase-backed workflow. They describe the intended/current application behavior; verify any implementation detail against the deployed database before using this as a formal as-built specification.

## 1. System overview

EduCare is a role-based school web application. It stores student profiles and attendance, classifies attendance-related risk using predefined rules, and supports staff in planning and tracking interventions.

### Core features
- **Student Profiles:** Admin creates, views, edits, and deletes student profiles. Profiles include student identity, roll number, class/grade level, section, academic year, guardian details, student login link, and assigned teacher.
- **Attendance:** Admin and Teacher record and maintain attendance using Present, Absent, Late, and Excused statuses.
- **Risk Assessment:** Admin and Advisor can create/manage risk assessments and run an automatic attendance risk scan. Teachers can view permitted risk information but cannot edit assessments.
- **Interventions:** Admin and Advisor can fully manage intervention records. Teachers can create/update interventions for students assigned to them, but cannot delete them.
- **Supporting features:** authentication, account approval and role assignment, dashboard/overview, search, reports, and CSV export.

### Attendance risk rule

Attendance rate:

`(Present + Late) / (Present + Absent + Late) × 100`

Excused attendance is excluded from the denominator.

| Risk level | Attendance rate |
|---|---:|
| Low | ≥ 90% |
| Medium | ≥ 75% and < 90% |
| High | < 75% |

The automatic scan stores risk-assessment records. Risk is a staff-support signal, not a diagnosis. Staff should review context before deciding on support.

## 2. Actors and role permissions

| Capability | Admin | Teacher | Advisor | Student |
|---|---|---|---|---|
| Sign in / sign out | ✓ | ✓ | ✓ | ✓ |
| Student self-signup | ✓* | ✓* | ✓* | ✓* |
| Approve/reject accounts; change roles | ✓ | — | — | — |
| View student profiles | All | Assigned students | All | Own context |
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

*Signup creates a Student account in Pending status. Admin approval is required; Admin also links the student login profile to the corresponding student record. Teacher access is restricted to assigned students. Students can view only their own attendance and do not have access to risk or intervention records.

## 3. System Level Diagram (Logical View)

```mermaid
flowchart TB
  subgraph Actors["Actors"]
    Admin[Admin]
    Teacher[Teacher]
    Advisor[Advisor]
    Student[Student]
  end

  subgraph Frontend["Presentation and Application Layer - React"]
    AuthUI[Login / Signup and Role-aware Navigation]
    Overview[Overview Dashboard]
    Profiles[Student Profiles]
    Attendance[Attendance Management]
    Risk[Risk Assessment]
    Interventions[Intervention Management]
    Reports[Reports and CSV Export]
    Accounts[Account Approval and Role Management]
  end

  subgraph Backend["Backend Services - Supabase"]
    SupaAuth[Supabase Authentication]
    RLS[Authorization and Row Level Security]
    DB[(PostgreSQL Database)]
  end

  Admin --> AuthUI
  Teacher --> AuthUI
  Advisor --> AuthUI
  Student --> AuthUI
  AuthUI <--> SupaAuth
  AuthUI --> Overview
  Overview --> Profiles
  Overview --> Attendance
  Overview --> Risk
  Overview --> Interventions
  Profiles --> RLS
  Attendance --> RLS
  Risk --> RLS
  Interventions --> RLS
  Reports --> RLS
  Accounts --> RLS
  RLS <--> DB
```

**Logical layers:** React provides the user interface and workflows; Supabase Auth manages identity and sessions; role checks and RLS enforce access; PostgreSQL stores application records.

## 4. Data Flow Diagram – Context Diagram (Level 0)

EduCare is represented as one process. External actors exchange information with the system and the system uses Supabase services.

```mermaid
flowchart LR
  A[Admin]
  T[Teacher]
  V[Advisor]
  S[Student]
  E((0. EduCare System))
  AUTH[(Supabase Auth)]
  DB[(EduCare Database)]

  A -->|Student details, attendance, risk and intervention changes, account decisions| E
  E -->|Dashboard, records, reports, account status| A
  T -->|Attendance and assigned-student intervention updates| E
  E -->|Assigned student information, permitted risk data, reports| T
  V -->|Risk reviews, risk scan request, intervention plans| E
  E -->|Student, attendance, risk and intervention information| V
  S -->|Signup and login details; own attendance request| E
  E -->|Approval status, dashboard, own attendance| S
  E <-->|Authentication and session validation| AUTH
  E <-->|Read and write application records| DB
```

## 5. Data Flow Diagram – Level 1

The Level 1 DFD decomposes the main system process into six processes and data stores.

```mermaid
flowchart TB
  A[Admin]
  T[Teacher]
  V[Advisor]
  S[Student]

  P1((1.0 Authenticate and Authorize))
  P2((2.0 Manage Student Profiles))
  P3((3.0 Manage Attendance))
  P4((4.0 Assess Academic Risk))
  P5((5.0 Manage Interventions))
  P6((6.0 Dashboard and Reports))

  D1[(D1 Profiles)]
  D2[(D2 Students)]
  D3[(D3 Attendance)]
  D4[(D4 Risk Assessments)]
  D5[(D5 Interventions)]
  AU[(Supabase Auth)]

  A -->|Credentials / account actions| P1
  T -->|Credentials| P1
  V -->|Credentials| P1
  S -->|Credentials / signup details| P1
  P1 <-->|Identity and session| AU
  P1 <-->|Role and account status| D1

  A -->|Create / edit / delete student| P2
  P2 <-->|Student and guardian details| D2
  P2 <-->|Student login link / teacher assignment| D1

  A -->|Attendance entry / correction| P3
  T -->|Attendance entry / correction for assigned students| P3
  S -->|Request own attendance| P3
  P3 <-->|Attendance records| D3
  P3 <-->|Student and teacher assignment data| D2
  P3 -->|Own attendance result| S

  A -->|Run scan / manual risk updates| P4
  V -->|Run scan / manual risk updates| P4
  T -->|View permitted risk data| P4
  P4 <-->|Attendance history| D3
  P4 <-->|Student details| D2
  P4 <-->|Risk assessment records| D4
  P4 -->|Risk overview| A
  P4 -->|Risk overview| V
  P4 -->|Permitted risk information| T

  A -->|Create / update / delete intervention| P5
  V -->|Create / update / delete intervention| P5
  T -->|Create / update assigned-student intervention| P5
  P5 <-->|Student and staff assignment| D2
  P5 <-->|Intervention plan, status and outcome| D5

  A -->|Dashboard / report request| P6
  T -->|Dashboard / report request| P6
  V -->|Dashboard / report request| P6
  P6 <-->|Attendance data| D3
  P6 <-->|Risk data| D4
  P6 <-->|Intervention data| D5
  P6 -->|Summary and CSV report| A
  P6 -->|Summary and CSV report| T
  P6 -->|Summary and CSV report| V
```

### Level 1 process descriptions

| Process | Input | Processing | Output |
|---|---|---|---|
| 1.0 Authenticate and Authorize | Credentials and signup data | Authenticate; read role and account status | Session or approval/access result |
| 2.0 Manage Student Profiles | Student and guardian details | Validate and maintain student profile and account/teacher links | Student profile |
| 3.0 Manage Attendance | Student, date, status, remarks | Check permissions and save attendance | Attendance record/history |
| 4.0 Assess Academic Risk | Attendance history and review details | Exclude Excused days, calculate rate, assign risk band, save assessment | Low/Medium/High assessment |
| 5.0 Manage Interventions | Student, plan, assignee, dates, status, outcome | Create/update and track support plan | Intervention record |
| 6.0 Dashboard and Reports | Attendance, risk, intervention records | Aggregate role-permitted records and prepare CSV | Dashboard summaries and reports |

## 6. System Level Use Case Diagram

This diagram gives the main system functions from each actor's perspective.

```mermaid
flowchart LR
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]

  subgraph System["EduCare System"]
    UC1([Sign in / Sign out])
    UC2([Register Account])
    UC3([View Overview])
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

*Mermaid flowchart notation is used to represent actors and use cases; a dedicated UML tool can be used if a strict UML oval-and-stick-figure layout is required.*

## 7. Detailed Use Case Diagram by Subsystem

```mermaid
flowchart TB
  A[Admin]
  T[Teacher]
  V[Advisor]
  S[Student]

  subgraph Access["Access and Accounts"]
    Login([Sign in / Sign out])
    Signup([Student self-signup])
    Approve([Approve / reject account])
    Role([Assign role])
  end
  subgraph StudentData["Student Profiles"]
    ViewS([View student profiles])
    EditS([Add / edit / delete student])
  end
  subgraph Attend["Attendance"]
    ViewA([View attendance])
    EditA([Add / edit / delete attendance])
    OwnA([View own attendance])
  end
  subgraph Risk["Risk Assessment"]
    ViewR([View risk assessments])
    EditR([Create / edit / delete risk])
    Scan([Run attendance risk scan])
  end
  subgraph Support["Interventions"]
    ViewI([View interventions])
    EditI([Create / update intervention])
    DeleteI([Delete intervention])
  end
  subgraph Reporting["Dashboard and Reports"]
    Dash([View dashboard])
    Report([View reports])
    CSV([Export CSV])
  end

  A --> Login
  T --> Login
  V --> Login
  S --> Login
  S --> Signup
  A --> Approve
  A --> Role
  A --> ViewS
  T --> ViewS
  V --> ViewS
  A --> EditS
  A --> ViewA
  T --> ViewA
  V --> ViewA
  A --> EditA
  T --> EditA
  S --> OwnA
  A --> ViewR
  T --> ViewR
  V --> ViewR
  A --> EditR
  V --> EditR
  A --> Scan
  V --> Scan
  A --> ViewI
  T --> ViewI
  V --> ViewI
  A --> EditI
  T --> EditI
  V --> EditI
  A --> DeleteI
  V --> DeleteI
  A --> Dash
  T --> Dash
  V --> Dash
  S --> Dash
  A --> Report
  T --> Report
  V --> Report
  A --> CSV
  T --> CSV
  V --> CSV
```

### Use case permission rules
- Teacher can access only assigned students for the relevant records.
- Teacher can maintain attendance and create/update interventions for assigned students.
- Teacher cannot modify risk assessments or delete interventions.
- Advisor can manage risk assessments and interventions.
- Student can access only their own attendance; student role cannot access risk/intervention records.
- Admin manages student profiles, account approvals, roles, and all core records.

## 8. Subsystem Breakdown

```mermaid
flowchart TB
  ROOT[EduCare System]
  ROOT --> S1[1. Authentication and Account Management]
  ROOT --> S2[2. Student Profile Management]
  ROOT --> S3[3. Attendance Management]
  ROOT --> S4[4. Risk Assessment]
  ROOT --> S5[5. Intervention Management]
  ROOT --> S6[6. Dashboard and Reporting]
  ROOT --> S7[7. Database and Security]

  S1 --> S11[Sign in / Sign out]
  S1 --> S12[Student signup]
  S1 --> S13[Account approval]
  S1 --> S14[Role assignment]
  S2 --> S21[Student identity and guardian details]
  S2 --> S22[Student login link]
  S2 --> S23[Assigned teacher]
  S3 --> S31[Record attendance]
  S3 --> S32[Edit / delete attendance]
  S3 --> S33[Attendance history]
  S4 --> S41[Attendance-rate calculation]
  S4 --> S42[Risk classification]
  S4 --> S43[Manual review and review dates]
  S5 --> S51[Support need and action plan]
  S5 --> S52[Staff assignment]
  S5 --> S53[Status and due-date tracking]
  S5 --> S54[Outcome recording]
  S6 --> S61[Overview summary]
  S6 --> S62[Attendance / risk / intervention reports]
  S6 --> S63[CSV export]
  S7 --> S71[Supabase Auth]
  S7 --> S72[PostgreSQL data storage]
  S7 --> S73[Row Level Security]
```

## 9. UML Class Diagram

The conceptual class diagram models the main records used by the application. UUIDs are used for record identifiers and relationships.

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
  }
  class RiskAssessment {
    +UUID id
    +UUID student_id
    +RiskLevel risk_level
    +string reason
    +date review_date
    +date next_review_date
    +UUID reviewed_by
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

  Profile "0..1" --> "0..1" Student : linked student login
  Profile "1" --> "0..*" Student : assigned teacher
  Student "1" --> "0..*" Attendance : has
  Student "1" --> "0..*" RiskAssessment : assessed
  Student "1" --> "0..*" Intervention : receives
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

**Class notes:** A Student may be linked to a Profile used for student login. A Student may have one assigned teacher. Attendance, RiskAssessment, and Intervention records belong to a Student. Staff Profile references identify who marked, reviewed, assigned, or created a record.

## 10. Sequence Diagram – Automatic Attendance Risk Scan

```mermaid
sequenceDiagram
  actor Staff as Admin / Advisor
  participant UI as EduCare React UI
  participant Auth as Supabase Auth
  participant DB as Supabase PostgreSQL

  Staff->>UI: Sign in
  UI->>Auth: Authenticate email and password
  Auth-->>UI: Return authenticated session
  UI->>DB: Read profile, role and account status
  DB-->>UI: Return approved profile
  UI->>DB: Load student and attendance records
  DB-->>UI: Return permitted records
  Staff->>UI: Select Run attendance risk scan
  UI->>UI: Calculate rate; exclude Excused days
  UI->>UI: Classify Low / Medium / High
  UI->>DB: Insert risk assessment records
  DB->>DB: Apply database access policies
  DB-->>UI: Return saved records or error
  UI-->>Staff: Refresh and display risk assessments
```

## 11. Sequence Diagram – Create and Follow Up an Intervention

```mermaid
sequenceDiagram
  actor Staff as Admin / Advisor / Assigned Teacher
  participant UI as EduCare React UI
  participant Auth as Supabase Auth
  participant DB as Supabase PostgreSQL

  Staff->>UI: Open Interventions
  UI->>Auth: Check current session
  Auth-->>UI: Return user identity
  UI->>DB: Request role-permitted records
  DB-->>UI: Return accessible interventions and students
  Staff->>UI: Choose Add new intervention
  UI-->>Staff: Display intervention form
  Staff->>UI: Enter student, plan, assignee, dates and status
  UI->>DB: Insert intervention record
  DB->>DB: Check role and assigned-student policy
  alt User is authorized
    DB-->>UI: Save successful
    UI-->>Staff: Show updated intervention list
    Staff->>UI: Update status or outcome later
    UI->>DB: Update intervention record
    DB-->>UI: Return updated record
    UI-->>Staff: Show updated progress
  else User is not authorized
    DB-->>UI: Return permission error
    UI-->>Staff: Display access error
  end
```

## 12. Deployment Diagram

```mermaid
flowchart TB
  subgraph Device["User Device"]
    Browser["Web Browser<br/>React EduCare UI"]
  end
  subgraph Vercel["Vercel Hosting"]
    Domain["Production Domain<br/>educare.com / configured domain"]
    Static["Vite Production Build<br/>HTML, CSS and JavaScript"]
    Domain --> Static
  end
  subgraph Supabase["Supabase Cloud"]
    Auth["Supabase Auth<br/>Identity and sessions"]
    API["Supabase API"]
    RLS["Row Level Security"]
    DB[("PostgreSQL Database<br/>profiles, students, attendance,<br/>risk assessments, interventions")]
    API --> RLS
    RLS --> DB
    Auth --> API
  end
  Browser -->|HTTPS website request| Domain
  Static -->|Serve frontend assets| Browser
  Browser -->|HTTPS authentication| Auth
  Browser -->|HTTPS database requests| API
```

### Deployment component responsibilities

| Component | Responsibility |
|---|---|
| Browser | Runs the React application and displays pages |
| Vercel | Hosts the frontend production build |
| Production domain | Public URL for the EduCare website |
| Supabase Auth | Authentication and user sessions |
| Supabase API / PostgreSQL | Application data access and storage |
| Supabase RLS | Enforces role and student-level data permissions |

**Environment variables:** Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in Vercel for the required deployment environment. Local `.env` values are not automatically copied to Vercel. Never put a Supabase service-role key in frontend environment variables.

## 13. Scope and assumptions

- The current product scope is Student Profiles, Attendance, Risk Assessment, and Interventions.
- Marks, subject management, grade calculation, and academic-performance prediction are not included.
- Class/grade level, section, and academic year are student profile attributes only.
- Risk classification is rule-based and uses attendance only; it is not a clinical or academic diagnosis.
- The dashboard is a shared Overview with role-conditioned navigation and data visibility, not four entirely separate dashboard applications.
- Student self-signup creates a Pending student account. Admin approval and linking that login to a student record are separate steps.
- Older database migrations may contain legacy tables not used by the current user-facing application. They are intentionally excluded from these diagrams.

## 14. Viewing and exporting diagrams

GitHub can render Mermaid code blocks directly in this Markdown file. Open the file in the repository to view the diagrams. To export an individual diagram, copy its Mermaid block into [Mermaid Live Editor](https://mermaid.live/) and export as PNG, SVG, or PDF.
