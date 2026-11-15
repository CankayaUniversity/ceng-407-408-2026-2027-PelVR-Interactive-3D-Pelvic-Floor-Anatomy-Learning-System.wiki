# 1. Abstract
Pelvic and pelvic floor anatomy is one of the most difficult subjects for nursing and midwifery students to learn, because bones, muscle layers, ligaments, joints and organs overlap within a small volume and their three dimensional (3D) relationships change during labour. Traditional resources for this topic are generally images, slides and limited physical models which make it hard to convey these deep relationships.

This report reviews the literature and technologies that support the design and development of  a virtual reality (VR) learning environment for pelvic and pelvic floor anatomy and the maternal processes of labour. We first summarise evidence on pelvic anatomy education, VR in anatomy education, and VR in nursing and midwifery education, including recent VR applications that teach the processes and mechanism of labour. We then review user experience, cybersickness, cognitive load, active learning and gamification principles, the role of haptics, and AI-supported question answering. The technology review compares game engines (Unity, Unreal Engine, Godot, WebXR), XR runtimes and interaction frameworks, target headsets, open anatomical 3D model sources and AI assistant architectures, and justifies the selected stack: Unity, OpenXR, the XR Interaction Toolkit, Blender and standalone Meta Quest headsets. A structured comparison of academic and commercial systems shows that existing solutions are either general whole-body atlases, desktop-only, focused on obstetric procedures, or lack built-in, curriculum-aligned assessment. We identify five gaps (focus, dynamics, assessment, language/access and evidence) and explain how PelVR addresses each of them.



# 2. Introduction
## 2.1. Problem and Motivation
The female pelvis is difficult to learn because many structures (bones, joints, ligaments, pelvic floor muscles and organs) are together on top of each other in a small space. Nursing and midwifery students need to understand these structures in 3D, because during labour they must follow how the baby's head moves through the pelvis and how the pelvic floor stretches [1, 2].

Today, students mostly learn this topic from 2D pictures, slides and a few plastic models. Cadavers are expensive and often not available [3]. Studies show that students learn anatomy better from 3D models than from 2D images, and that seeing depth (stereoscopic view) matters [4, 5]. VR headsets give this depth and let students look at a real sized pelvis from any angle. Several reviews report that VR anatomy teaching works at least as well as traditional teaching [6–8].

## 2.2. Aim and Scope of the Project

PelVR is a VR learning environment for nursing and midwifery students. Its content comes from course learning outcomes, such as identifying the pelvic bones and joints, pelvis types and pelvic floor muscles, and explaining how they adapt during labour [1]. It will run on standalone VR headsets and include an anatomy lab, game tasks, a simple labour scenario, Turkish, English and Latin terms and, as an optional feature, an AI assistant that answers only from course material. PelVR supports existing teaching materials rather than replacing them, and it is not a surgical or clinical tool.



# 3. Background and Core Topics


## 3.1. Pelvic and Pelvic Floor Anatomy Education

In nursing and midwifery programmes, pelvic anatomy is the basis for understanding labour. Students are expected to name the pelvic organs, bones and joints, recognise the four pelvis types, identify the pelvic floor muscles and pelvic diameters, and relate the mother's position to the movement of the pelvis during labour [1]. All of these are spatial skills. A diameter is a distance between two points in 3D, a pelvis type is a 3D shape, and the levator ani is a curved, funnel-like muscle sheet.

Common teaching tools have clear limits here. Cadaver dissection is the best option but is costly and rarely available in nursing schools, and thin pelvic floor muscles are hard to see even in dissection [3]. Plastic models are few and cannot show movement. With 2D images, students score lower than with 3D models [4, 5]. Sergovich et al. built an early 3D model of the female pelvis that students found useful, but it ran on a normal computer screen with only basic rotation and layer controls [9].

Taken together, these limits point to the same issue. Students must learn spatial relationships between bones, muscles, yet the tools available to them are either hard to access (cadavers), static (models, 2D images), or only partly interactive (screen-based 3D). As a result, students often have to build the 3D picture in their heads, which is difficult for a layered structure like the pelvic floor and may affect their understanding of how the pelvis changes during labour. A learning tool that is easy to access, three dimensional, and interactive could support the existing curriculum where it is currently lacking. 



## 3.2. Virtual Reality in Anatomy Education
In VR, the student wears a headset and moves along a 3D environment. Reviews of VR in higher education show that anatomy and medicine are among its most common uses, mainly because VR can show hidden structures and lets students practise safely and repeatedly [10, 11]. Moro et al. found VR as effective as tablet apps for learning anatomy, though VR caused more dizziness [6]. A meta-analysis of randomised trials found that VR anatomy teaching improved test scores compared with traditional methods [7], and a large review of health professions education reached a similar result [8]. In Türkiye, Kurul et al. showed that immersive VR is a good alternative to traditional anatomy training [12].

VR is not automatically better, though. Makransky et al. found that a more immersive version of a lab simulation made students feel more present but learn less, because it overloaded them [13]. Other common problems are headset cost, set-up time, motion sickness and small studies with short follow up [8, 11]. For PelVR, this means the content has to be focused, guided and tied to clear learning goals.

Evidence specific to the pelvis is still small. In a pre-post pilot study, first-year midwifery students improved their knowledge of pelvic anatomy after a two-hour immersive VR session[14]. A mixed-methods study of 41 midwifery students found better understanding of 3D relationships and higher participation, but no significant gain in knowledge scores [25]. A VR pelvic floor model also raised test scores in surgical occupants [26], and an interactive physical pelvic model improved midwifery students’ knowledge more than lectures, with the gain still fresh after four months [27]. A recent qualitative review also concluded that VR supports understanding of complex anatomy, but that its lasting educational effect is unclear [28]. Most of these studies used software made for general audience, small samples and short follow-up, and, to our knowledge, none was built around the relation between pelvic floor anatomy and the mechanism of labour. PelVR aims to complete this gap. 



## 3.3. User Experience and Interactive 3D Visualization in VR Anatomy Applications

UX and interaction design are critical factors to consider in developing anatomy applications based on VR technology. Students should not waste time learning how to use the virtual environment while studying the anatomy of the pelvis. Instead, they should focus on learning the structure of the anatomical layers. As a result, tasks like rotating, zooming, choosing anatomical parts, and displaying labels need to be simple.
One of the greatest benefits of 3D visualization is that it enables students to view anatomical organs from all angles possible.  Compared to 2D illustration, 3D models allow better understanding of how anatomical organs relate to each other. For instance, students will be able to study individual bones and muscles. They can show and hide particular layers of the body, as well as observe the relationship between them. In the article by Aasekjaer et al. [14] The potential of VR to increase the anatomical knowledge of students via immersive female pelvic anatomy education was assessed.
In addition to interaction, visual simplicity and comfort for the user play key roles. Complicated menus, complicated instruction and complicated controls can distract students from the process of education. Simple labeling, easy navigation and easy interactions can improve VR environments' usability. Virtual reality applications may cause some discomfort for users. For this reason, factors such as an appropriate approach to movement, proper viewing angles, and ensuring the applications run smoothly should be taken into account. [15].
Interactive elements can also be integrated with educational activities and feedback. Students not just watch 3D models, but can perform some actions like finding certain anatomical parts or choosing a part of the 3D model. This way the student gets the opportunity to interact with the educational material.
Regarding the described PelVR application, these criteria become crucial. since the student studies the bones, joints and muscles of the pelvis by using interactive 3D environment.



## 3.4. Unity and Supporting Technologies for VR Development

Unity is one of the engines used for building applications based on the 3D interactive environment, games, and virtual reality. The engine includes the possibility of building and organizing the 3D scene, like managing cameras and lighting, also developing the user interface..The implementation of interactions can be carried out by means of C# scripts. Also can give developers the opportunity to control the behavior of objects in a virtual environment [16].
Moreover, the Unity engine includes several specialized tools for developing VR applications. OpenXR allows building applications for VR devices with a common interface. While XR Interaction Toolkit includes pre-built components for carrying out various actions. Such as selection, grabbing and manipulation of virtual objects [17].
Another key element of the development of VR anatomy is to create 3D models. Blender is a free and open-source 3D creation software that provides the possibility to work with models. Organize separate objects, change material and prepare assets for embedding into Unity. Pre-made resources of anatomical models like BodyParts3D and Z-Anatomy can be useful when creating anatomical learning environments [18, 19]. However, existing models may not include all the anatomical structures required for the application.  In such cases, editing or modeling can be needed.
Performance is an important direction for VR applications due to complexity of the 3D models and environments.
Unity will be the principal development platform in PelVR. Which will incorporate the OpenXR framework and XR Interaction Toolkit to facilitate VR operations. The development of the 3D pelvic model will be facilitated using Blender as well as anatomical data. This will provide a basis for building an interactive environment based on pelvic bones and pelvic floor muscles.



## 3.5. AI-Supported Learning in VR Anatomy Applications

Students learn more easily when they actively do something than when they only listen or watch [20]. Gamification means using game elements such as goals, points and feedback outside of games [21]. Looking at a 3D model is passive but tasks like finding, selecting or assembling structures together make students use what they know actively. PelVR will include short game tasks aiming specific learning outcomes, for example a 3D puzzle where students place the pelvic floor muscles in the right position, "mark the structure" questions and finding pelvic diameters. Each task gives instant feedback and records accuracy and time.

## 3.6. AI-Supported Learning in VR Anatomy Applications

Large language models (LLMs) can answer students' questions in plain language, but they sometimes give wrong answers, often called hallucinations, which is a real risk in health education [22, 23]. Retrieval augmented generation (RAG) lowers this risk: the system first finds relevant passages in a trusted set of documents and then writes an answer based only on them [24]. PelVR's optional assistant would use only approved course materials by instructors, also it would show where each answer comes from and would not answer questions outside of course topics.




# 4. Related Work and Existing Applications

Existing applications in anatomical and medical VR education can be grouped into comprehensive whole-body anatomy atlases, desktop-based 3D visualizers, and specialized academic VR prototypes.

Commercial VR platforms such as 3D Organon VR Anatomy and Complete Anatomy offer extensive libraries covering all human organ systems. These applications allow users to isolate structures, toggle anatomical layers, read clinical descriptions, and take built-in quizzes. However, because they are designed as general-purpose reference atlases for broad medical audiences, they are costly and do not align with specific nursing or midwifery course outcomes particularly regarding the biomechanical adaptations of the pelvis during labour.

Earlier academic efforts focused on desktop-based 3D visualization. For example, Sergovich et al. [9] developed an explorable 3D digital model of the female pelvis and perineum. The students found it helpful for understanding spatial relationships but its reliance on a standard 2D computer screen limited stereoscopic depth perception and natural hand-based interaction [5]. More recent studies have shifted toward immersive head-mounted displays. Aasekjær et al. [14] evaluated a VR pelvic anatomy application for midwifery students. Positive gains from the application in anatomical comprehension through guided exploration was observed. Similarly, Kurul et al. [12] showed that immersive VR anatomy training outputs higher engagement and comparable test outcomes compared to traditional methods. Despite these results, most academic prototypes focus on passive inspection or instructor-led tours rather than self-paced, gamified task completion or curriculum-grounded conversational support.



# 5. Discussion and Identified Gaps

The reviewed literature supports three main points. VR can help students understand 3D anatomical relationships and is at least comparable to traditional teaching in several reviews [6–8]. Its benefit depends on design, because more immersion can add cognitive load [13] and cybersickness [15]. Pelvis-specific evidence, however, is still small [14, 25–28]. From this we identify five gaps that PelVR aims to address.

**Gap 1: Focus on the pelvis and labour.** The most widely used commercial VR platform, 3D Organon, covers 15 body systems [29]. A midwifery pilot study suggests that a general atlas can help students learn pelvic anatomy [14], but such atlases are not built around the learning outcomes of this topic, such as pelvis types, diameters and pelvic floor layers [1]. The few pelvis-specific tools in the literature [9, 26, 27] describe anatomy, and, to our knowledge, none links pelvic floor anatomy with the mechanism of labour.

**Gap 2: Dynamics of labour.**  Birth is a dynamic process in which the levator ani muscle stretches considerably as the fetal head descends [2]. The pelvic models we reviewed let students explore anatomy in a fixed state: Sergovich et al. [9] built an explorable digital model, and Dobson et al. [26] digitised a static physical model. To our knowledge, none of the pelvic tools in [9, 14, 26, 27] shows how the pelvic floor changes during descent of the fetal head.

**Gap 3: Active tasks, assessment and guided support.** Active learning improves student performance [20], and game elements such as goals and feedback can support it [21]. Commercial platforms include assessment tools [32], but the pelvic VR study we reviewed describes mainly a model-exploration session [14]. We found no pelvic tool in which students must act on the 3D model, for example by placing pelvic floor muscles or marking diameters. Students also need help while exploring. 3D Organon has recently added an AI study assistant [32], yet general language models can produce incorrect answers [22, 23], which is a real risk in health education. Retrieval-augmented generation lowers this risk [24]. We found no information on whether commercial assistants are limited to instructor-approved material.

**Gap 4: Language and access.** 3D Organon runs on standalone headsets and supports 16 languages, but Turkish is not one of them [29]. It is sold as a subscription, with a 12-month standalone licence listed at USD 499.50 and institutional prices on request [30, 31]. Cost and set-up effort are known barriers to VR in education [8, 11]. To our knowledge, none of the commercial Quest anatomy applications we reviewed offers Turkish terminology, which may limit their use in Turkish nursing and midwifery programmes.

**Gap 5: Limited evidence.** The evidence for pelvic anatomy in VR consists of one pre-post pilot with midwifery students [14], one mixed-methods study that found no significant gain in knowledge scores [25], and one study with surgical residents [26]. A recent review concluded that the lasting educational effect of VR in midwifery education is unclear [28]. Most studies are small, with short follow-up. Evaluation with Turkish nursing and midwifery students is therefore needed.

PelVR responds to these gaps with content focused on the pelvis and labour, simple animations of pelvic floor adaptation, game tasks and an instructor-grounded assistant, Turkish, English and Latin terminology on standalone headsets, and a pilot evaluation with students. It is intended to complement existing teaching, not to outperform commercial atlases.



# 6. Proposed System and Expected Contributions

The PelVR system is expected to be a virtual reality learning environment. That would allow nursing and midwifery students to study anatomy interactively. The key purpose of such a system is to provide a better understanding of pelvic and pelvic floor anatomy. Through the use of interactive visualization of anatomical structures and the study of the location of anatomical structures in space. Thus, instead of being a replacement for traditional educational practices, PelVR system should serve, as a supplement to existing educational materials.
PelVR is expected to be implemented using Unity and to consist of a virtual hospital environment with separate zones dedicated to the exploration of anatomy, learning and assessment. Among the features like the system, there is supposed to be an interactive 3D pelvic model. That model would include pelvic bones, joints and pelvic floor muscles. It will be possible to rotate and zoom in the model, reveal and hide the anatomical layers and examine separate structures viewing their name and description. There are planned to be available information cards with Turkish, English and Latin anatomical terms.
Guided learning activities will also be available as part of PelVR,based on the learning outcomes for the subjects of nursing and midwifery studies. Users will be able to perform interactive tasks that include recognition of certain anatomical structures on the model. The program will attempt to include some basics of pelvis measurement and classification of pelvis types by using visual materials. Selected anatomical modifications associated with pregnancy and birth will be demonstrated using simple animated educational materials.
To assist students with their learning process, there will be an AI-assisted Q&A system. It will allow users to ask anatomy-related questions and receive answers according to the educational material approved by the instructor. The AI assistant will serve the purpose of helping users learn, without stepping outside the framework of the course material.
One more point about the proposed system to highlight is its ability to provide high quality and useful educational content. The anatomical models and learning materials used in the system will be checked and verified by academic experts to guarantee their appropriateness for the field of nursing and midwifery education. More over the evaluation of the system is supposed to include a small pilot study that will involve a group of students. Learning achievements may be measured with the help of pre- and post-assessments. Where as usability and users' comfort may be determined on the basis of the participants' feedback.
The contribution PelVR can make in this area is the development of a focused and interactive platform for pelvic anatomy education. Combining anatomical visualization with layers, guided learning activities and interactive testing in one VR setting may become an efficient solution for exploring complex anatomical relations. Besides, the combination of course learning objectives, anatomical structures,and interactive tasks may become a good example of VR-based education application development.




# 7. Conclusion

Pelvic and pelvic floor anatomy is difficult to learn because many layered structures are placed close together and their 3D relationships matter during labour [1, 2]. Textbook images, slides and a few physical models show these relationships only partially, and cadavers are costly and hard to access for students on a whim [3]. The literature suggests that VR can help students understand 3D anatomy and is often comparable to traditional teaching [6–8]. Its value depends on accurate design, because too much immersion, complexity or discomfort can affect learning [13, 15]. Pelvis-specific evidence is small, but early studies with midwifery students are encouraging [14, 25].
This review identified five gaps in current tools: little focus on the pelvis and labour, a weak link between anatomy and the process of birth, limited active tasks and guided support, language and access barriers for Turkish students, and limited evidence. PelVR is planned to address these gaps with a Unity-based environment for standalone headsets [16, 17]. It will offer an interactive 3D pelvic model with Turkish, English and Latin terms, short game tasks tied to learning outcomes, and an optional AI assistant limited to instructor-approved course material [24]. PelVR is designed to support existing teaching, not to replace it.
The next steps are to build the 3D model with expert review, develop the interaction and task design, and evaluate the system in a small pilot with nursing and midwifery students, using pre- and post-tests for learning and feedback for usability and comfort. Such a study would also add to the limited evidence on VR for pelvic anatomy.



# 8. References

[1] A. Cardoso. n.d. *Anatomofisiologia do trabalho de parto: Parte I – Anatomia materna; Parte IV – Processos maternos*. Lecture notes (in Portuguese).

[2] K.-C. Lien, B. Mooney, J. O. L. DeLancey, and J. A. Ashton-Miller. 2004. Levator ani muscle stretch induced by simulated vaginal birth. *Obstetrics & Gynecology* 103, 1 (2004), 31–40. https://doi.org/10.1097/01.AOG.0000109207.22354.65

[3] M. Estai and S. Bunt. 2016. Best teaching practices in anatomy education: A critical review. *Annals of Anatomy* 208 (2016), 151–157. https://doi.org/10.1016/j.aanat.2016.02.010

[4] B. Wainman, L. Wolak, G. Pukas, E. Zheng, and G. R. Norman. 2018. The superiority of three-dimensional physical models to two-dimensional computer presentations in anatomy learning. *Anatomical Sciences Education* 11, 6 (2018), 531–541. https://doi.org/10.1002/ase.1779

[5] B. Wainman, G. Pukas, L. Wolak, S. Mohanraj, J. Lamb, and G. R. Norman. 2020. The critical role of stereopsis in virtual and mixed reality learning environments. *Anatomical Sciences Education* 13, 3 (2020), 401–412. https://doi.org/10.1002/ase.1928

[6] C. Moro, Z. Štromberga, A. Raikos, and A. Stirling. 2017. The effectiveness of virtual and augmented reality in health sciences and medical anatomy. *Anatomical Sciences Education* 10, 6 (2017), 549–559. https://doi.org/10.1002/ase.1696

[7] J. Zhao, X. Xu, H. Jiang, and Y. Ding. 2020. The effectiveness of virtual reality-based technology on anatomy teaching: A meta-analysis of randomized controlled studies. *BMC Medical Education* 20 (2020), Article 127. https://doi.org/10.1186/s12909-020-1994-z

[8] B. M. Kyaw et al. 2019. Virtual reality for health professions education: Systematic review and meta-analysis by the Digital Health Education Collaboration. *Journal of Medical Internet Research* 21, 1 (2019), Article e12959. https://doi.org/10.2196/12959

[9] A. Sergovich, M. Johnson, and T. D. Wilson. 2010. Explorable three-dimensional digital model of the female pelvis, pelvic contents, and perineum for anatomical education. *Anatomical Sciences Education* 3, 3 (2010), 127–133. https://doi.org/10.1002/ase.135

[10] J. Radianti, T. A. Majchrzak, J. Fromm, and I. Wohlgenannt. 2020. A systematic review of immersive virtual reality applications for higher education: Design elements, lessons learned, and research agenda. *Computers & Education* 147 (2020), Article 103778. https://doi.org/10.1016/j.compedu.2019.103778

[11] L. Jensen and F. Konradsen. 2018. A review of the use of virtual reality head-mounted displays in education and training. *Education and Information Technologies* 23, 4 (2018), 1515–1529. https://doi.org/10.1007/s10639-017-9676-0

[12] R. Kurul, M. N. Ögün, A. Neriman Narin, Ş. Avci, and B. Yazgan. 2020. An alternative method for anatomy training: Immersive virtual reality. *Anatomical Sciences Education* 13, 5 (2020), 648–656. https://doi.org/10.1002/ase.1959

[13] G. Makransky, T. S. Terkildsen, and R. E. Mayer. 2019. Adding immersive virtual reality to a science lab simulation causes more presence but less learning. *Learning and Instruction* 60 (2019), 225–236. https://doi.org/10.1016/j.learninstruc.2017.12.007

[14] K. Aasekjær, B. Bjørnås, H. K. Skivenes, and E. S. Vik. 2024. Immersive virtual reality (VR) when learning anatomy in midwifery education: A pre-post pilot study. *European Journal of Midwifery* 8 (2024), Article 48. https://doi.org/10.18332/ejm/191364

[15] J. J. LaViola Jr. 2000. A discussion of cybersickness in virtual environments. *ACM SIGCHI Bulletin* 32, 1 (2000), 47–56. https://doi.org/10.1145/333329.333344

[16] Unity Technologies. n.d. *Unity User Manual*. Unity Documentation. Accessed: November 14, 2026. https://docs.unity3d.com/Manual/index.html

[17] Unity Technologies. n.d. *XR Interaction Toolkit*. Unity Documentation. Accessed: November 14, 2026. https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.6/manual/index.html

[18] N. Mitsuhashi, K. Fujieda, T. Tamura, S. Kawamoto, T. Takagi, and K. Okubo. 2009. BodyParts3D: 3D structure database for anatomical concepts. *Nucleic Acids Research* 37, Database Issue (2009), D782–D785. https://doi.org/10.1093/nar/gkn613

[19] Z-Anatomy. n.d. *Models of human anatomy*. Open-source 3D anatomical atlas. GitHub, CC BY-SA 4.0 license. Accessed: November 14, 2026. https://github.com/Z-Anatomy/Models-of-human-anatomy

[20] S. Freeman et al. 2014. Active learning increases student performance in science, engineering, and mathematics. *Proceedings of the National Academy of Sciences of the United States of America* 111, 23 (2014), 8410–8415. https://doi.org/10.1073/pnas.1319030111

[21] S. Deterding, D. Dixon, R. Khaled, and L. Nacke. 2011. From game design elements to gamefulness: Defining ‘gamification’. *Proceedings of the 15th International Academic MindTrek Conference* (2011), 9–15. https://doi.org/10.1145/2181037.2181040

[22] E. Kasneci et al. 2023. ChatGPT for good? On opportunities and challenges of large language models for education. *Learning and Individual Differences* 103 (2023), Article 102274. https://doi.org/10.1016/j.lindif.2023.102274

[23] Z. Ji et al. 2023. Survey of hallucination in natural language generation. *ACM Computing Surveys* 55, 12 (2023), Article 248. https://doi.org/10.1145/3571730

[24] P. Lewis et al. 2020. Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems (NeurIPS)* 33 (2020), 9459–9474.

[25] G. Ryan, S. Callaghan, A. Rafferty, J. Murphy, M. Higgins, T. Barry, E. Mangina, L. Carroll, and F. McAuliffe. 2022. Virtual reality in midwifery education: A mixed methods study to assess learning and understanding. *Nurse Education Today* 119 (2022), Article 105573. Published online: September 21, 2022. PMID: 36206631. https://doi.org/10.1016/j.nedt.2022.105573

[26] H. Dobson, R. Pearl, C. Orsay, M. Rasmussen, R. Evenhouse, Z. Ai, G. Blew, F. Dech, M. Edison, J. Silverstein, and H. Abcarian. 2003. Virtual Reality: New Method of Teaching Anorectal and Pelvic Floor Anatomy. *Diseases of the Colon & Rectum* 46, 3 (2003), 349–352. https://doi.org/10.1007/s10350-004-6554-9

[27] A. Pereda-Nuñez et al. 2023. Pelvic+ anatomy: A new interactive pelvic anatomy model. Prospective randomized control trial with first-year midwife residents. *Anatomical Sciences Education* 16, 5 (2023), 843–857. https://doi.org/10.1002/ase.2304

[28] M. Welfare, S. Crowther, L. Chapman, and J. Frost. 2026. Exploring virtual reality in undergraduate midwifery education: A qualitative systematic review. *Collegian* (2026). https://doi.org/10.1016/j.colegn.2026.03.007

[29] 3D Organon. 2025. *3D Organon XR Anatomy for Standalone and PC VR: User Manual v2.0*. Medis Media Pty Ltd. Accessed: November 15, 2026. https://3dorganon.com/wp-content/uploads/2025/02/User-manual-3D-Organon-XR-Anatomy-for-Standalone-and-PC-VR.pdf

[30] 3D Organon. n.d. *3D Organon XR | Standard*. 3D Organon Store. Accessed: November 15, 2026. https://store.3dorganon.com/en/enterprise/63-50-3d-organon-xr-standard.html

[31] J. Lilly. 2022. 3D Organon VR Anatomy (resource review). *Journal of the Medical Library Association* 110, 2 (2022), 276–278. https://doi.org/10.5195/jmla.2022.1341

[32] 3D Organon. n.d. *3D Organon XR (Enterprise Edition)*. Steam. Accessed: November 15, 2026. https://store.steampowered.com/app/1081730