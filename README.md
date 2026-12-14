# PRESENZA

### AI-Powered Classroom Presence & Attendance

> **From manual attendance to intelligent classroom presence.**

PRESENZA is a **mobile-first AI classroom presence system** that transforms an existing classroom camera into an automated attendance assistant.

Instead of marking a student present from a single face detection, PRESENZA is designed to **identify enrolled students and continuously verify their presence throughout a lecture**. When a student's verified presence crosses a configurable threshold, such as **75–80% of the class duration**, the system can automatically record attendance and make the results available through a faculty dashboard.

The goal is simple:

**Let teachers teach while PRESENZA handles attendance.**

---

## The Problem

Classroom attendance is still largely a manual and repetitive process.

Teachers often have to:

- Call out student names or circulate attendance sheets
- Spend valuable teaching time taking attendance
- Maintain attendance records manually
- Deal with proxy attendance
- Track students who leave before the class ends
- Compile attendance reports separately

As classrooms and institutions grow, this becomes increasingly difficult to manage efficiently.

---

## Our Solution

PRESENZA uses the **existing classroom camera** as the primary input and combines it with computer vision and a presence-verification engine.

Instead of asking:

> **"Was this student's face detected?"**

PRESENZA aims to answer:

> **"Was this student meaningfully present throughout the class?"**

### Core workflow

```text
Existing Classroom Camera
            ↓
     Student Detection
            ↓
      Identification
            ↓
   Continuous Presence
       Verification
            ↓
    Presence Percentage
            ↓
     Threshold Check
       75–80%+
            ↓
    Attendance Decision
            ↓
      Backend / Database
            ↓
    Mobile Faculty View
            ↓
     Reports & Analytics
```

---

## What Makes PRESENZA Different?

Traditional face-recognition attendance can work on a **single snapshot**.

PRESENZA focuses on **continuous presence verification**.

```text
Traditional Approach

Face detected
      ↓
Mark Present


PRESENZA

Identify student
      ↓
Observe presence over time
      ↓
Calculate verified presence
      ↓
Apply attendance threshold
      ↓
Mark Present / Absent
```

This makes the system more suitable for real classroom conditions where students may temporarily move, be occluded, enter late, or leave early.

---

## Key Features

### AI-Based Student Identification
The system is designed to identify enrolled students from the classroom camera feed using computer vision.

### Continuous Presence Verification
Presence is evaluated throughout the lecture rather than relying on one moment of face detection.

### Configurable Attendance Threshold
Institutions can define a minimum presence requirement, such as **75–80% of the lecture**.

### Automated Attendance
Students meeting the configured threshold can be automatically marked present.

### Mobile-First Faculty Experience
Faculty can access attendance information through a mobile-friendly interface.

The dashboard is intended to provide:

- Live attendance status
- Student-wise attendance
- Class summaries
- Attendance history
- Low-attendance alerts
- Reports and analytics

### Existing Infrastructure

PRESENZA is designed around **existing classroom cameras**, reducing the need for dedicated attendance hardware.

### Automated Reports

Attendance data can be structured for export and integration with existing institutional workflows such as spreadsheets, databases, or college management systems.

---

## Why Mobile-First?

The teacher should not need to operate a computer in the middle of a lecture just to manage attendance.

The mobile interface acts as the faculty's **control center**.

```text
Camera
  │
  ▼
AI Presence Engine
  │
  ▼
Attendance Backend
  │
  └──────────────► Mobile Faculty Dashboard
                         │
                         ├── Live Status
                         ├── Attendance History
                         ├── Student Records
                         ├── Alerts
                         └── Reports
```

This keeps the classroom process automated while giving teachers access to the information they need from their phones.

---

## Innovation

PRESENZA combines:

- **Computer Vision**
- **Face-based student identification**
- **Continuous presence verification**
- **Threshold-based attendance decisions**
- **Mobile-first faculty management**
- **Automated attendance reporting**

The central innovation is shifting attendance from **point-in-time recognition** to **presence verification over the duration of a class**.

---

## Feasibility

PRESENZA is designed around technologies that are practical for a working prototype:

- Existing classroom camera as the input
- Computer vision for student detection and identification
- Backend service for attendance processing
- Database for student and attendance records
- Mobile/web interface for faculty
- Exportable attendance data

The architecture can begin as a single-classroom prototype and later scale to multiple classrooms.

---

## Real-World Impact

PRESENZA aims to reduce the administrative burden associated with attendance while improving the reliability of attendance records.

### For Teachers

- Less time spent taking attendance
- Less manual record keeping
- Quick access to attendance reports

### For Students

- More consistent attendance records
- Reduced dependency on manual roll calls
- Greater transparency in attendance data

### For Institutions

- Centralized attendance information
- Scalable classroom management
- Structured data for analytics and reporting
- Reduced administrative overhead

---

## Privacy & Responsible AI

PRESENZA involves processing sensitive student identity information, so privacy and security are fundamental design requirements.

The system will prioritize:

- Consent-based student enrollment
- Secure handling of identity data
- Access-controlled attendance records
- Encryption for data in transit and at rest
- Minimal collection and retention of personal data
- Appropriate data-retention policies
- Human review for disputed attendance
- Privacy-preserving computer vision where feasible

The project will treat privacy and responsible AI as part of the architecture, not as an afterthought.

---

## Proposed Architecture

```text
┌──────────────────────────────┐
│      Classroom Camera        │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│      Computer Vision         │
│  Detection + Identification  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│   Presence Verification      │
│  Duration / Presence Score   │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│     Attendance Engine        │
│     Threshold Evaluation     │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Backend + Database     │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│    Mobile Faculty Dashboard  │
│  Status • Records • Reports  │
└──────────────────────────────┘
```

---

## Prototype Roadmap

### Phase 1 — Foundation

- Project architecture
- Student enrollment model
- Camera/video input
- Basic database design

### Phase 2 — AI Presence Engine

- Face detection
- Student identification
- Presence tracking
- Presence score calculation
- Threshold-based attendance logic

### Phase 3 — Faculty Dashboard

- Mobile-friendly interface
- Live classroom status
- Student attendance records
- Attendance history
- Reports

### Phase 4 — Integration & Testing

- End-to-end integration
- Accuracy testing
- Different classroom conditions
- Performance testing
- Privacy and security validation

---

## Future Scope

PRESENZA can evolve from an attendance system into a broader **classroom intelligence platform**.

Potential future capabilities include:

- Multi-classroom management
- Early-leave detection
- Late-entry detection
- Low-attendance alerts
- Attendance trends
- College ERP/LMS integration
- Institutional analytics
- Privacy-preserving/on-device AI
- Role-based access for faculty and administrators
- Automated institutional reports

---

## Project Status

**Current Status:** Hackathon Prototype — Idea & Development Phase

PRESENZA is being developed for the **iQOO Builders Cup**.

The repository will evolve as the prototype moves from concept to implementation.

---

## Repository Structure

```text
Presenza/
│
├── ai/              # Computer vision and presence intelligence
├── backend/         # APIs, attendance logic and data services
├── frontend/        # Mobile/web faculty interface
├── docs/            # Architecture and project documentation
├── README.md
└── .gitignore
```

---

## Vision

### Make attendance invisible.

Teachers shouldn't have to stop teaching to take attendance.

**PRESENZA observes, verifies, records, and reports — so the classroom can stay focused on learning.**

---

## Built For

**iQOO Builders Cup**

### PRESENZA
**Intelligent Presence. Automated Attendance.**