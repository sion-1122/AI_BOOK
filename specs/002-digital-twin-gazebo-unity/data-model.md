# Data Model: Module 2: The Digital Twin (Gazebo & Unity)

This module primarily focuses on conceptual understanding rather than strict data modeling for implementation. However, the key entities discussed can be considered as conceptual data points for a learning system or knowledge graph.

## Key Entities

- **Gazebo**: An open-source 3D robot simulator.
  - *Attributes*: Physics engine (e.g., ODE, Bullet), Sensor plugins, World files, Robot models.
- **Unity**: A real-time 3D development platform for visualization and interaction.
  - *Attributes*: Scene management, Asset pipeline, Scripting (C#), Rendering capabilities, User interface tools.
- **Physics Engine**: Software component responsible for simulating physical laws.
  - *Attributes*: Gravity, Friction, Collision detection algorithms, Rigid body dynamics.
- **Collision Detection**: The process of identifying when two or more virtual objects intersect or come into contact.
  - *Attributes*: Algorithms (e.g., bounding box, swept volume), Response (e.g., contact forces, penetration resolution).
- **LiDAR**: (Light Detection and Ranging) A simulated sensor that measures distance by illuminating the target with laser light.
  - *Attributes*: Range, Angle resolution, Number of beams, Point cloud data format.
- **Depth Camera**: A simulated sensor that captures depth information from its environment.
  - *Attributes*: Resolution, Field of view, Depth map data format (e.g., 16-bit, float), RGB image.
- **IMU**: (Inertial Measurement Unit) A simulated sensor that measures a body's specific force, angular rate, and sometimes the orientation of the body.
  - *Attributes*: Accelerometer data (linear acceleration), Gyroscope data (angular velocity), Magnetometer data (magnetic field), Orientation (Roll, Pitch, Yaw, Quaternion).
