# LLM Planner Workflow Diagram

**Placeholder for a visual asset.**

**Description for the visual asset:**

Create a flow diagram illustrating how an LLM acts as a high-level planner for robots, converting natural language into action sequences.

**Elements to include:**
*   **Human Input**: A box labeled "Natural Language Command (e.g., 'bring red cube')"
*   **LLM Planner**: A large box labeled "Large Language Model (LLM) Planner".
*   **Robot Capabilities**: Input into the LLM, a smaller box labeled "Robot Capabilities/API" (e.g., `move_to()`, `grasp()`).
*   **Action Sequence Output**: An arrow from the LLM to a box labeled "High-level Action Sequence (e.g., `perceive_object('red_cube')`, `grasp('red_cube')`, `move_to('table')`, `release('red_cube')`)".
*   **ROS 2 Actions**: An arrow from the action sequence to a box labeled "ROS 2 Action Client / Executive".
*   **Robot Execution**: An arrow from ROS 2 Actions to a stylized robot performing an action.
*   **Labels**: Label all components and arrows clearly.

**Purpose**: To visually explain the role of LLMs in translating abstract human commands into concrete, executable robotic plans within a VLA system.
