# Nav2 Architecture Diagram

**Placeholder for a visual asset.**

**Description for the visual asset:**

Create a diagram that illustrates the modular architecture of Nav2 and its key components.

**Elements to include:**
*   **Central Robot**: Show a robot (e.g., a humanoid) in the center.
*   **Input Sensors**: Show "Sensors" (Camera, LiDAR, IMU) feeding into a "Localization" module.
*   **Localization**: Connects to the main Nav2 stack.
*   **Nav2 Stack Components**: Represent as distinct boxes or modules arranged in a flow:
    *   "Global Planner" (takes goal, map, outputs global path)
    *   "Costmaps" (global and local)
    *   "Local Planner/Controller" (takes global path, local costmap, sensor data, outputs velocity commands)
    *   "Behavior Tree" (orchestrates the navigation tasks)
*   **Output**: Show "Velocity Commands" going to the "Robot Control" module.
*   **Feedback Loop**: Indicate that robot control output feeds back into sensor data.
*   **Labels**: Label all components and data flows clearly.

**Purpose**: To visually explain how Nav2 orchestrates various modules to enable autonomous navigation, providing a comprehensive view of the robot's locomotion planning system.
