# Data Model: Module 1: The Robotic Nervous System (ROS 2)

This module primarily focuses on conceptual understanding rather than data modeling. However, the key entities discussed can be considered as conceptual data points for a learning system or knowledge graph.

## Key Entities

- **ROS 2 Node**: A fundamental unit of computation in ROS 2.
  - *Attributes*: Name, ID, Associated process, Publishes topics, Subscribes to topics, Provides services, Uses services.
- **ROS 2 Topic**: A named bus for asynchronous, many-to-many communication.
  - *Attributes*: Name, Type (message type), Publisher(s), Subscriber(s), Message data.
- **ROS 2 Service**: A synchronous request/reply communication mechanism.
  - *Attributes*: Name, Request type, Response type, Client(s), Server(s).
- **rclpy**: The Python client library for ROS 2.
  - *Attributes*: Version, Functions (e.g., `create_node`, `create_publisher`, `create_subscription`, `create_service`), Usage examples.
- **URDF**: Unified Robot Description Format.
  - *Attributes*: Version, Robot name, Links (rigid bodies), Joints (connections between links), Coordinate systems.
