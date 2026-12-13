## 1. Overview
 
### 1.1 Purpose and scope
 
This document describes how PelVR is built and why the main design choices were made. It is written for the project team, the academic advisor and the instructors who review the educational content, and it is the reference for implementation in CENG 408.
 
It covers the Unity application on the headset, the AI service, the data the system uses and stores, and how the system is deployed and run. The following are outside the scope of PelVR and of this document:
 
- Surgical or procedural simulation, soft-tissue physics and haptic devices
 
- Clinical or diagnostic use, including patient scans or patient data
 
- Multi-user or networked classroom sessions
 
- Anatomy outside the pelvis and pelvic floor
 
- A web portal for instructors to author content
 
### 1.2 System summary
 
PelVR is a virtual reality learning environment that helps nursing and midwifery students understand pelvic and pelvic floor anatomy in 3D. Students enter a virtual hospital on a standalone Meta Quest headset, explore a layered model of the pelvic bones, joints, pelvic floor muscles and organs, read terms in Turkish, English, Latin and Portuguese, complete guided learning activities and take assessments directly on the 3D model. Short animations show how the pelvis and pelvic floor change during pregnancy and birth.
 
The application is built in Unity with OpenXR and the XR Interaction Toolkit and runs entirely on the headset. An AI guide can be opened in any room: it answers anatomy questions using only instructor-approved course material, through a FastAPI service and a locally hosted Qwen model on a separate computer. PelVR supports existing teaching and does not replace lectures, physical models or cadaver-based learning.
 
### 1.3 Architecture goals
 
Seven goals shaped the architecture. Each later section refers back to them.
 
| **Goal**                   | **What it means in practice**                                                                                           | **Where it is addressed** |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Works offline              | Every learning feature runs on the headset; only the AI guide needs the network                                         | 2.1, 5.2                  |
| Comfortable in VR          | At least 72 FPS on Quest, teleport and snap turn by default, seated or standing use                                     | 3.1, 5.3, 6.7             |
| Content separate from code | Names, descriptions, activities and questions are data linked by structure ID, so instructors' changes need no new code | 3.5, 3.6, 6.3             |
| Loosely coupled modules    | Modules react to a shared *structure selected* event instead of calling each other                                      | 3.3                       |
| Trustworthy AI answers     | Answers come only from approved material, show their sources, and fall back to a fixed list when the service is down    | 4, 6.6                    |
| Privacy                    | No personal data leaves the headset; results are stored under anonymous codes                                           | 4.3, 5.4                  |
| Easy to extend             | New structures, questions or languages can be added without changing the application logic                              | 3.2, 3.6                  |
 
## 2. High-Level Architecture
 
### 2.1 Architecture diagram and main components
 
PelVR is a Unity application that runs entirely on a standalone Meta Quest headset. The only part that needs the network is the AI assistant, which calls a FastAPI service running on a separate computer, not on the headset, backed by a JSON knowledge base of course material and a locally hosted LLM (Qwen).
 
```mermaid
flowchart LR
  subgraph HS["Meta Quest headset (offline)"]
    XR["XR rig and scenes"]
    MOD["Anatomy model"]
    INT["Interaction layer"]
    ANI["Animation and scenarios"]
    LRN["Learning and assessment"]
    UI["UI and info cards"]
    AIC["AI client and avatar"]
    DATA[("Local data: content, results, settings")]
  end
  subgraph SRV["AI server (separate computer)"]
    API["FastAPI service"]
    KB[("JSON knowledge base")]
    LLM["Qwen LLM (local)"]
  end
  XR --> INT
  INT --> MOD
  ANI --> MOD
  INT -->|structure selected| UI
  INT -->|structure selected| LRN
  UI --> DATA
  LRN --> DATA
  AIC <-->|"question, language / answer, sources"| API
  API --> KB
  API --> LLM
```
 
The client modules do not call each other directly: the interaction layer publishes a *structure selected* event, and the UI, learning and assessment modules react to it (Section 3.3). If the AI service is unreachable, the AI client falls back to an offline list of approved answers, and nothing else is affected.
 
| **Component**           | **Responsibility**                                                                          | **Section** |
|-------------------------|---------------------------------------------------------------------------------------------|-------------|
| XR rig and scenes       | Rooms, scene loading, navigation, comfort settings                                          | 3.1         |
| Anatomy model           | Parts, layers, structure IDs, pivots, landmarks                                             | 3.2         |
| Interaction layer       | Rotate, zoom, select, grab, reset, layer toggles                                            | 3.3         |
| Animation and scenarios | Pregnancy and birth clips, scenario flow                                                    | 3.4         |
| Learning and assessment | Guided activities, Assessment Room, results                                                 | 3.5         |
| UI and info cards       | Design system, info cards, four languages                                                   | 3.6         |
| AI client and avatar    | Q&A panel, avatar, offline fallback                                                         | 3.7         |
| Local data              | Content table, question bank, results, settings                                             | 3.6, 5.4    |
| AI service              | FastAPI endpoint, retrieval from the JSON knowledge base, answers from the local Qwen model | 4           |
 
### 2.2 Key data flows
 
Four flows carry almost all of PelVR's data. Only the fourth leaves the headset.
 
1.  **Content loading.** At start-up the client loads the content data from local assets: structure IDs, names in four languages, descriptions, activity definitions and the question bank. Nothing is downloaded.
 
2.  **Selecting a structure.** The interaction layer detects which anatomical part the user selected and publishes its structure ID. The UI looks the ID up in the content data and shows the info card in the chosen language. Learning activities and assessment receive the same ID.
 
3.  **Recording results.** When the student confirms an answer, the assessment module creates a result record (question, correctness, response time, attempts) and writes it to local storage on the headset (Section 5.4).
 
4.  **Asking the AI assistant.** The AI client sends the question and the language to the FastAPI service. The service retrieves matching passages from its JSON knowledge base, generates an answer with the local Qwen model and returns it with its sources. If the service cannot be reached, the client shows answers from the offline list of approved questions.
 
## 3. Module Design in Unity
 
### 3.1 Scene structure, navigation and comfort
 
PelVR is a virtual teaching hospital in which each room is a separate Unity scene. The student starts in the Lobby, chooses a room, and can always return to the Lobby with one action.  
  
Scenes
 
| **Scene**       | **Purpose**                                                                                         | **Status**                 |
|-----------------|-----------------------------------------------------------------------------------------------------|----------------------------|
| Lobby           | Receptionist greets the student, name entry, room selection, short orientation                      | Exists                     |
| Anatomy Lab     | 3D pelvis and pelvic floor model, layers, labels, info cards, guided activities and animation clips | Greybox, waiting for model |
| Treatment Room  | Childbirth scenarios on the model, with stages and checkpoint questions (3.4)                       | Greybox                    |
| Assessment Room | Questions on the 3D model and multiple choice, feedback, score summary                              | Greybox, quiz starting     |
 
The AI assistant is not a separate room: the student can open it in any room (see 3.7).
 
**Main components**
 
| **Component**             | **Responsibility**                                                                                  |
|---------------------------|-----------------------------------------------------------------------------------------------------|
| SceneNames                | Keeps all scene names in one place                                                                  |
| SceneLoader + ScreenFader | Loads the next room in the background with a fade to black, so the student never sees a frozen view |
| GameState                 | Carries the session (student name, chosen room) between scenes; nothing is stored permanently       |
| RoomController            | Greets the student in each room and provides the Back to Lobby button                               |
| ComfortSettings (planned) | Holds the comfort settings and saves them on the headset                                            |
 
**XR rig.** The XR rig is the student's body in VR: the camera for the head and the two controllers for the hands. Every room uses the same ready-made rig from Unity's XR Interaction Toolkit, so the controls are the same everywhere. With it the student can point at buttons, select and grab objects, and move around.
 
**Navigation.** By default the student moves by teleporting: they point at a spot on the floor and jump there. They turn in small fixed steps (snap turn) instead of a smooth rotation. Both reduce motion sickness. The student cannot walk through walls or the model, and opens a room from the Lobby menu or through its door.
 
**Comfort settings.** Every room has a settings menu where the student can change how the app feels:
 
- how to move: teleport or walk with the joystick, and how fast
 
- how to turn: in steps or smoothly
 
- darker edges of the view while moving, which makes movement more comfortable (on by default)
 
- sitting or standing
 
- text size, left or right hand, and sound volume
 
The headset remembers these choices, so the student does not have to set them again next time (S16). The student can also pause at any time, and the app suggests a break after a long session.
 
### 3.2 Anatomical model and layer management
 
The anatomical model is one of the core components of PelVR. It is designed to consist of separate anatomical structures rather than a single, unified mesh. This allows students to examine the structures individually and observe the spatial relationships between them.
 
The project uses existing 3D anatomical models. In cases where the required structures cannot be obtained from existing sources, commercial models and AI assisted modeling tools may be used. Blender is used to prepare the models, adjust their scales and orientations and organize them before importing them into Unity.
 
The anatomical model is organized under a common parent object. The main anatomical groups are listed below:
 
- Pelvic bones
 
- Pelvic joints
 
- Pelvic floor muscles
 
- Ligaments
 
- Pelvic organs
 
A standardized naming system is used to identify individual anatomical structures and selectable regions. These names are used as structure IDs that link the model to information cards, learning activities, and questions. These IDs are independent of the selected language.
 
The layer management system has the following responsibilities:
 
- Independently displaying and hiding anatomical layers.
 
- Allowing multiple layers to be displayed together.
 
- Blocking the selection of hidden structures.
 
- Resetting the model to its default configuration.
 
In educational animations, appropriate pivot points and local coordinate systems are defined for moving anatomical parts so that they can function correctly. These structures are used to provide controlled movements. Free model manipulation in exploration mode is handled separately from the anatomical movements shown in the scenarios.
 
Anatomical landmarks are used to display specific pelvic diameters. These measurements are based on the model’s original anatomical scale and are not affected by whether the model is displayed larger or smaller during exploration.
 
Mesh simplification and Level of Detail (LOD) techniques are being evaluated to reduce rendering costs on VR headsets while preserving important anatomical details. Models, anatomical landmarks, and planned movements must be evaluated by experts to ensure their usability for educational purposes.
 
### 3.3 Interaction layer
 
The interaction layer turns controller input into actions on the anatomical model and tells the rest of the system which structure the student is working with. It is built on the XR Interaction Toolkit, so the same controls work in every room: point and press the trigger to select, hold the grip to grab.
 
| **Function**         | **How it works**                                                                                                                                                                        | **User story** |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| Rotate and zoom      | The student grabs the model root to turn it in any direction; zoom scales the model between set limits, with the thumbstick or a slider on the model panel                              | S02            |
| Layer visibility     | Each part belongs to a layer (bones, joints, ligaments, muscles, organs). A layer controller shows or hides all parts of a layer independently, without reloading                                  | S03            |
| Select and highlight | A ray interactor hovers and selects single parts. Hovered parts get an outline; the selected part keeps a distinct highlight until another part is selected or the selection is cleared | S04            |
| Grab and move        | A grabbed part can be moved and rotated freely and stays where it is released                                                                                                           | S05            |
| Reset                | Initial positions and rotations of the model and every part are stored at load time; reset restores them in one action                                                                  | S06            |
 
Every selectable part carries a small component with its structure ID and layer, as defined in the model pipeline (Section 3.2). When a part is selected, the interaction layer raises a *structure selected* event with that ID. The info cards, learning activities and assessment listen to this event instead of calling each other, so modules can be changed or removed without breaking the rest.
 
The layer also has two modes. In exploration mode, selection opens the info card. In assessment mode, labels and info cards are switched off (S10 AC4) and a selection is only recorded once the student confirms it (S11 AC4).
 
### 3.4 Animation and scenario management
 
**Animation clips and playback:** Pregnancy and birth changes are shown as predefined keyframe clips on the same part-based model used in the Anatomy Lab, so no separate animated asset is needed. Each clip moves only the parts that change, around the pivots set in the model pipeline (Section 3.2). Planned clips:
 
- Sacrum and coccyx movement (nutation and counternutation)
 
- Widening of the pubic symphysis
 
- Pelvic floor stretching during descent of the fetal head
 
Each clip is divided into named stages, and each stage lists the key structures to label while it plays. A playback controller offers play, pause, replay and step forward or back between stages (S13 AC2–AC3). The model stays interactive while a clip plays or is paused, so the student can rotate it and look from any angle (S13 AC4). Scenarios start a clip and jump to a stage through this controller, so scenario logic never touches the model directly.
 
A scenario plays the animation clips as a sequence of stages, stops at checkpoints to ask a question, and ends with a short summary (S13). The scenario part decides what plays and when; the clips themselves belong to the animation module.
 
**Scenario data.** Each scenario is defined as data, so new scenarios can be added without new code. A scenario is a list of stages, and each stage names:
 
- its title and short explanation in each supported language
 
- the animation clip, or part of a clip, to play
 
- the structures to label during the stage (same structure IDs as the model, see 3.2)
 
- an optional checkpoint question from the question bank (same format as 3.5)
 
Example: the "Birth: fetal head descent" scenario plays the pelvic floor stretching clip stage by stage. As the fetal head moves down through the pelvis, the stretching pelvic floor muscles are labelled, and a checkpoint question asks which muscle is stretched the most.
 
**Scenario flow**
 
1.  Introduction: title, number of stages and controls.
 
2.  Stage plays: the clip runs and the stage title and labels are shown. The student can pause, replay, go to the next or previous stage, and rotate the model.
 
3.  Checkpoint: playback stops and a question appears; the answer is checked in the same way as in the Assessment Room.
 
4.  Feedback: correct or incorrect with a short explanation; the stage can be replayed.
 
5.  Summary: completed stages, checkpoint results and time; the student can repeat or return.
 
**Link to the animation module.** A ScenarioRunner component only asks the playback controller to play, pause or jump to a part of a clip, and is told when that part ends. Clips can therefore be remade without changing scenarios, and scenarios can be reordered without touching clips. Checkpoint results are recorded like assessment answers (5.4). Scenarios run in the Treatment Room.
 
### 3.5 Learning activities and assessment
 
Activities and questions are defined as data, not code. Each one refers to anatomical parts only by structure ID, so instructors' reviewed content can be added or changed without touching the Unity scripts.
 
**Guided learning activities (S09).** An activity is a list of steps. Each step has an instruction text and a target, and gives instant visual and audio feedback.
 
| **Activity type**            | **Target**                        | **How it is checked**                                                                                                                                                  |
|------------------------------|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Find the structure           | One structure ID                  | The selected ID is compared with the target; a wrong selection is marked and the student tries again                                                                   |
| Pelvic floor assembly puzzle | A muscle and its correct position | A muscle released within a set distance and angle of its correct position snaps into place and is marked correct; otherwise it is marked wrong and can be placed again |
 
At the end, a summary shows points and completed steps, with options to repeat the activity or return to the Anatomy Lab.
 
**Assessment session (S10–S12).** The Assessment Room runs a session in four stages:
 
1.  **Instructions:** number of questions, question types and how to answer.
 
2.  **Questions, one at a time** from the reviewed question bank. A *mark the structure* question shows the model without labels; the student points, sees the highlight, rotates if needed and confirms. A *multiple choice* question accepts exactly one option.
 
3.  **Feedback after each answer:** correct or incorrect in colour and text; for a wrong answer the correct structure or option is highlighted with a short explanation.
 
4.  **Summary:** overall score, results by topic and total time, with options to review mistakes, start again or return to the lobby.
 
Each question in the bank has an ID, a type, a topic tag, the question text in each language, the target structure ID or options, and an explanation. The topic tag is what makes results by topic possible. A session left early is saved as incomplete (S10 AC5).
 
### 3.6 UI layer, content mapping and localization
 
**UI design system:** All panels follow the PelVR VR UI design system: one set of panel, button, card and typography styles, sized for reading at arm's length in a headset. Shared components (panels, buttons, info cards, feedback banners, progress and summary screens) are reused by the lobby, the Anatomy Lab, the guided learning activities, the Treatment Room, the Assessment Room and the AI Q&A panel, so every room looks and behaves the same.
 
**Where the UI sits:** Room-specific panels are world-space panels placed in the student's comfortable viewing zone. Actions needed everywhere (return to lobby, settings, language) are on a wrist menu that opens with one button. Text is rendered with TextMeshPro, using a font that covers Turkish and Portuguese characters.
 
**Content table:** One content table, keyed by structure ID, holds everything shown about a structure:
 
| **Field**                                      | **Example**                                 |
|------------------------------------------------|---------------------------------------------|
| Structure ID                                   | the ID used on the model part (Section 3.2) |
| Layer                                          | muscles                                     |
| Name in Turkish, English, Latin and Portuguese | four separate fields                        |
| Location and function                          | short text per language                     |
| Pregnancy and birth note                       | optional, links the structure to labour     |
 
**Content Mapping and Localization**
 
The anatomical model and educational content are linked to each other through the structure IDs described in Section 3.2. Each ID is associated with anatomical names, brief descriptions, and functional information.
 
At runtime, content mapping follows these steps:
 
- The interaction layer identifies the structure ID associated with the selected structure.
 
- The content management system retrieves the appropriate educational content in the selected language.
 
- The user interface displays the name and description of the selected structure.
 
The use of the same structure IDs in learning activities and assessment questions ensures consistency across different modules.
 
PelVR supports anatomical terms in Turkish, English, Latin, and Portuguese. The content associated with the same structure ID changes as the displayed language changes. This ensures that the 3D model and interaction logic remain unchanged.
 
| **Structure ID (example)** | **English** | **Turkish** | **Latin**   | **Portuguese** |
|----------------------------|-------------|-------------|-------------|----------------|
| sacrum                     | Sacrum      | Sakrum      | Os sacrum   | Sacro          |
| coccyx                     | Coccyx      | Koksiks     | Os coccygis | Cóccix         |
| ilium                      | Ilium       | İlium       | Os ilium    | Ílio           |
| pubis                      | Pubis       | Pubis       | Os pubis    | Púbis          |
 
*Example mapping of anatomical structures to multilingual terminology.*
 
### 3.7 AI avatar in the client
 
The user is greeted by an avatar in the VR environment, and this avatar assists the user in several areas. Our reason for using artificial intelligence in the VR environment stems from our desire to make our educational environment more interactive and to create a character with whom the user can communicate via speech-to-text. This way, the user won’t have to figure things out on their own; they can communicate with the avatar, understand concepts with its help, and receive guidance.
 
#### 3.7.1 Question and answer
 
Nursing students will ask an AI avatar questions they have about this specific field and learn new information from the answers they receive. Using the RAG system, we will minimize hallucinations in the AI’s health-related responses, ensuring that students learn from accurate information. We will opt for an AI product that can be used locally to avoid usage limits and financial issues.
 
#### 3.7.2 Lesson delivery
 
Our avatar will contribute to student learning by delivering lessons in an interactive manner. Using the speech-to-text feature, it will be able to receive questions from students and answer them within the context of the educational material. The explanation and evaluation of incorrect answers given in the Assessment Room will also take place during this lesson segment. In this way, students will be able to address their gaps in knowledge, and the process will proceed in an interactive manner.
 
#### 3.7.3 Review of incorrect answers
 
The user will answer questions derived from the learning materials in an Assessment Room, and any incorrectly answered questions will be analyzed by artificial intelligence. Based on the results of this analysis, the course content section will explain to the user the areas where they need improvement.
 
## 4. AI Service and API
 
### 4.1 Endpoints
 
Our Unity VR client communicates with a Python FastAPI backend via the HTTP protocol using the JSON data which is created by us. Our service offers the /ask endpoint, which accepts users’ questions and contextual metadata from the active VR session, and returns anatomical explanations based on factual information.
 
**Request Parameters (POST /ask)**
 
| **Field** | **Type** | **Required** | **Description**                                                                    |
|-----------|----------|--------------|------------------------------------------------------------------------------------|
| question  | string   | Yes          | The natural-language query entered or spoken by the student in the VR environment. |
| language  | string   | No           | Preferred output language code (en, tr, la, or pt), defaulting to English (en).    |
 
**Response Parameters (200 OK)**
 
| **Field** | **Type**        | **Description**                                                                                                                    |
|-----------|-----------------|------------------------------------------------------------------------------------------------------------------------------------|
| answer    | string          | Concise, VR-readable anatomical explanation generated strictly from retrieved course materials.                                    |
| sources   | array\[string\] | List of verified reference titles or URLs corresponding to the retrieved text chunks.                                              |
| in_scope  | boolean         | Indicates whether the question falls within the approved pelvic anatomy curriculum (true) or was declined as out-of-scope (false). |
 
**Error Responses and Timeout Handling**
 
| **Status Code / Condition** | **Cause**                                                          | **System Behavior**                                                                                                   |
|-----------------------------|--------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| 400 Bad Request             | Empty question string or malformed JSON payload.                   | Returns a validation error message; VR client prompts the user to re-enter the query.                                 |
| 422 Unprocessable Entity    | Missing required fields or invalid data types in the request body. | FastAPI automatically rejects the request with field-level diagnostic details.                                        |
| Request Timeout (\> 15s)    | Inference latency exceeds the VR interaction threshold.            | Unity aborts the pending HTTP request to prevent UI freezing and displays a cached fallback response or retry prompt. |
 
### 4.2 RAG architecture
 
Instead of complicating and slowing down operations by setting up an external database, we store the necessary information in JSON files to facilitate data communication. The JSON files are loaded into memory when the application starts. This approach helps keep the system lightweight.
 
- **Chunking and Indexing:** We extracted key information from the websites that is provided by our partner university and we saved it in JSON format. Here, we store the data along with its metadata using TF-IDF vectorization (scikit-learn) for fast cosine similarity matching.
 
- **Retrieval and Similarity Threshold:** When a query is received it is converted into a query vector. Cosine similarity scores are calculated with all indexed segments, and the texts with the highest scores are selected. A minimum similarity threshold of 0.05 filters out irrelevant texts; if no segment meets this threshold, the system skips the content generation phase and immediately returns \`in_scope: false\`.
 
- **LLM Selection:** A locally hosted Qwen model is used to generate responses. Qwen was selected because firstly it operates entirely offline without external API rate limits, and it runs on a separate computer, not on the headset, so it does not compete with the VR simulation for memory. Secondly, it reliably applies strict system-level foundational principles without relying on external medical assumptions.
 
### 4.3 Security and privacy
 
**Server-Side Credential Isolation:** If any administrative tokens or service credentials are required by backend components they remain isolated in the Python environment. They are never embedded in the Unity client build or exposed to the headset.
 
**Zero Personal Data Transmission:** The system operates without user account informations or biometric tracking. Requests consist only anatomical questions and language preferences. Thus, no personal data or student performance record is retained during question-and-answer sessions.
 
**Strict Curriculum Grounding:** The system explicitly prevents our AI language model from relying solely on its parametric pre-training data or making assumptions beyond the provided JSON data. When the similarity threshold check and the \`in_scope\` flag are combined, this restriction prevents medical hallucinations and ensures that all generated responses align with materials approved by the trainer.
 
## 5. Deployment and Runtime
 
### 5.1 Runtime setup and dependencies
 
PelVR is installed on a Meta Quest headset and runs on the headset itself, with no PC or cable. The Quest's operating system is based on Android, so Unity builds PelVR as an Android app. Only the AI assistant needs the network connection, to reach a separate server.
 
**What the app is built with**
 
| **Part**    | **Choice**                                                                                   |
|-------------|----------------------------------------------------------------------------------------------|
| Headset     | Meta Quest                                                                                   |
| Game engine | Unity 6 (6000.6.9f1); the whole team uses exactly this version                               |
| Graphics    | Universal Render Pipeline (URP), Unity's lighter graphics setup for mobile and VR            |
| VR support  | OpenXR and XR Interaction Toolkit                                                            |
| Text        | TextMeshPro, with a font that shows all four languages (Turkish, English, Latin, Portuguese) |
 
**AI server.** The AI assistant runs on a separate Python server (FastAPI with a locally hosted Qwen language model, see section 4). The model runs on that computer, not on the headset, and no passwords or keys are stored on the headset.
 
**Settings.** The question bank and anatomy content are packaged inside the app. The comfort settings are saved on the headset. The AI server address is kept in one settings file in the project, so it can be changed without editing code.
 
**Installing on the headset.** Developer Mode is turned on in the Meta Horizon phone app and the headset is connected to a computer with a USB cable. Unity then builds the app and installs it on the headset with Build and Run (see 5.3).
 
### 5.2 Offline and online operation
 
Everything in PelVR works offline except the AI Q&A. Scenes, the 3D model, labels, info cards, animations, scenarios, the question bank and assessment logging are all packaged in the build or stored on the headset, so a lesson can run in a lab with no network connection.
 
| **Feature**                                    | **Needs a network?** | **Where its data lives**                                       |
|------------------------------------------------|----------------------|----------------------------------------------------------------|
| Lobby, navigation, comfort settings            | No                   | Build, PlayerPrefs                                             |
| Anatomy Lab: model, layers, labels, info cards | No                   | Build (prefabs, ScriptableObjects)                             |
| Treatment Room: scenarios and animations       | No                   | Build                                                          |
| Assessment Room and results                    | No                   | Question bank in StreamingAssets, results on the headset (5.4) |
| AI avatar answers (AI Q&A)                     | Yes                  | AI service (section 4)                                         |
 
**When the AI service is slow or unreachable.** The client never blocks the scene while it waits for an answer:
 
- The request is sent asynchronously; the avatar shows a thinking state and the panel shows a loading indicator.
 
- After a timeout (15 s, see section 4.1) or a network error the panel shows a clear message, for example “The assistant can't be reached right now. You can keep studying, or try again.”, with a Try again button.
 
- If the headset is offline the assistant switches to the offline approved Q&A list (section 4.1), so the student can still read instructor-approved answers to common questions.
 
- The rest of the room stays usable while the AI is unavailable, and an AI failure never stops a lesson or an assessment.
 
The client checks the network state before sending to show the offline message at once instead of waiting for a timeout.
 
### 5.3 Performance budget and builds
 
PelVR must run at 72 frames per second or more on the headset; Meta sets this as the minimum for Quest apps. To reach it, we limit how much each room asks the headset to draw. Our limits are a little lower than Meta's recommendations for Quest 2, so there is room left for the interface, animations and the AI avatar.
 
In each room we aim for at most 150 draw calls and 500,000 triangles per frame. We keep within these limits by:
 
- **Baked lighting:** light and shadows in the rooms are calculated once in Unity, not live on the headset.
 
- **LOD (level of detail):** the anatomy model and large objects use simpler versions when they are far from the student.
 
- **Fewer draw calls:** objects that do not move, and repeated objects such as chairs and beds, are drawn together.
 
- **Showing only what is needed:** hidden layers of the model are turned off, and only one room is loaded at a time.
 
**Profiling on the device.** From sprint S5 every room is checked on a Quest build each sprint with the Unity Profiler and Frame Debugger (connected over USB) and the OVR Metrics Tool overlay. A room that misses 72 FPS is fixed before new features are added to it.
 
**Build process.**
 
1.  In Unity, *File \> Build Profiles \> Android*, with all room scenes in build order.
 
2.  IL2CPP, ARM64, OpenXR with the Meta Quest feature group; Project Validation shows no errors.
 
3.  Build and Run to a headset in Developer Mode, or install the APK with Meta Quest Developer Hub.
 
4.  A short device test (each room opens, teleport, UI, 72 FPS) before each sprint review and demo.
 
5.  APKs are named with version and date and shared on Drive.
 
### 5.4 Assessment data storage and logging
 
Assessment and activity results are stored only on the headset, as JSON files in the application's persistent data folder. They are never sent to the AI service or any other server, so recording works offline.
 
| **Field**           | **Description**                                               |
|---------------------|---------------------------------------------------------------|
| Participant code    | Anonymous code entered or generated at the start of a session |
| Session ID and date | One record per assessment or activity session                 |
| Question or step ID | Links back to the question bank or activity definition        |
| Topic               | Topic tag of the question, used for results by topic          |
| Correct             | Whether the confirmed answer was correct                      |
| Response time       | Seconds from showing the question to confirming               |
| Attempts            | Number of tries before the correct answer                     |
| Completed           | False if the student left the session early                   |
 
**Anonymity (KVKK):** Results are stored under the participant code, never under a name. The name typed during onboarding is used only for greeting the student in the app and is not written to the result files. Codes are matched to pre- and post-test results on paper by the research team, following the pilot study's ethics approval.
 
**Export:** For the pilot study, result files are copied from the headset to a computer over USB and deleted from the headset afterwards.
 
## 6. Design Decisions
 
### 6.1 Why a modular hospital-based environment
 
**Decision:** PelVR is a virtual teaching hospital with a Lobby and separate rooms, and each room is its own Unity scene.
 
- *Other options:* one large scene with all areas; a model floating in an empty space with menus only; one open hospital without separate rooms.
 
- *Why:*
 
  - Nursing and midwifery students already learn in skills labs and hospitals, so a hospital makes the purpose of each room clear and links anatomy to clinical practice.
 
  - Each room has one job (explore, practise a case, assess), so free study is kept apart from the test and labels can be hidden during assessment (S11).
 
  - Each team member can work on a different room at the same time without overwriting each other's work.
 
  - Only one room is loaded at a time, which helps the headset hold 72 FPS (5.3).
 
  - A new room can be added later without changing the existing ones.
 
- *Cost:* moving between rooms needs a short loading time, which is hidden by a fade to black. Objects used in several rooms must be built once and shared.
 
### 6.2 Why layer-based anatomical models
 
The project uses a layered anatomical model instead of a single unified mesh or separate models for each anatomical category. This approach provides more flexibility while maintaining spatial relationships between anatomical structures.
 
Key reasons:
 
- Anatomical structures can be selected and examined independently.
 
- Multiple anatomical layers can be displayed together to help students understand the spatial relationships between structures.
 
- The same model can be reused in learning activities, assessment tasks, and anatomical animations.
 
- Individual anatomical structures can be updated or new structures added without having to modify the whole model
 
This approach, while requiring additional work in model preparation and management, better supports PelVR’s interactive learning objectives.
 
### 6.3 Why separate educational content from application logic
 
In this project, anatomical terms, their descriptions, and assessment questions will not be embedded within the application logic. Instead, educational content will be stored separately from Unity scripts.
 
Key reasons:
 
- Educational content can be updated or corrected without changing the application logic.
 
- Anatomical terms and descriptions in different languages are easier to manage.
 
- The same content can be reused across different learning modules and assessment activities.
 
- New anatomical structures and educational content can be added with minimal code changes.
 
- Locally stored content ensures that core learning and assessment functions work offline.
 
This approach improves maintainability and reduces content duplication. It also makes it easier to update educational materials based on feedback from instructors.
 
### 6.4 Why predefined anatomical animations instead of simulation
 
**Decision:** pregnancy and birth changes are shown as predefined keyframe clips on the part-based model, divided into stages the student can step through.
 
| **Alternative**                                    | **Why it was not chosen**                                                                                      |
|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Real-time soft-body simulation of the pelvic floor | Too heavy for a standalone Quest at 72 FPS, hard to validate, and explicitly out of scope (Product Vision 6.2) |
| Pre-rendered videos                                | Cannot be rotated or viewed from other angles, and do not reuse the interactive model                          |
 
**Reasons:**
 
- Experts can review each clip stage by stage, so the movement shown is anatomically correct rather than an uncontrolled simulation result.
 
- Keyframe animation runs cheaply on the headset.
 
- Stages match how the topic is taught, so they can carry labels and checkpoint questions.
 
- The clips reuse the same model and part IDs as the Anatomy Lab, so info cards and selection still work during playback.
 
### 6.5 Why interactive 3D assessment
 
**Decision:** most assessment questions are answered by selecting the structure directly on the 3D model; multiple choice is kept for questions that are not about location.
 
| **Alternative**           | **Why it was not chosen**                                            |
|---------------------------|----------------------------------------------------------------------|
| Text-only multiple choice | Tests whether students know a name, not where the structure is in 3D |
| 2D image labelling        | Brings back the flat view that PelVR is meant to replace             |
 
**Reasons:**
 
- The course learning outcomes are spatial: identifying bones, joints and pelvic floor muscles in position.
 
- Answering on the model tests exactly what the system teaches, and matches the knowledge test used in the pilot study.
 
- It reuses the interaction layer and structure IDs from the Anatomy Lab, so no separate assessment interface is needed.
 
- Response time and attempts are measured on the same actions the student practised, which makes the results comparable across sessions.
 
### 6.6 Why RAG-based AI assistance, and why it is optional with a fallback
 
Regular language models pull answers from massive, unfiltered training data, which is risky in medical education because they can easily make up details or mix up anatomical terms. Using a Retrieval-Augmented Generation (RAG) setup avoids this by tying every answer directly to the instructor-approved pelvic anatomy texts in our local JSON files. Instead of guessing, the system searches those verified passages first and tells the local Qwen model to rely only on what it finds there, attaching the exact source name and flagging questions that sit outside our course scope.  
  
Even though this Q&A feature adds a lot of value, we decided to keep it optional and separate from the main simulation rather than making the whole app depend on it. Running a language model at the same time as a 3D VR environment takes up heavy memory and processing power, which can slow things down on standalone headsets or standard laptops. Keeping the AI decoupled guarantees that core tasks like inspecting the 3D pelvis, toggling muscle layers, and taking quizzes always run smoothly without frame drops or motion sickness. On top of that, having an automatic fallback to a static offline Q&A list means students still get reliable answers even if the AI server is turned off, loses connection, or responds too slowly during a lab session.
 
### 6.7 Performance and VR comfort decisions: standalone Quest, teleport and snap turn by default
 
**Decision 1: PelVR runs on its own on a Meta Quest headset, using OpenXR.**
 
- *Other options:* a headset connected to a powerful PC; a normal 3D app on a computer or tablet; Meta's own SDK instead of OpenXR.
 
- *Why:* the headset works without a PC or cable, so it is easy to use in a classroom or lab and to pass from one student to the next. Quest is the most common and affordable VR headset. OpenXR is a shared standard, so the same project can also run on a PC headset if needed.
 
- *Cost:* the headset is less powerful than a PC, so the rooms and the model must stay light (see 5.3). It also cannot run an AI model, so the AI runs on a separate server.
 
**Decision 2: teleport and snap turn are the default ways to move.**
 
- *Other options:* moving and turning smoothly with the joystick; moving only by walking in the real room.
 
- *Why:* most students have never used VR. Smooth movement in VR often causes motion sickness, and the literature review points to this. Walking only does not work in small classrooms or for seated students.
 
- *Cost:* teleporting feels less natural, so students can switch to smooth movement in the comfort settings (3.1). The final default will be chosen after the first user tests.
 
**Decision 3: the app can be used sitting or standing, in short sessions.**
 
- *Other options:* standing use only; no time limit on sessions.
 
- *Why:* every room and object can be reached from a chair, which is more comfortable and more accessible. Sessions are planned for 20–25 minutes, and the app suggests a break to prevent tired eyes and discomfort.
 
**Decision 4: the app always runs at 72 FPS or more, and fades to black between rooms.**
 
- *Other options:* a lower frame rate with more detailed models; switching rooms with a hard cut instead of a fade.
 
- *Why:* a stuttering or frozen image is one of the main causes of discomfort in VR. 72 FPS is Meta's minimum for Quest apps, and the fade means the student never sees a frozen screen while a room loads.
 
## 7. Risks and Limitations
 
This section lists the main limitations and risks of PelVR within the current project scope.
 
### 7.1 Technical and hardware limitations
 
PelVR is designed for individual use with standalone VR headsets. While this keeps the system simpler, it also limits certain educational use cases. The processing power and memory limitations of VR headsets also affect the complexity of the anatomical models and the virtual environment.
 
Key limitations:
 
- Lack of support for multi-user or shared sessions.
 
- Lack of a dedicated control panel for the instructor within the application.
 
- Limited number of VR headsets available for classroom use.
 
- Limited hardware coverage beyond the target VR headset.
 
- Complex anatomical models and large Unity assets can increase loading times, memory usage, and rendering costs.
 
- VR use may cause discomfort or cybersickness in some users.
 
Practical implications:
 
- The application is designed for individual learning, guided demonstrations, and small classroom sessions.
 
- Anatomical models and virtual environments must be optimized to achieve the target frame rate of 72 FPS.
 
- Transferring the application to different VR devices may require additional XR configuration and performance testing.
 
- User comfort should be considered when designing interactions and training sessions.
 
### 7.2 Anatomical accuracy and model limitations
 
Providing anatomically accurate 3D models suitable for interactive VR use is one of the key challenges facing PelVR.
 
Key limitations and risks:
 
- Model availability: Existing anatomical models may not cover all the structures required.
 
- Anatomical accuracy: Models obtained from different sources or created using AI-assisted tools may contain anatomical inconsistencies.
 
- Model complexity: Mesh optimisation may result in the loss of important anatomical details.
 
- Animation limitations: Predefined animations represent simplified anatomical changes rather than a comprehensive biomechanical simulation.
 
- Licensing and cost: Model licences and availability costs may limit the selection and distribution of assets to be used.
 
Approach to mitigating risks:
 
- Use validated anatomical references during model preparation.
 
- Obtain experts' evaluation of anatomical models and animations.
 
- Preserve important anatomical details during optimisation.
 
- Review model licences and retain the necessary source attribution information.
 
### 7.3 AI-related risks
 
The AI assistant supports the study of anatomy but presents certain risks because it depends on a separate AI server and on the answers it generates.
 
Key risks:
 
- Response quality risk: Generated responses may contain incorrect, incomplete or unsupported information that is not grounded in the approved learning material.
 
- Availability risk: Network or server errors may disrupt AI-assisted learning.
 
- Latency risk: Long response times may negatively impact the user experience.
 
- Cost risk: Running the AI server needs a computer with enough memory, and a hosted service would add usage costs.
 
- Privacy risk: User questions or voice inputs may contain personal information.
 
Approach to mitigating risks:
 
- Use instructor approved educational materials as the knowledge source for the RAG system.
 
- Provide source references and avoid unsupported or irrelevant responses.
 
- Evaluate generated responses using test questions reviewed by experts.
 
- Keep core VR functions independent of the AI service and provide an offline alternative in the form of an approved list of questions and answers.
 
- Minimize the transfer of personal data.
 
## 8. Conclusion
 
PelVR is a Unity-based VR education application for nursing and midwifery students. Its main goal is to help students understand the anatomy of the pelvis and pelvic floor through interactive 3D exploration. The system is structured around a virtual hospital environment. Within this environment, there are four rooms: a Lobby, an Anatomy Lab for exploration and learning activities, a Treatment Room for scenarios, and an Assessment Room. The AI assistant can be used in any room.
 
The layered anatomical model allows students to examine anatomical structures individually. This model also allows students to observe the spatial relationships between structures, visualise pelvic diameters and examine specific anatomical changes associated with pregnancy or childbirth. Learning activities and 3D assessment tasks are designed to encourage active learning while multilingual educational content is managed in a separate flow, independent of the application logic.
 
Additional learning support for students is provided via an artificial intelligence assistant. This assistant operates through a RAG based system that uses materials approved by instructors.
 
Structurally, the core VR learning functions are separated from the network-based AI service. This allows the core educational functions to be used in an offline environment as well. The modular structure makes the project manageable within the scope of a final-year project. It also allows for future content updates, system improvements and the addition of new educational activities.

 