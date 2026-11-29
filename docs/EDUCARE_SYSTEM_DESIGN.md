# EduCare – System Analysis and Design

**Project:** EduCare: Student Academic Risk & Early Intervention Management System

---

# 1. Data Flow Diagram

## 1.1 Context Level Diagram (Logical View)

The Context Level DFD represents EduCare as one process and shows how Admin, Teacher, Advisor, and Student interact with the system.

```mermaid
flowchart TB
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]
  System((0.0\nEduCare System))
  Auth[(Supabase Auth)]
  DB[(EduCare Database)]

  Admin -->|Student, attendance, account and support data| System
  System -->|Dashboard, reports and account status| Admin
  Teacher -->|Attendance and intervention updates| System
  System -->|Assigned student information and reports| Teacher
  Advisor -->|Risk review and intervention plans| System
  System -->|Risk and student information| Advisor
  Student -->|Signup, login and attendance request| System
  System -->|Account status and own attendance| Student
  System <-->|Authentication| Auth
  System <-->|Application records| DB
```

EduCare interacts with four user roles. Supabase Auth handles authentication, while the database stores student, attendance, risk, and intervention records.

## 1.2 System Level Diagram (Logical View)

The System Level DFD identifies the main processes that form EduCare's functionality.

```mermaid
flowchart TB
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]

  P1((1.0 Account Management))
  P2((2.0 Student Profile Management))
  P3((3.0 Attendance Management))
  P4((4.0 Risk Assessment))
  P5((5.0 Intervention Management))
  P6((6.0 Dashboard and Reports))

  D1[(Profiles DB)]
  D2[(Students DB)]
  D3[(Attendance DB)]
  D4[(Risk Assessment DB)]
  D5[(Interventions DB)]

  Admin --> P1
  Student --> P1
  Teacher --> P1
  Advisor --> P1
  P1 <--> D1

  Admin --> P2
  P2 <--> D2

  Admin --> P3
  Teacher --> P3
  Student --> P3
  P3 <--> D3

  Admin --> P4
  Advisor --> P4
  Teacher --> P4
  P4 <--> D3
  P4 <--> D4

  Admin --> P5
  Advisor --> P5
  Teacher --> P5
  P5 <--> D5

  Admin --> P6
  Teacher --> P6
  Advisor --> P6
  P6 --> D3
  P6 --> D4
  P6 --> D5
```

The System Level DFD shows six main processes: account management, student profiles, attendance, risk assessment, interventions, and reporting. Each process exchanges information with the relevant data store.

## 1.3 Level 1 Diagram: Account Management (Logical View)

```mermaid
flowchart TB
  User[User]
  Admin[Admin]
  P11((1.1 Register Account))
  P12((1.2 Authenticate User))
  P13((1.3 Verify Approval Status))
  P14((1.4 Load User Role))
  Auth[(Supabase Auth)]
  D1[(Profiles DB)]

  User --> P11
  P11 --> Auth
  User --> P12
  P12 <--> Auth
  P12 --> P13
  P13 <--> D1
  Admin -->|Approve / Reject / Assign Role| P13
  P13 --> P14
  P14 <--> D1
  P14 -->|Role-based access| User
```

## 1.4 Level 1 Diagram: Student Profile Management (Logical View)

```mermaid
flowchart TB
  Admin[Admin]
  P21((2.1 Enter Student Details))
  P22((2.2 Validate Information))
  P23((2.3 Link Student / Assign Teacher))
  P24((2.4 Save Student Profile))
  D1[(Profiles DB)]
  D2[(Students DB)]

  Admin --> P21
  P21 --> P22
  P22 --> P23
  P23 <--> D1
  P23 --> P24
  P24 <--> D2
  P24 --> Admin
```

## 1.5 Level 1 Diagram: Attendance Management (Logical View)

```mermaid
flowchart TB
  Staff[Admin / Teacher]
  Student[Student]
  P31((3.1 Select Student and Date))
  P32((3.2 Enter Attendance))
  P33((3.3 Validate Attendance))
  P34((3.4 Save / View Attendance))
  D2[(Students DB)]
  D3[(Attendance DB)]

  Staff --> P31
  P31 <--> D2
  P31 --> P32
  P32 --> P33
  P33 --> P34
  P34 <--> D3
  Student --> P34
  P34 --> Student
```

## 1.6 Level 1 Diagram: Risk Assessment (Logical View)

```mermaid
flowchart TB
  Admin[Admin]
  Advisor[Advisor]
  P41((4.1 Retrieve Attendance))
  P42((4.2 Calculate Attendance Rate))
  P43((4.3 Identify Risk Level))
  P44((4.4 Save / Review Assessment))
  D3[(Attendance DB)]
  D4[(Risk Assessment DB)]

  Admin --> P41
  Advisor --> P41
  P41 <--> D3
  P41 --> P42
  P42 --> P43
  P43 --> P44
  P44 <--> D4
  P44 --> Admin
  P44 --> Advisor
```

## 1.7 Level 1 Diagram: Intervention Management (Logical View)

```mermaid
flowchart TB
  Admin[Admin]
  Advisor[Advisor]
  Teacher[Assigned Teacher]
  P51((5.1 Identify Support Need))
  P52((5.2 Prepare Action Plan))
  P53((5.3 Assign Staff and Dates))
  P54((5.4 Track Progress))
  D2[(Students / Profiles DB)]
  D5[(Interventions DB)]

  Admin --> P51
  Advisor --> P51
  Teacher --> P51
  P51 <--> D2
  P51 --> P52
  P52 --> P53
  P53 --> P54
  P54 <--> D5
```

## 1.8 Level 1 Diagram: Dashboard and Reports (Logical View)

```mermaid
flowchart TB
  Staff[Admin / Teacher / Advisor]
  P61((6.1 Request Dashboard / Report))
  P62((6.2 Retrieve Permitted Data))
  P63((6.3 Prepare Summary))
  P64((6.4 Display / Export Report))
  D3[(Attendance DB)]
  D4[(Risk Assessment DB)]
  D5[(Interventions DB)]

  Staff --> P61
  P61 --> P62
  P62 <--> D3
  P62 <--> D4
  P62 <--> D5
  P62 --> P63
  P63 --> P64
  P64 --> Staff
```

The Level 1 DFDs expand the system-level processes into smaller activities and show how information moves between users, processes, and data stores.

---

# 2. Use Case Diagram

## 2.1 Context Level Diagram

The Context Level Use Case Diagram shows the four actors who interact with the EduCare system.

```mermaid
flowchart TB
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]
  subgraph EduCare["EduCare System"]
    UC((EduCare))
  end
  Admin --- UC
  Teacher --- UC
  Advisor --- UC
  Student --- UC
```

## 2.2 System Level Diagram

The System Level Use Case Diagram groups EduCare functions into the main subsystems.

```mermaid
flowchart TB
  Admin[Admin]
  Teacher[Teacher]
  Advisor[Advisor]
  Student[Student]

  subgraph Account["Account Management"]
    A1([Sign in / Sign out])
    A2([Register Account])
    A3([Approve Account / Assign Role])
  end
  subgraph Profile["Student Profile Management"]
    S1([Manage Student Profiles])
  end
  subgraph Attendance["Attendance Management"]
    AT1([Manage Attendance])
    AT2([View Own Attendance])
  end
  subgraph Risk["Risk Assessment"]
    R1([View Risk])
    R2([Run Risk Scan / Manage Risk])
  end
  subgraph Intervention["Intervention Management"]
    I1([Manage Interventions])
  end
  subgraph Reports["Dashboard and Reports"]
    D1([View Dashboard])
    D2([View Reports / Export CSV])
  end

  Admin --> A1
  Teacher --> A1
  Advisor --> A1
  Student --> A1
  Student --> A2
  Admin --> A3
  Admin --> S1
  Admin --> AT1
  Teacher --> AT1
  Student --> AT2
  Admin --> R1
  Teacher --> R1
  Advisor --> R1
  Admin --> R2
  Advisor --> R2
  Admin --> I1
  Teacher --> I1
  Advisor --> I1
  Admin --> D1
  Teacher --> D1
  Advisor --> D1
  Student --> D1
  Admin --> D2
  Teacher --> D2
  Advisor --> D2
```

The diagram shows the relationship between each role and the functions available within EduCare.

---

# 3. Subsystems Breakdown

## 3.1 Account Management

- Register and sign in
- Approve or reject accounts
- Assign user roles

## 3.2 Student Profile Management

- Add, edit, and delete student profiles
- Link student login
- Assign teacher

## 3.3 Attendance Management

- Record and update attendance
- View attendance history
- Student views own attendance

## 3.4 Risk Assessment

- Run attendance-based risk scan
- View and review risk level
- Update assessment details

## 3.5 Intervention Management

- Create intervention plan
- Assign staff and due dates
- Track status and outcome

## 3.6 Dashboard and Reports

- View role-based overview
- View attendance, risk, and intervention summaries
- Export CSV reports

---

# 4. Use Case Descriptions

The following use cases describe the main interactions between users and the EduCare system.

## UC-01: Register and Approve Account

| Field | Description |
|---|---|
| Actors | Student, Admin |
| Description | A new user registers, and the Admin reviews the account before access is approved. |
| Precondition | User can access the signup page. |
| Typical Course | 1. User enters name, email, and password. 2. System creates a Student account with Pending status. 3. Admin opens Accounts and reviews the account. 4. Admin approves/rejects the account and assigns a role if required. |
| Alternative Course | Invalid details or account creation failure: system displays an error. |
| Conclusion | Account status and role are saved. |

## UC-02: Manage Student Profile

| Field | Description |
|---|---|
| Actors | Admin |
| Description | Admin maintains student identity and guardian information. |
| Precondition | Admin is signed in. |
| Typical Course | 1. Admin opens Students. 2. Admin adds or selects a student. 3. Admin enters or updates name, roll number, class level, section, academic year, and guardian details. 4. Admin may link a student login and assign a teacher. 5. System validates and saves the profile. |
| Alternative Course | Missing or invalid information: system displays a validation message. |
| Conclusion | Student profile is created or updated. |

## UC-03: Record Attendance

| Field | Description |
|---|---|
| Actors | Admin, Teacher |
| Description | Staff records attendance for a student on a selected date. |
| Precondition | Staff is signed in; Teacher must be assigned to the student. |
| Typical Course | 1. Staff opens Attendance. 2. Selects student and date. 3. Chooses Present, Absent, Late, or Excused. 4. Adds remarks if needed. 5. System validates and saves the attendance record. |
| Alternative Course | Teacher attempts to access an unassigned student: system denies the operation. |
| Conclusion | Attendance record is stored. |

## UC-04: Run Attendance Risk Scan

| Field | Description |
|---|---|
| Actors | Admin, Advisor |
| Description | System calculates attendance rates and stores risk assessment records. |
| Precondition | Admin or Advisor is signed in and attendance data is available. |
| Typical Course | 1. Staff opens Risk Assessment. 2. Selects Run Attendance Risk Scan. 3. System retrieves attendance and excludes Excused days. 4. System calculates the attendance rate and assigns a risk level. 5. System saves the assessment and refreshes the list. |
| Alternative Course | No assessable attendance: system does not create an assessment for that student. |
| Conclusion | Attendance-based risk assessments are available for staff review. |

## UC-05: Manage Intervention

| Field | Description |
|---|---|
| Actors | Admin, Advisor, assigned Teacher |
| Description | Staff creates and tracks an intervention plan for a student. |
| Precondition | Staff is signed in; Teacher must be assigned to the student. |
| Typical Course | 1. Staff opens Interventions. 2. Selects a student and creates a plan with title, description, action plan, assignee, and dates. 3. System checks permissions and saves the intervention. 4. Staff updates status and outcome during follow-up. |
| Alternative Course | Teacher attempts to delete an intervention or access an unassigned student: system denies the operation. |
| Conclusion | Intervention plan and progress are stored. |

## UC-06: View Reports and Export CSV

| Field | Description |
|---|---|
| Actors | Admin, Teacher, Advisor |
| Description | Staff reviews attendance, risk, and intervention summaries and exports report data. |
| Precondition | Staff is signed in. |
| Typical Course | 1. Staff opens Reports. 2. System retrieves role-permitted records. 3. System prepares summary information. 4. Staff reviews the report and selects Export CSV. |
| Alternative Course | No records are available: system displays an empty state. |
| Conclusion | Report is displayed or exported as a CSV file. |

---

# 5. UML Class Diagram

The class diagram shows the main data entities and their relationships.

```mermaid
classDiagram
  class Profile {
    id
    email
    full_name
    role
    account_status
  }
  class Student {
    id
    profile_id
    full_name
    roll_number
    class_level
    section
    academic_year
    guardian_name
    guardian_phone
    assigned_teacher_id
  }
  class Attendance {
    id
    student_id
    attendance_date
    status
    remarks
  }
  class RiskAssessment {
    id
    student_id
    risk_level
    reason
    review_date
    next_review_date
  }
  class Intervention {
    id
    student_id
    title
    action_plan
    assigned_to
    status
    start_date
    due_date
    outcome
  }
  Profile "0..1" --> "0..1" Student : student login
  Profile "1" --> "0..*" Student : assigned teacher
  Student "1" --> "0..*" Attendance
  Student "1" --> "0..*" RiskAssessment
  Student "1" --> "0..*" Intervention
```

---

# 5. Sequence Diagram

## 5.1 Attendance Risk Assessment

```mermaid
sequenceDiagram
  actor Admin
  participant UI as EduCare
  participant DB as Supabase Database
  Admin->>UI: Run attendance risk scan
  UI->>DB: Retrieve attendance records
  DB-->>UI: Return attendance data
  UI->>UI: Calculate attendance rate and risk
  UI->>DB: Save risk assessment
  DB-->>UI: Confirm saved record
  UI-->>Admin: Display updated risk list
```

## 5.2 Intervention Management

```mermaid
sequenceDiagram
  actor Staff as Admin / Advisor / Teacher
  participant UI as EduCare
  participant DB as Supabase Database
  Staff->>UI: Create intervention
  UI->>DB: Save intervention details
  DB-->>UI: Confirm saved record
  UI-->>Staff: Display intervention
  Staff->>UI: Update status and outcome
  UI->>DB: Update intervention
  DB-->>UI: Confirm update
```

---

# 7. Deployment Diagram (UML)

The deployment diagram shows the physical arrangement of the client device, Vercel frontend hosting, and Supabase cloud services.

```mermaid
flowchart TB
  subgraph Client["«device» Client Device"]
    Browser["«executionEnvironment»\nWeb Browser"]
    App["«artifact»\nEduCare React Web App"]
    Browser --> App
  end

  subgraph Vercel["«node» Vercel Cloud Hosting"]
    Runtime["«executionEnvironment»\nStatic Web Hosting"]
    Build["«artifact»\nVite Build (HTML / CSS / JS)"]
    Runtime --> Build
  end

  subgraph Supabase["«node» Supabase Cloud"]
    Auth["«executionEnvironment»\nSupabase Auth"]
    API["«executionEnvironment»\nSupabase API"]
    DB["«database»\nPostgreSQL"]
    API --> DB
    Auth --> API
  end

  App -->|"HTTPS: load web application"| Build
  App -->|"HTTPS: authentication"| Auth
  App -->|"HTTPS: database requests"| API
```

**Deployment components:**\n- **User Device:** Runs the web browser and EduCare interface.\n- **Vercel:** Hosts and serves the React/Vite production build.\n- **Supabase Auth:** Handles signup, login, and user sessions.\n- **Supabase API and PostgreSQL:** Provide data access and persistent storage.

---

# 8. Main System Rules

- Attendance rate = (Present + Late) / (Present + Absent + Late) × 100.
- Excused attendance is excluded from the calculation.
- Low risk: 90% or above; Medium risk: 75% to below 90%; High risk: below 75%.
- Admin manages accounts and student profiles.
- Teacher manages attendance and creates/updates interventions for assigned students.
- Advisor manages risk assessments and interventions.
- Student can view only their own attendance.
- Risk assessment is an attendance-based support indicator, not a diagnosis.
