
# 1. Overview

## 1.1. Purpose


## 1.2. Product Summary


---

# 2. Product Vision

## 2.1. Vision Statement


## 2.2. Problem and Opportunity


## 2.3. Value Proposition


### 2.3.1. For Students


### 2.3.2. For Instructors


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
General usage flow: A typical session follows the steps below:

**1.** The student puts on the headset and starts PelVR, arriving in the lobby of the virtual hospital.

**2.** A guide character welcomes the student, who enters a name with the virtual keyboard and learns the basic controls.

**3.** The student chooses an area from the lobby menu: the Anatomy Laboratory to explore the model, complete guided learning activities and watch pregnancy and childbirth animations; the Assessment Room to take an assessment; or the AI Q&A Room to ask the AI assistant questions.

**4.** The student completes the chosen activity and receives feedback.

**5.** The student returns to the lobby to choose another area or ends the session and removes the headset.

## 3.3. Assumptions and Constraints
### 3.3.1.Assumptions
**Availability of hardware:** students utilizing virtual reality hardware (Meta Quest 2/3 or PCVR capable systems) will have compatible hardware to utilize the software, and sufficient physical space to engage in a safe interaction with the three-dimensional model environment. 
Connectivity to network: the vr client will operate in a stable internet or local area network (lan), to enable communication between the external python FastAPI backend and chromadb vector database. 
Vr basic literacy: students will have basic knowledge of standard vr controller input functions (pointing, grabbing, menu navigation) or students will be able to quickly learn through the initial on boarding features provided. 
Validated information base: all anatomical textbooks, lecture materials, and clinical guideline information entered into chromadb is valid and up-to-date; peer reviewed; properly formatted and deployed. 

### 3.3.2. Constraints
**Budgetary constrictions of standalone mobile chip set based VR systems:** due to budgetary constraints associated with the number of polygons used in Blender mode modeling of the pelvic floor anatomy, there are significant limits placed on polygon counts, texture resolution, and draw call quantities that exist on these systems. These restrictions also limit the amount of natural language processing (nlp) and vector search processing that may occur on the headset itself. Therefore all nlp and vector search processes must be executed remotely at the FastAPI server.

**Real time interaction response times:** the real time interaction between the user and the system depends upon round trip time (rtt) of the network requests, speed of retrieval of vectors from chromadb, and latency of inference operations within the large language model (llm). If rtt's become too long, it could detract from user immersion while interacting with the virtual reality environment and create a sense of discomfort for the user. Asynchronous api calls and loading indicators should be utilized to inform users when responses may take longer than expected.

**Scope of educational content and medical liability:** the AI assistant system shall function solely as an educational study aid. The system shall be limited to the scope defined in the user prompts and vector retrieval thresholds to prevent providing clinical diagnoses, treatment plans, patient specific medical advice etc.

**Development timeline:** development of avatar animations, lip syncing and anatomical sub structures are subject to the academic semester timeline and available team resources.
---

# 4. Main Features

## 4.1. Virtual Environment and Navigation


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


## 4.6. Assessment and Feedback


## 4.7. Pregnancy and Childbirth-Related Anatomical Visualization


## 4.9. AI-Powered Guide Avatar and Q&A
**Overview**

PelVR combines an avatar virtual guide in the scene with a RAG (Retrieval-Augmented Generation) pipeline to meet the need of moving from a passive 3D model inspection to an active guided learning experience. This module leverages a Python FastAPI backend and ChromaDB vector store to deliver contextual explanations of pelvic floor structures and answer user questions with trusted pelvic floor anatomical literature.

**Functional Requirements**

**FR-4.9.1 (Avatar Presence and States): **The Unity VR environment will display a 3D guide Avatar in the user's peripheral workspace, but not blocking a central view of the pelvic floor model. The avatar will smoothly move between simple animation poses: Holding, Listening, Speaking, Pointing.

Avatars shall pre-structure and offer short audio and textual introductions regarding spatial relationships and functional roles when a user enters a particular learning module, or clicks on a specific anatomical structure (e.g., levator ani, obturator internus, pudendal nerve, or pelvic ligaments).

**FR-4.9.3 (User Query Input):** During an active session, the system shall enable two different input methods for users to ask anatomical questions:

Voice Input: Recording participant voice with the microphone on the VR headset, converting voice to text (Speech-to-Text).

Text Input: Choose from common pre-programmed questions or input a custom question via a virtual keyboard on a floating UI panel, available in VR.

**FR-4.9.4 (RAG Backend Integration):** The Unity client shall asynchronously send an HTTP POST request to the FastAPI server upon submitting a user query that includes the text query and current session context (e.g., anatomical structure that is currently selected).

**FR-4.9.5 (Grounded Response Generation):** The FastAPI service shall ask chromadb to return the most relevant chunks of anatomical text and return a concise and accurate response that is strictly based on the returned context.

**FR-4.9.6 (Multimodal Response Delivery):** The answer shall be clearly displayed on a VR UI (virtual reality user interface) wrist panel or floated on the screen and optionally spoken using text-to-speech and synced to avatar speaking state.

**FR-4.9.7 (Confidence Threshold and Fallback):** If a user poses a question that is not addressed in the indexed medical texts, or one whose similarity score in ChromaDB is below the set threshold, the assistant should say it does not have any information on this topic, rather than make unverifiable claims.

## 4.9. Basic UI and Comfort Settings

---

# 5. User Stories

## 5.1. Student User Stories

## 5.2. Instructor User Stories


### **US-S01 – Virtual Environment Navigation**


### **US-S02 – 3D Pelvic Model Exploration**
**Role:** Student

**Goal:** Examining the 3D pelvic model from different angles

**Benefit:** Understanding the shapes, locations and spatial relationships of anatomical structures

**Priority:** Must-Have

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


###  **US-S09 – Explore Pelvic Types and Diameters**


###  **US-S10 – Complete Guided Learning Activities**



###  **US-S11 – Access Assessment Mode**



###  **US-S12 – Answer Questions on the 3D Model**



###  **US-S13 – Receive Assessment Feedback**



###  **US-S14 – View Pregnancy and Childbirth Animations**



###  **US-S15 – Receive Guidance from AI Avatar**
Role: Student

Goal: Receiving clear visual and verbal guidance from the AI avatar while exploring the pelvic floor modules

Benefit: Navigating complex 3D anatomical structures and completing learning modules without feeling overwhelmed by information

Priority: Must-have

Acceptance Criteria:

AC1: The avatar is rendered and scaled appropriately within the peripheral VR workspace without negatively impacting the frame rate.

AC2: When an anatomical structure is selected or a new module is started, the avatar provides relevant contextual explanations.

AC3: All avatar animations (idle, speaking, pointing) are properly synchronized with the audio narration and displayed text.


###  **US-S16 – Ask Questions to AI Assistant**
Role: Student

Goal: Asking anatomical questions to the AI assistant during an active VR session

Benefit: Getting immediate, accurate answers grounded in verified medical literature without leaving the simulation

Priority: Must-have

Acceptance Criteria:

AC1: Students should be able to submit questions using either VR headset voice input (Speech-to-Text) or the virtual UI panel.

AC2: The Unity client successfully communicates with the FastAPI and ChromaDB backend to display a relevant answer within an acceptable response window.

AC3: The assistant explicitly informs the user when a question falls outside its indexed medical database instead of providing unverified information.


###  **US-S17 – Adjust VR Comfort Settings** 



### US-I01 Guide Students During VR Sessions (Berra)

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

**3D Pelvic Floor Visualization:** 3D models of female (and/or male) pelvic floor with high detail—bones, multiple layers of muscles, ligaments, nerves, and blood vessels modeled in Blender and optimized for Unity VR.

**Interactive Model Manipulation: **Core VR interactions such as grabbing, 360-degree rotation, scaling and resetting views, as well as hiding/isolating specific layers of anatomy.

**Anatomical Labeling and Inspection:** Interactive selection of structures to view names, attachments, inner- vations, and clinical relevance.

**AI Guide Avatar & RAG Q&A**: Embedded virtual assistant for guiding a user through modules and answering anatomical questions based on the domain, with FastAPI and ChromaDB.

**Self-Assessment Scenarios:** Basic interactive Identification prompts /(QUIZ) checkpoints to test the Spatial understanding of the students.

## 6.2. Out of Scope
The following items are not included in the scope of the current project to keep it centered on key education goals and on-track for completion:

**Surgical and Procedural Simulation:** In real-time simulation of soft tissue deformation physics, surgical cutting, suturing physics, bleeding simulation, or integrated specialized medical haptic gloves.

**Clinical and Diagnostic Applications:** Importing patient-specific DICOM/MRI/CT scans to be reconstructed in three dimensions or using the AI assistant to aid clinical decision making.

**Multi-User / Multiplayer Sessions: **Synchronous networked classrooms, voice chat with several students, or live classroom sessions with an instructor and students in VR.

**Full-Body Human Anatomy:** Anatomical regions not associated with the PF (e.g., complex of the upper or lower extremity, or thorax or cranial systems).

**Custom Curriculum Authoring Tool:** an independent web portal (or ChromaDB app) for students/teachers to upload their own 3D models, or to retrain the weights of the underlying LLM (admin changes at the backend level are currently implemented for changes in the ChromaDB documents).

## 6.3. Future Work


---

# 7. Use Case Model

---

# 8. Conclusion
The PelVR Software Requirements Specification provides a solid technical and functional basis for an interactive Virtual Reality platform for teaching Pelvic Floor Anatomy. The intricate and multi-layered spatial relationships between pelvic muscles, ligaments, and neurovascular structures are often hard for students to understand, particularly with the help of traditional 2D textbooks and static diagrams. Combining meticulously refined 3D models created with Blender 3D and Unity with the domain-specific RAG assistant developed using FastAPI and ChromaDB, PelVR not only provides hands-on spatial exploration but delivers instant, dependable academic assistance.

Explicit scope boundaries, realistic hardware constraints and structured requirements ensures that the development efforts are focused towards pedagogical accuracy and smooth VR performance. In the next stage of system design and implementation, this document will be the common point of reference for the team to create, test and deliver an effective educational system tool for medical and health sciences training.