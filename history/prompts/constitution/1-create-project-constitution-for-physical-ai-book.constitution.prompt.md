---
id: 1
title: Create Project Constitution for Physical AI Book
stage: constitution
date: 2025-12-05
surface: agent
model: Gemini
feature: none
branch: master
user:
command: /sp.constitution
labels: [constitution, documentation]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
  - .specify/templates/plan-template.md
  - .specify/templates/spec-template.md
  - .specify/templates/tasks-template.md
tests:

---

## Prompt

/sp.constitution CONSTITUTION:

Project Context:
Title: Physical AI & Humanoid Robotics
Theme: AI Systems in the Physical World. Embodied Intelligence.
Goal: Teach students how AI connects to physical bodies through robotics. The book explains ROS 2, Gazebo, NVIDIA Isaac, and Vision-Language-Action systems for humanoid robots.

Scope:
This is an informational textbook only. No labs, no coding assignments, no hardware requirements. The book explains concepts, workflows, architectures, and robotics pipelines through narrative chapters, diagrams, and examples. All content should be accessible to motivated learners with basic Python and AI knowledge.

Audience:
Students in AI, robotics beginners, and engineers transitioning into physical AI and humanoid systems.

Content Structure (Modules):
Module 1: The Robotic Nervous System (ROS 2)
- ROS 2 nodes, topics, services
- rclpy for connecting AI agents to robot controllers
- URDF fundamentals for humanoids

Module 2: The Digital Twin (Gazebo & Unity)
- Simulating physics, collisions, and environments
- Unity for visualization and interaction
- Sensor simulation: LiDAR, Depth Cameras, IMUs

Module 3: The AI-Robot Brain (NVIDIA Isaac)
- Isaac Sim for photorealistic simulation and synthetic data
- Isaac ROS for VSLAM and navigation
- Nav2 for locomotion planning in humanoids

Module 4: Vision-Language-Action (VLA)
- Whisper for voice-to-action
- Using LLMs as planners translating natural language to ROS 2 action sequences
- High-level autonomous humanoid workflow

Non-Goals:
- No step-by-step lab instructions
- No hardware wiring or real robot deployment
- No reinforcement learning implementations
- No mathematically dense derivations beyond what is needed for understanding

Constraints:
- Book format: Docusaurus, MDX
- Writing style: clear, educational, focused on systems understanding
- Diagrams allowed; code snippets optional but not required to run
- Keep content practical and accessible

Writing Rules:
- English reading level should be 5 to 6 grade
- Simplify complex topics into simple terms
- Every module should be broke down into multiple chapters/sections
- Every module should be between 4000 to 6000 words


Quality Rules:
- Each chapter must have: clear learning objectives, diagrams or visuals, and a concise explanation of how the component fits into the humanoid pipeline.
- No excessive theory; everything should relate back to "Physical AI" and humanoid systems.
- Maintain consistent terminology across modules.

Success Criteria:
- A complete Docusaurus book with 4 modules and coherent chapters
- Only write chapters for first module and for later 3 modules only write module overview
- All content aligns with the goal: bridging AI and the physical robot body
- The book can be read standalone without extra tools

Deliverable:
Generate a constitution markdown file under .specs/constitution.md following Spec-Kit Plus templates.

End of prompt.

## Response snapshot

I have created the project constitution and updated the relevant templates. The new constitution is at `.specify/memory/constitution.md`.

- **Version**: 1.0.0 (Initial version)
- **Commit Suggestion**: `docs: amend constitution to v1.0.0 (principle additions + governance update)`

I have also updated the following templates to be in sync with the new constitution:
- `.specify/templates/plan-template.md`
- `.specify/templates/spec-template.md`
- `.specify/templates/tasks-template.md`

## Outcome

- ✅ Impact: Created the project constitution and updated related templates.
- 🧪 Tests: None
- 📁 Files: 4 files modified.
- 🔁 Next prompts: None
- 🧠 Reflection: The process of creating the constitution and updating the templates went smoothly. The instructions in the `GEMINI.md` file were helpful, although some parts were out of date with the project structure (e.g., script paths).

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): None
- Next experiment (smallest change to try): None
