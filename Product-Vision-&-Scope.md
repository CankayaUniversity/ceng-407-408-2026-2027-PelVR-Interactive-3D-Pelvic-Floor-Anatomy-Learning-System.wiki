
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


### 3.1.1. Primary Users


### 3.1.2. Secondary Users


## 3.2. Usage Environment


## 3.3. Assumptions and Constraints
### 3.3.1.Assumptions
Availability of hardware: students utilizing virtual reality hardware (Meta Quest 2/3 or PCVR capable systems) will have compatible hardware to utilize the software, and sufficient physical space to engage in a safe interaction with the three-dimensional model environment. 
Connectivity to network: the vr client will operate in a stable internet or local area network (lan), to enable communication between the external python FastAPI backend and chromadb vector database. 
Vr basic literacy: students will have basic knowledge of standard vr controller input functions (pointing, grabbing, menu navigation) or students will be able to quickly learn through the initial on boarding features provided. 
Validated information base: all anatomical textbooks, lecture materials, and clinical guideline information entered into chromadb is valid and up-to-date; peer reviewed; properly formatted and deployed. 

### 3.3.2. Restrictions
Budgetary constrictions of standalone mobile chip set based vr systems: due to budgetary constraints associated with the number of polygons used in Blender mode modeling of the pelvic floor anatomy, there are significant limits placed on polygon counts, texture resolution, and draw call quantities that exist on these systems. These restrictions also limit the amount of natural language processing (nlp) and vector search processing that may occur on the headset itself. Therefore all nlp and vector search processes must be executed remotely at the FastAPI server.

Real time interaction response times: the real time interaction between the user and the system depends upon round trip time (rtt) of the network requests, speed of retrieval of vectors from chromadb, and latency of inference operations within the large language model (llm). If rtt's become too long, it could detract from user immersion while interacting with the virtual reality environment and create a sense of discomfort for the user. Asynchronous api calls and loading indicators should be utilized to inform users when responses may take longer than expected.

Scope of educational content and medical liability: the AI assistant system shall function solely as an educational study aid. The system shall be limited to the scope defined in the user prompts and vector retrieval thresholds to prevent providing clinical diagnoses, treatment plans, patient specific medical advice etc.

Development timeline: development of avatar animations, lip syncing and anatomical sub structures are subject to the academic semester timeline and available team resources.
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


## 4.8. AI-Powered Guide Avatar and Q&A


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



###  **US-S16 – Ask Questions to AI Assistant**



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


## 6.2. Out of Scope


## 6.3. Future Work


---

# 7. Use Case Model

---

# 8. Conclusion
