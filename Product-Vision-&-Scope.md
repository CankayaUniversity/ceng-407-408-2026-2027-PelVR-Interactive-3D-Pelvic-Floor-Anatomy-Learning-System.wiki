
# 1. Overview

## 1.1. Purpose
This document defines the vision, scope and features of PelVR, a virtual reality (VR) learning environment for pelvic floor anatomy. It is written by the project team for the project team, the academic advisors and the instructors who will review the content, so that everyone shares the same idea of what PelVR will and will not do.

The document serves four main purposes. First, it states the vision of the project and the educational problem it addresses. Second, it sets the scope and lists the main features of the system. Third, it introduces the User Stories and Acceptance Criteria that follow. The User Stories describe what students and instructors need from the system, and the Acceptance Criteria define when each need is considered met. Together they guide development, because they turn the vision into concrete tasks, and they guide testing, because each criterion can be checked. Fourth, it sets the project boundaries, so that features outside the scope are not added by accident and the limited development time is spent on the learning outcomes that matter most.


## 1.2. Product Summary
PelVR is a VR learning environment that helps students understand pelvic and pelvic floor anatomy. Many layered structures lie close together in the pelvis, and their 3D relationships are hard to see in textbook images, slides and a limited number of physical models. PelVR lets students look at these structures in 3D, from any angle and at life size, and practise identifying them in an interactive environment.

PelVR is developed for nursing and midwifery students, and for the instructors who teach them. It runs on standalone VR headsets, so no separate computer is needed. Its content follows the learning outcomes of nursing and midwifery courses, such as identifying the pelvic bones and joints, pelvis types, pelvic diameters and pelvic floor muscles.

The environment is set in a virtual hospital with separate zones for exploring anatomy, learning with guided activities, and assessment. Its main feature is an interactive, layered 3D pelvic model that includes the bones, joints and pelvic floor muscles. Students can rotate and zoom the model, show or hide layers, select single structures, and read their names and descriptions in Turkish, English, Portuguese and Latin. Information cards link selected structures to their role in pregnancy and birth.

Students can then test and apply what they have learned through learning activities and assessment. These include recognising structures on the model, basic pelvic measurements, classifying pelvis types and short game tasks. Each task gives instant feedback and records the student's accuracy and time, so that students and instructors can see progress. As an optional feature, an AI assistant answers anatomy questions using only course material approved by the instructor, and shows the source of each answer.

PelVR supports existing teaching materials and does not replace them. It does not replace lectures, textbooks, physical models or cadaver-based teaching, and it is not a clinical or surgical training tool.


---

# 2. Product Vision

## 2.1. Vision Statement
PelVR aims to make pelvic and pelvic floor anatomy easier to understand for nursing and midwifery students. It offers an interactive, layered 3D learning environment in virtual reality that supports existing courses and helps students see how the pelvic bones, joints and pelvic floor muscles fit together. 

## 2.2. Problem and Opportunity
Pelvic and pelvic floor anatomy is difficult to learn because bones, joints, ligaments, muscle layers and organs lie on top of each other in a small space. Students must understand how these structures relate in three dimensions, because this knowledge is the basis for understanding how the fetal head passes through the pelvis and how the pelvic floor adapts during birth.

Most teaching materials show these structures in two dimensions. Textbook images and slides flatten the layers and show the structures from a single viewpoint, so students must imagine depth and position on their own. Physical models add a third dimension, but they are limited in number, are usually static, and cannot show hidden layers or changes during birth. Cadaver teaching is powerful, but access can be limited by cost and availability. As a result, students often have to build the 3D picture in their heads, which is hard for a layered structure like the pelvic floor.

VR offers an opportunity to address this problem. In a headset, students can look at a life-size pelvis from any angle, show or hide layers, and select single structures. They can repeat this as often as they need, at their own pace and in a safe setting. Research suggests that VR can help students understand 3D anatomy and is often comparable to traditional teaching, but its benefit depends on careful design and its evidence for the pelvis is still limited.

Several VR and 3D tools already exist, so PelVR does not try to replace them. It differs from them in five ways:

- **Pelvic focus.** General anatomy platforms cover the whole body, while PelVR concentrates on the pelvis and the pelvic floor and follows the learning outcomes of nursing and midwifery courses.
- **Link to birth.** Information cards and short animations connect the structures to their role in pregnancy and birth.
- **Active learning.** Recognition tasks, measurements and short game tasks give instant feedback, so students practise instead of only viewing.
- **Multilingual terminology.** Names and descriptions are available in Turkish, English, Portuguese and Latin.
- **Source-grounded support.** The optional AI assistant answers only from course material approved by the instructor and shows its sources.

PelVR also runs on standalone headsets, so it does not require a separate computer.

## 2.3. Value Proposition
### 2.3.1. For Students
- **Easier understanding of 3D relationships.** Students can view the pelvis from any angle and see how bones, joints and muscles lie in relation to each other, instead of imagining it from flat images.

- **Interactive, layered learning.** They can rotate and zoom the model, show or hide layers, and select single structures to read their names and descriptions in Turkish, English, Portuguese and Latin.

- **Link to clinical meaning.** Information cards and short animations show why the structures matter in pregnancy and birth.

- **Self-study and self-assessment.** Students can repeat the activities as often as they need, check their knowledge with recognition tasks and game tasks, and see their accuracy and time.

- **Support while learning.** The optional AI assistant answers anatomy questions in plain language and shows where each answer comes from, so students can check it against the course material.

### 2.3.2. For Instructors
- **Additional teaching material.** PelVR adds a 3D resource to existing lectures, textbooks and models. Instructors can use it for demonstration or let students use it on their own.

- **Visualisation of complex relationships.** Instructors can show layered structures and their relationships directly in 3D, which is difficult with slides and static models.

- **Activities aligned with learning outcomes.** Tasks and assessments follow the course learning outcomes, such as identifying pelvic bones and joints, pelvis types, pelvic diameters and pelvic floor muscles.

- **Overview of student progress.** Recorded accuracy and time give instructors a view of where students struggle.

- **Control over AI content.** The assistant uses only material that the instructor approves, so the instructor stays in charge of what students are told.

---

# 3. Target Users and Context

## 3.1. Users
PelVR has two user groups. Students use the system directly to learn and test themselves. Instructors use it as a teaching tool and, together with domain experts, check that its content is accurate. The characteristics below guide the design of the features in Section 4 and the user stories in Section 5.

### 3.1.1. Primary Users
The primary users are undergraduate nursing and midwifery students whose curriculum covers the anatomy of the pelvis, the pelvic floor and the mechanism of labour. They need to understand how the pelvic bones, joints and pelvic floor muscles relate to each other in three dimensions, recognise pelvis types and understand how these structures adapt during labour. Students usually have basic anatomy knowledge from lectures and 2D materials, but most have little or no experience with VR. The system should use simple controller actions and support short sessions.

### 3.1.2. Secondary Users
The secondary users are instructors in nursing and midwifery programmes. They can use PelVR as a supplementary material in lessons, introduce the system to students and supervise or guide their VR sessions. Together with domain experts, instructors also review the anatomical models, labels, learning tasks, assessment questions and animations to ensure that the content is accurate and aligned with course outcomes.

## 3.2. Usage Environment
**Physical setting:** PelVR is intended for use in university classrooms and in nursing and midwifery skills laboratories. Because users move through the virtual hospital by teleportation rather than by walking, only a small cleared area around each user is needed for standing use, and a chair is enough for seated use.

**Hardware:** The system runs on standalone Meta Quest headsets with their two hand controllers, so no PC or cable is required during normal use. All features work offline except the AI-powered Q&A (Section 4.8), which needs an internet connection. The headset view can be mirrored to a classroom screen so that an instructor or other students can follow what the user sees.

**Modes of use:** PelVR supports two modes of use: (1) individual self-study, in which a student explores, practises and takes assessments at their own pace, and (2) instructor supervised sessions, in which small groups take turns with the available headsets while the instructor guides them. Sessions are planned to last about 20–25 minutes to limit fatigue and cybersickness.

**Interaction:** Users interact through the VR controllers: pointing and pressing the trigger to select a structure or a menu item, holding the grip button to grab and move a structure and using the small joystick on the controller to jump to another spot in the room or to turn left and right. The same actions are used in every area of the virtual hospital so that students only need to learn them once.

**General usage flow:** A typical session follows the steps below:

**1.** The student puts on the headset and starts PelVR, arriving in the lobby of the virtual hospital.

**2.** A guide character welcomes the student, who enters a name with the virtual keyboard and learns the basic controls.

**3.** The student chooses an area from the lobby menu: the Anatomy Laboratory to explore the model, complete guided learning activities and watch pregnancy and childbirth animations; the Assessment Room to take an assessment; or the AI Q&A Room to ask the AI assistant questions.

**4.** The student completes the chosen activity and receives feedback.

**5.** The student returns to the lobby to choose another area or ends the session and removes the headset.


## 3.3. Assumptions and Constraints
### 3.3.1. Assumptions

**Availability of hardware:** Students utilizing virtual reality hardware (Meta Quest 2/3 or PCVR capable systems) will have compatible hardware to utilize the software, and sufficient physical space to engage in a safe interaction with the three-dimensional model environment. 

**Connectivity to network:** The vr client will operate in a stable internet or local area network (lan), to enable communication between the external python FastAPI backend and chromadb vector database. 

**Vr basic literacy:** Students will have basic knowledge of standard vr controller input functions (pointing, grabbing, menu navigation) or students will be able to quickly learn through the initial on boarding features provided. 

**Validated information base:** All anatomical textbooks, lecture materials, and clinical guideline information entered into chromadb is valid and up-to-date; peer reviewed; properly formatted and deployed. 

### 3.3.2. Constraints
**Budgetary constrictions of standalone mobile chip set based VR systems:** due to budgetary constraints associated with the number of polygons used in Blender mode modeling of the pelvic floor anatomy, there are significant limits placed on polygon counts, texture resolution, and draw call quantities that exist on these systems. These restrictions also limit the amount of natural language processing (nlp) and vector search processing that may occur on the headset itself. Therefore all nlp and vector search processes must be executed remotely at the FastAPI server.

**Real time interaction response times:** the real time interaction between the user and the system depends upon round trip time (rtt) of the network requests, speed of retrieval of vectors from chromadb, and latency of inference operations within the large language model (llm). If rtt's become too long, it could detract from user immersion while interacting with the virtual reality environment and create a sense of discomfort for the user. Asynchronous api calls and loading indicators should be utilized to inform users when responses may take longer than expected.

**Scope of educational content and medical liability:** the AI assistant system shall function solely as an educational study aid. The system shall be limited to the scope defined in the user prompts and vector retrieval thresholds to prevent providing clinical diagnoses, treatment plans, patient specific medical advice etc.

**Development timeline:** development of avatar animations, lip syncing and anatomical sub structures are subject to the academic semester timeline and available team resources.

---

# 4. Main Features

## 4.1. Virtual Environment and Navigation
PelVR provides an immersive virtual hospital environment specifically tailored for nursing and midwifery education. The virtual space is organized into distinct functional zones, including a central Lobby, an Anatomy Laboratory, an Assessment Room, and a dedicated AI Q&A Room. Upon entering the simulation, students start in the Lobby, where they can view orientation prompts, select learning modules, and navigate seamlessly between rooms using interactive portals or a wrist-mounted navigation menu. Clear spatial signage and intuitive visual indicators guide users throughout the facility, reducing cognitive load and allowing students to focus on anatomical learning rather than complex navigation. 

## 4.2. 3D Pelvic Anatomy Exploration

One of the main features of PelVR is an interactive 3D anatomical model. This model allows students to explore pelvic and pelvic floor anatomy in a virtual reality environment. Model will include pelvic bones, joints and pelvic floor muscles.

Anatomical structures will be as objects and layers. Students will be able to show and hide layers to examine structures. They will also can observe the model from different angles to understand their shapes, locations and spatial relationships.

The anatomical accuracy of the model will be checked by people who are experts in their field for ensuring suitability for use in education.


## 4.3. Anatomical Structure Interaction

Students will be able to interact directly with 3D anatomical model with using VR controllers. They can rotate, zoom in/out, and select individual anatomical structure separately.

They will also be able to grab the anatomical structure and move it to examine the model. Visual feedback will provided to when a structure is selected, it can be easily distinguished from the others. 

Students will also able to reset the model. These interactions will enable students to examine in detail anatomical structures and understand the relationships between them.


## 4.4. Labels and Information Cards

PelVR will have labels and information cards to help students obtain information about anatomical structures.

Students will be able to display short information, when select the anatomical structure, about its name, location and function of the relevant structure. Information cards will be designed, that they can easily read and understood, within a VR environment.

Anatomical terminology will provided in Turkish, English, Latin and Portuguese. Educational content will be based on teaching materials and approved by instructors.


## 4.5. Guided Learning Activities and Gamification
To transform passive observation into active learning, PelVR incorporates structured, curriculum-aligned learning tasks and gamified exercises. Depending on the selected learning objective, students are guided through interactive challenges such as locating specific pelvic floor muscles on the 3D model or reassembling disassembled anatomical components into their correct spatial positions like a 3D puzzle. Step-by-step on-screen prompts direct the learner throughout each task, while immediate visual and audio feedback confirms correct placements or gently corrects mistakes. This task-driven approach increases student engagement and reinforces retention.

## 4.6. Assessment and Feedback
PelVR includes a dedicated Assessment Room designed to evaluate students' anatomical knowledge in a practical, interactive manner. Instead of relying solely on text-based multiple-choice tests, the system prompts students to answer questions directly on the 3D model by identifying and selecting targeted anatomical structures. Throughout the assessment, the system provides clear right/wrong feedback and tracks key performance metrics, including task accuracy and completion time. At the end of each session, a comprehensive performance summary is displayed to the student, highlighting mastered topics and areas that require further review. 

## 4.7. Pregnancy and Childbirth-Related Anatomical Visualization
Beyond static anatomy, PelVR visualizes dynamic anatomical and biomechanical changes associated with pregnancy and childbirth. Through educational animations and simplified clinical scenarios, students can observe how the pelvic floor muscles stretch and adapt during pregnancy and fetal descent. The visualization also illustrates subtle movements of the pelvic bones and joints—such as nutation and counternutation at the sacroiliac joints and widening of the pubic symphysis—that facilitate childbirth. Providing a clear visual representation of these physiological adaptations bridges the gap between theoretical anatomy and clinical midwifery practice. 

## 4.8. AI-Powered Guide Avatar and Q&A
**Overview**

PelVR combines an avatar virtual guide in the scene with a RAG (Retrieval-Augmented Generation) pipeline to meet the need of moving from a passive 3D model inspection to an active guided learning experience. This module leverages a Python FastAPI backend and ChromaDB vector store to deliver contextual explanations of pelvic floor structures and answer user questions with trusted pelvic floor anatomical literature.

**Functional Requirements**

**FR-4.8.1 (Avatar Presence and States):** The Unity VR environment will display a 3D guide Avatar in the user's peripheral workspace, but not blocking a central view of the pelvic floor model. The avatar will smoothly move between simple animation poses: IDLE, Listening, Speaking, Pointing.

**FR-4.8.2 (Contextual Module and Structure Guidance):** Avatars shall pre-structure and offer short audio and textual introductions regarding spatial relationships and functional roles when a user enters a particular learning module, or clicks on a specific anatomical structure (e.g., levator ani, obturator internus, pudendal nerve, or pelvic ligaments).

**FR-4.8.3 (User Query Input):** During an active session, the system shall enable two different input methods for users to ask anatomical questions:

Voice Input: Recording participant voice with the microphone on the VR headset, converting voice to text (Speech-to-Text).

Text Input: Choose from common pre-programmed questions or input a custom question via a virtual keyboard on a floating UI panel, available in VR.

**FR-4.8.4 (RAG Backend Integration):** The Unity client shall asynchronously send an HTTP POST request to the FastAPI server upon submitting a user query that includes the text query and current session context (e.g., anatomical structure that is currently selected).

**FR-4.8.5 (Grounded Response Generation):** The FastAPI service shall ask chromadb to return the most relevant chunks of anatomical text and return a concise and accurate response that is strictly based on the returned context.

**FR-4.8.6 (Multimodal Response Delivery):** The answer shall be clearly displayed on a VR UI (virtual reality user interface) wrist panel or floated on the screen and optionally spoken using text-to-speech and synced to avatar speaking state.

**FR-4.8.7 (Confidence Threshold and Fallback):** If a user poses a question that is not addressed in the indexed medical texts, or one whose similarity score in ChromaDB is below the set threshold, the assistant should say it does not have any information on this topic, rather than make unverifiable claims.

## 4.9. Basic UI and Comfort Settings

To ensure accessibility and minimize VR-induced discomfort (cybersickness), PelVR provides a user-friendly interface paired with customizable comfort settings. The UI relies on clean, legible panels and ergonomic placement within the user's comfortable viewing zone. For movement and orientation, students can choose between continuous locomotion or comfort-focused options such as point-and-click teleportation and snap turning. Additionally, the environment supports seated usage with adjustable height calibration, enabling students to complete all exploration, puzzle, and Q&A activities comfortably regardless of physical space constraints or prior VR experience.

---

# 5. User Stories

## 5.1. Student User Stories

### US-S01 – Virtual Environment Navigation

**Role:** Student

**Goal:** Move around the virtual hospital and between its rooms in a simple and comfortable way.

**Benefit:** Students can reach the anatomy, learning and assessment areas without help and spend their time learning instead of figuring out the controls.

**Priority:** Must-have

**Acceptance Criteria:**

* AC1: The virtual hospital contains three clearly marked rooms and each room has a visible sign on its door.
* AC2: Every session starts in a starting lobby, where a menu shows each room's name.
* AC3: The student can reach any room from the main menu or from marked points in the environment, without any complicated action.
* AC4: The student can move through the virtual hospital by walking or by teleporting to a chosen spot, and can switch between the two at any time. Physical walking inside the play area is also supported, and the view follows the student's real movement.
* AC5: The student can only move to valid positions and cannot pass through walls, the floor or the 3D pelvic model, or leave the virtual hospital.
* AC6: When a room is entered, a progress indicator is shown during loading, and the student is never left in an empty or frozen view.
* AC7: The student can return to the starting lobby or open the main menu from every room with one action.
* AC8: Navigation works in both seated and standing mode, and all rooms and interactive objects can be reached in both.
* AC9: In a usability test, a new student reaches all rooms within the first-use tutorial, within the target time defined by the team.

### US-S02 – 3D Pelvic Model Exploration
**Role:** Student

**Goal:** Examining the 3D pelvic model from different angles

**Benefit:** Understanding the shapes, locations and spatial relationships of anatomical structures

**Priority:** Must-have

**Acceptance Criteria:**
* AC1: Student should be able to access the 3D pelvic model in the anatomy laboratory.
* AC2: Student should be able to examine the model by rotating it
* AC3: Student should be able to examine the model more closely by zooming in and out.

### US-S03 – Anatomical Layer Visibility

**Role:** Student

**Goal:** Showing and hiding individual the anatomical layers in the 3D pelvic model

**Benefit:** Examining the anatomical structures located under or behind other structures. Understanding the relationships between the layers

**Priority:** Must-have

**Acceptance Criteria:**
* AC1: Students should be able to access the visibility controls of the anatomical layers.
* AC2: Students should be able to display or hide anatomical layers independently of the other layers.
* AC3: Students should be able to make hidden layers visible without restart.

### US-S04 – Anatomical Structure Selection

**Role:** Student

**Goal:** Selecting the anatomical structures individually on the 3D pelvic model

**Benefit:** Distinguishing specific anatomical structures from others and examining them

**Priority:** Must-have

**Acceptance Criteria:**
* AC1: Student should be able to select visible anatomical structures individually using VR controllers.
* AC2: The system should provide visual feedback when an anatomical structure is selected.
* AC3: The student should be able to deselect the current selection or select another anatomical structure.

### US-S05 – Grab and Manipulate Structures

**Role:** Student

**Goal:** Grabbing and moving the anatomical structures in the 3D pelvic model

**Benefit:** Examining anatomical structures in more detail and understanding of their shapes.

**Priority:** Must-have

**Acceptance Criteria:**
* AC1: The student should be able to grab the anatomical structures using VR controllers.
* AC2: The student should be able to move and rotate the grabbed anatomical structure.
* AC3: The student should be able to release the grabbed anatomical structure

### US-S06 – Reset Model Position

**Role:** Student

**Goal:** Returning the 3D pelvic model and moved anatomical structure to initial positions.

**Benefit:** Re-examining the anatomical structures in right positions and continuing to examine the model

**Priority:** Must-have

**Acceptance Criteria:**
* AC1: The student should be able to access the reset option.
* AC2: The model must return to their initial position and orientation when the reset operation occurs
* AC3: The student should be able to continue interacting with the reset model without having to restart the application.

### US-S07 – View Labels and Information Cards

**Role:** Student

**Goal:** Viewing labels and information cards anatomical structures that related

**Benefit:** Learning the names, locations and functions of anatomical structures

**Priority:** Must-have

**Acceptance Criteria:**
* AC1: The student should be able to view the label and information card that selected anatomical structure
* AC2: The information card should include the name, location and function of the selected anatomical structure.
* AC3: Labels and information cards should be readable in the VR environment.
* AC4: The student should be able to open and close the information card and continue examining the anatomical model.

### US-S08 – Access Multilingual Terminology

**Role:** Student

**Goal:** Accessing anatomical terminology in different languages

**Benefit:** Learning the names of anatomical structures in different languages. Understanding the anatomical terminology used in educational materials.

**Priority:** Must-have

**Acceptance Criteria:**
* AC1: The student should be able to access anatomical terminology in Turkish, English, Latin and Portuguese.
* AC2: Anatomical terms should be correctly matched to the selected anatomical structure.
* AC3: The student should be able to view anatomical terms on information cards.


### US-S09 – Complete Guided Learning Activities

**Role:** Student

**Goal:** Complete guided learning tasks, such as finding a named structure or placing the pelvic floor muscles in their correct positions.

**Benefit:** Actively practise the course learning outcomes and get ready for the assessment.

**Priority:** Must-have

**Acceptance Criteria:**

* AC1: The student can see the list of available learning activities and start one from the Anatomy Laboratory.
* AC2: Each step of an activity displays an instruction that states what the student must do.
* AC3: In a "find the structure" task, selecting the requested structure is marked as correct; selecting any other structure is marked as incorrect and the student can try again.
* AC4: In the pelvic floor assembly task, a muscle released close to its correct position snaps into place and is marked as correct; a muscle released in a wrong position is marked as incorrect and can be placed again.
* AC5: When the activity is finished, a summary of points and completed steps is shown, and the student can repeat the activity or return to the Anatomy Laboratory.

### US-S10 – Access Assessment Mode

**Role:** Student

**Goal:** Enter the Assessment Room and start an assessment session.

**Benefit:** Test their knowledge of pelvic anatomy in a structured way, separately from free exploration.

**Priority:** Must-have

**Acceptance Criteria:**

* AC1: The student can reach the Assessment Room from the lobby menu.
* AC2: Before the session starts, an instruction screen shows the number of questions, the question types and how to answer.
* AC3: When the student starts the session, questions are presented one at a time from the reviewed question bank.
* AC4: Labels and information cards are not available while an assessment session is in progress.
* AC5: The student can leave the session at any time and return to the lobby; a session that was left early is shown as incomplete in the results.

### US-S11 – Answer Questions on the 3D Model

**Role:** Student

**Goal:** Answer assessment questions by pointing at and selecting structures directly on the 3D pelvic model.

**Benefit:** Show that they know where structures are in 3D, not only what they are called.

**Priority:** Must-have

**Acceptance Criteria:**

* AC1: For a "mark the structure" question, the question text is displayed and the 3D model is shown without labels.
* AC2: When the student points at a structure with the controller, that structure is highlighted before the answer is confirmed.
* AC3: The student can rotate the model to reach hidden structures before answering.
* AC4: The answer is recorded only after the student confirms the selection, and the system then moves to the feedback for that question.
* AC5: For a multiple choice question, the student can select exactly one option and confirm it as the answer.

### US-S12 – Receive Assessment Feedback

**Role:** Student

**Goal:** Receive feedback on each answer and see the result of the assessment session.

**Benefit:** Identify mistakes and weak topics to decide what to study next.

**Priority:** Must-have

**Acceptance Criteria:**

* AC1: Immediately after an answer is confirmed, the system shows whether it is correct or incorrect, using both colour and text.
* AC2: For an incorrect answer, the correct structure or option is highlighted together with a short explanation.
* AC3: For every question, the system records whether the answer was correct, the response time and the number of attempts.
* AC4: At the end of the session, the overall score, the results by topic and the total time are displayed.
* AC5: From the result screen, the student can review incorrect answers, start a new session or return to the lobby.

### US-S13 – View Pregnancy and Childbirth Animations

**Role:** Student

**Goal:** Watch animations that show how the pelvis and pelvic floor change during pregnancy and childbirth.

**Benefit:** Understand how bones, joints and pelvic floor muscles adapt during labour, which a static model cannot show.

**Priority:** Should-have

**Acceptance Criteria:**

* AC1: The student can select an animation from a list (e.g., sacrum and coccyx movement, passage of the fetal head through the pelvis, pelvic floor stretching).
* AC2: The student can play, pause and replay an animation and move forward or backward between its stages.
* AC3: The name of the current stage and the key structures are labelled during the animation.
* AC4: The student can view the animated model from different angles while the animation is paused or playing.
* AC5: In the simple scenario, at least one checkpoint question is asked and the student receives feedback on the answer.

### US-S14 – Receive Guidance from AI Avatar

**Role:** Student

**Goal:** Receiving clear visual and verbal guidance from the AI avatar while exploring the pelvic floor modules

**Benefit:** Navigating complex 3D anatomical structures and completing learning modules without feeling overwhelmed by information

**Priority:** Must-have

**Acceptance Criteria:**

* AC1: The avatar is rendered and scaled appropriately within the peripheral VR workspace without negatively impacting the frame rate.
* AC2: When an anatomical structure is selected or a new module is started, the avatar provides relevant contextual explanations.
* AC3: All avatar animations (idle, speaking, pointing) are properly synchronized with the audio narration and displayed text.


### US-S15 – Ask Questions to AI Assistant
**Role:** Student

**Goal:** Asking anatomical questions to the AI assistant during an active VR session

**Benefit:** Getting immediate, accurate answers grounded in verified medical literature without leaving the simulation

**Priority:** Must-have

**Acceptance Criteria:**

* AC1: Students should be able to submit questions using either VR headset voice input (Speech-to-Text) or the virtual UI panel.
* AC2: The Unity client successfully communicates with the FastAPI and ChromaDB backend to display a relevant answer within an acceptable response window.
* AC3: The assistant explicitly informs the user when a question falls outside its indexed medical database instead of providing unverified information.

### US-S16 – Adjust VR Comfort Settings

**Role:** Student

**Goal:** Adjust the comfort settings of the VR experience and take a break when needed.

**Benefit:** Students can study without discomfort such as motion sickness or eye strain, and can stop or reduce discomfort at any time.

**Priority:** Must-have

**Acceptance Criteria:**

* AC1: The settings menu can be opened from every room without leaving the current task, and settings can be changed during a session.
* AC2: The student can change at least the movement method, the turning method, the comfort option (for example, a reduced field of view while moving), the movement speed, the text size, the dominant hand and the volume.
* AC3: Default values favour comfort: the reduced field of view is on while walking, and turning is snap turning. The default movement method (walking or teleportation) is decided by the team after testing, and the student can change it in the first-use tutorial. 
* AC4: The student can choose seated or standing mode.
* AC5: A visible option lets the student pause and return to a calm neutral view at any time, and progress in the current task is kept.
* AC6: The application suggests a break after a session length defined by the team, and the student can dismiss the suggestion.
* AC7: Chosen settings are saved on the headset and applied automatically at the next start.
* AC8: The student can restore all settings to their default values with one action.


## 5.2. Instructor User Stories



### US-I01 – Guide Students During VR Sessions

**Role:** Instructor

**Goal:** Follow what a student is doing in VR and guide them during the session.

**Benefit:** Instructors can support students' learning and help them quickly when they are stuck, without wearing a headset or needing technical knowledge.

**Priority:** Should-have

**Acceptance Criteria:**

* AC1: The instructor can see the student's view on an external screen while the student is in the headset, using the headset's built-in casting or mirroring and no extra software.
* AC2: The instructor can give verbal guidance during the session, and the student can still hear it. The student can lower application sounds if they interfere.
* AC3: A one-page quick-start guide explains how to set up the headset, start a session, cast the view, choose a zone and end the session, and it includes steps for common problems such as lost tracking or a frozen view.
* AC4: The names of zones and functions are the same in the application, the tutorial and the guide.
* AC5: If the student feels unwell, the instructor can follow the guide to pause or stop the session, and the student's progress up to that point is kept.
* AC6: In a usability test, a new instructor can set up and run a short session using only the quick-start guide, without help from the development team.

### US-I02 – Demonstrate Anatomical Structures

**Role:** Instructor

**Goal:** Demonstrating anatomical structures to students using the 3D pelvic model

**Benefit:** Supplementing existing educational materials and explaining the relationships between anatomical structures more easily.

**Priority:** Should-have

**Acceptance Criteria:**
* AC1: The instructor should have access to 3D pelvic model
* AC2: The instructor should be able to use the model interactive features to demonstrate anatomical structures and layers.
* AC3: The instructor should be able to display anatomical labels and information cards during lessons.

---

# 6. Scope Boundaries

## 6.1. In Scope
PelVR's current version contains the following features and components:

**3D Pelvic Floor Visualization:** 3D models of female pelvic floor with bones, multiple layers of muscles, ligaments, nerves, and blood vessels modeled in Blender and optimized for Unity VR.

**Interactive Model Manipulation:** Core VR interactions such as grabbing, 360-degree rotation, scaling and resetting views, as well as hiding/isolating specific layers of anatomy.

**Anatomical Labeling and Inspection:** Interactive selection of structures to view names, attachments, inner- vations, and clinical relevance.

**AI Guide Avatar & RAG Q&A**: Embedded virtual assistant for guiding a user through modules and answering anatomical questions based on the domain, with FastAPI and ChromaDB.

**Self-Assessment Scenarios:** Basic interactive Identification prompts /(QUIZ) checkpoints to test the Spatial understanding of the students.

## 6.2. Out of Scope
The following items are not included in the scope of the current project to keep it centered on key education goals and on-track for completion:

**Surgical and Procedural Simulation:** In real-time simulation of soft tissue deformation physics, surgical cutting, suturing physics, bleeding simulation, or integrated specialized medical haptic gloves.

**Clinical and Diagnostic Applications:** Importing patient-specific DICOM/MRI/CT scans to be reconstructed in three dimensions or using the AI assistant to aid clinical decision making.

**Multi-User / Multiplayer Sessions:** Synchronous networked classrooms, voice chat with several students, or live classroom sessions with an instructor and students in VR.

**Full-Body Human Anatomy:** Anatomical regions not associated with the PF (e.g., complex of the upper or lower extremity, or thorax or cranial systems).

**Custom Curriculum Authoring Tool:** an independent web portal (or ChromaDB app) for students/teachers to upload their own 3D models, or to retrain the weights of the underlying LLM (admin changes at the backend level are currently implemented for changes in the ChromaDB documents).

## 6.3. Future Work

While the initial release of PelVR focuses on core anatomical visualization and AI-assisted Q&A, future iterations of the platform may expand to include the following capabilities:

**Multi-User Collaborative VR Classrooms:** Implementing networked multiplayer sessions that allow instructors to host live virtual anatomy labs, guide multiple students simultaneously, and share real-time annotations inside the VR environment.

**Dynamic Physiological and Biomechanical Simulations:** Integrating real-time animations of pelvic floor dynamics, such as muscle contractions, relaxation phases, and biomechanical responses during respiration or intra-abdominal pressure changes.

**Instructor Content Management Portal:** Developing a dedicated web-based dashboard that enables educators to upload new medical literature, manage ChromaDB knowledge collections, and customize self-assessment quizzes without requiring backend administration.

---

# 7. Use Case Model
<p align="center"> <img width="1000"alt="pelvr_use_case" src="https://github.com/user-attachments/assets/d815c102-5a65-4cd0-8448-b2923c288cff" /> <\p>

<p align="center">
  <strong>Figure 1. UML Use Case Diagram of the PelVR VR Learning System</strong>
</p>

---

# 8. Conclusion
The PelVR Software Requirements Specification provides a solid technical and functional basis for an interactive Virtual Reality platform for teaching Pelvic Floor Anatomy. The intricate and multi-layered spatial relationships between pelvic muscles, ligaments, and neurovascular structures are often hard for students to understand, particularly with the help of traditional 2D textbooks and static diagrams. Combining meticulously refined 3D models created with Blender 3D and Unity with the domain-specific RAG assistant developed using FastAPI and ChromaDB, PelVR not only provides hands-on spatial exploration but delivers instant, dependable academic assistance.

Explicit scope boundaries, realistic hardware constraints and structured requirements ensures that the development efforts are focused towards pedagogical accuracy and smooth VR performance. In the next stage of system design and implementation, this document will be the common point of reference for the team to create, test and deliver an effective educational system tool for medical and health sciences training.