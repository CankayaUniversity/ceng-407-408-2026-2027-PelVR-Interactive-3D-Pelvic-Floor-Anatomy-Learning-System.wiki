# Project Plan

**Project:** PelVR – Interactive 3D Pelvic Floor Anatomy Learning System  
**Course:** CENG 407–408 | **Academic Year:** 2026–2027  
**Planning Period:** September 2026 – June 2027

## 1. Project Overview

PelVR aims to develop an interactive virtual reality learning environment for nursing and midwifery students. Within a virtual hospital environment, users will explore a layered 3D pelvic anatomy model, participate in guided learning activities, observe selected pregnancy- and labour-related anatomical changes, and complete interactive assessments. An AI-supported guide and question-answering system will provide assistance based on instructor-approved learning materials.The virtual hospital has four rooms: a Lobby, an Anatomy Lab, a Treatment Room and an Assessment Room. The AI assistant is not a separate room; it is a tool that can be used in every room.

## 2. Team Members and Responsibilities

| Team Member | Main Responsibilities | Supporting Responsibilities |
| --- | --- | --- |
| Burcu Selin Alkan | Anatomical research, 3D modelling, anatomical rigging and animation, anatomy-specific XR interactions | Guide avatar model and rig, VR headset testing |
| Berra Aslan | Educational content, learning activities, assessment and user interfaces | Anatomy XR interactions, AI/RAG development and testing, avatar integration |
| Beren Eker | Virtual hospital environment, general XR infrastructure, application development and system integration | Case simulation, assessment implementation, VR performance testing |
| Aybige Ardıç | AI/RAG system, educational data preparation, backend and API development | AI guide behaviour, Q&A integration and response evaluation |

All team members contribute to research, integration, testing, documentation and project evaluation. Responsibilities may be adjusted according to progress and workload.

## 3. Work Packages

| ID | Work Package | Main Tasks and Expected Deliverables | Responsible Members | Planned Period |
| --- | --- | --- | --- | --- |
| WP1 | Project Preparation and Design | Scope definition, literature review, requirements analysis, technology selection, architecture and project planning. | All members | Sep–Dec 2026 |
| WP2 | 3D Anatomical Modelling | Model and licence research; Blender mesh preparation; segmentation of bones and muscles; joints, ligaments and organs; anatomical layers, landmarks, Unity prefabs and model validation. | Burcu (lead) | Sep 2026–Apr 2027 |
| WP3 | Virtual Hospital and XR Development | Hospital layout, rooms, lighting, navigation, XR setup, model selection and manipulation, layer controls, Quest builds and performance checks. | Beren (environment and XR infrastructure); Burcu (anatomy XR); Berra (support) | Nov 2026–May 2027 |
| WP4 | Educational Content and Assessment | Learning objectives, user interfaces and menus, multilingual information cards, guided activities, pelvic measurements, structure identification, quiz, feedback and results tracking. | Berra (lead); Burcu, Beren (support) | Nov 2026–Apr 2027 |
| WP5 | Anatomical Animation and Case Simulation | Anatomical rigging, selected bone movements and muscle adaptations, pregnancy/labour scenario, animation controls and educational explanations. | Burcu (model and animation); Beren (integration); Berra (content) | Nov 2026–Apr 2027 |
| WP6 | AI-Supported Guide and Q&A System | Approved document preparation, retrieval and generation, backend API, source-based answers, Q&A interface, guide avatar and response testing. | Aybige (AI/backend); Berra (AI support and Unity interface); Burcu (avatar rig support); Beren (system integration support) | Nov 2026–May 2027 |
| WP7 | System Integration, Evaluation and Delivery | Functional and expert validation, Quest performance and usability tests, ethics and pilot preparation, pilot study subject to approval, final report, poster, video and demonstration. | All members | Dec 2026–Jun 2027 |

## 4. Gantt Chart

```mermaid
gantt
    title PelVR Project Schedule (2026–2027)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    todayMarker on
    section Preparation
    WP1 Literature and Technology Review - All :done, p1, 2026-09-28, 2026-11-15
    Product Vision and Scope - All :done, p2, 2026-11-16, 2026-11-29
    Architecture and Project Plan - All :done, p3, 2026-11-30, 2026-12-13
    CENG 407 report and appendix - All :crit, p4, 2026-12-14, 2026-12-25
    Proof of Concept Demo - All :milestone, crit, p5, 2026-12-28, 0d
    section 3D Anatomy
    WP2 Model research and skeletal prototype - Burcu :active, a1, 2026-09-28, 2026-12-31
    Muscle, joint and organ layers - Burcu :a2, 2026-12-14, 2027-02-28
    Model validation and optimization - Burcu :a3, 2027-03-01, 2027-04-18
    section Hospital and XR
    WP3 Hospital and rooms - Beren, Berra :active, v1, 2026-11-16, 2027-02-14
    XR infrastructure and integration - Beren :active, v2, 2026-11-16, 2027-05-02
    Anatomy XR interactions - Burcu, Berra :v3, 2026-12-14, 2027-04-18
    section Education and Simulation
    WP4 UI, cards, guided learning and assessment rooms - Berra, Beren :done, e0, 2026-11-16, 2026-12-10
    Cards and guided learning, next version - Berra :e1, 2026-12-14, 2027-02-28
    Assessment refinement and case content - Berra, Beren :e2, 2027-03-01, 2027-04-18
    WP5 Anatomy rig and animation - Burcu :active, s1, 2026-11-30, 2027-04-18
    Simulation integration - Beren, Berra, Burcu :s2, 2027-03-01, 2027-04-18
    section AI and Avatar
    WP6 Data, RAG and backend - Aybige :active, ai1, 2026-11-16, 2027-05-02
    AI support and Q&A interface - Berra, Aybige :ai2, 2027-01-04, 2027-05-02
    Avatar rig and integration - Burcu, Berra, Aybige :ai3, 2027-01-18, 2027-04-18
    section Evaluation and Delivery
    WP7 Ethics and pilot preparation - All :t1, 2026-12-14, 2027-05-02
    Integration, expert review and testing - All :t2, 2027-04-05, 2027-05-02
    Pilot evaluation (subject to approval) - All :t3, 2027-05-03, 2027-05-16
    Analysis, report and final delivery - All :t4, 2027-05-17, 2027-06-04
```

## 5. Course Deliverables (CENG 407)

| Deliverable | Deadline | Status |
| --- | --- | --- |
| Literature & Technology Review | 15 Nov 2026 | Submitted |
| Product Vision & Scope | 29 Nov 2026 | Submitted |
| System Architecture & Design Decisions | 13 Dec 2026 | Submitted |
| Project Plan | 13 Dec 2026 | Submitted |
| Project Report Appendix | 25 Dec 2026 | Planned |
| Final Report Submission | 25 Dec 2026 | Planned |
| Presentation (Proof of Concept Demo) | 28 Dec 2026 | Planned |

CENG 408 deadlines will be added when the spring calendar is announced.

## 6. Project Milestones

| Milestone | Target Date | Expected Outcome |
| --- | --- | --- |
| M1 – Proof of Concept | 28 Dec 2026 | Proof of Concept Demo: initial hospital, interactive anatomy prototype, sample learning activity; first AI/RAG prototype if ready, otherwise in M2 |
| M2 – Alpha Release | 28 Feb 2027 | Layered anatomy explorer, core XR interactions, learning modules and initial end-to-end AI test |
| M3 – Integrated Beta | 4 Apr 2027 | Integrated anatomy, simulation, assessment and AI modules |
| M4 – Feature Freeze | 18 Apr 2027 | Core features implemented; focus shifts to validation and bug fixes |
| M5 – Pilot-ready Build | 2 May 2027 | Stable VR build and expert review; pilot readiness subject to required approvals |
| M6 – Evaluation | 16 May 2027 | Pilot data collection if approved and feasible; technical and expert evaluation |
| M7 – Final Delivery Ready | 4 Jun 2027 | Final application, report, user documentation, poster, video and presentation materials |

## 7. Project Monitoring

Progress will be reviewed in weekly team and supervisor meetings. The team follows an Agile approach with two-week sprints. Each sprint starts with a planning meeting and ends with a short demo and retrospective. Tasks, dependencies and changes will be tracked in the team workspace and GitHub. Completed work will be supported by relevant commits, demonstrations, tests or documentation. VR headset testing and anatomical validation will be conducted throughout development. The Project Plan will be revised during CENG 408 as necessary.

*The schedule is a proposed planning baseline. Historical start dates are approximate; official CENG 407 deadlines are listed in Section 5, and other future dates are internal targets; and individual responsibilities are subject to team review. Pilot participation requires the applicable ethics approval and access to participants.*
