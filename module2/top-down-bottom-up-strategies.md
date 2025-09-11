# Module 2

## Solving Problems Using Top-Down and Bottom-Up Strategies

### Problem 1: Project Management

Problem Statement: Decompose the development of a project management tool that includes task tracking, team collaboration, and reporting features. Decide which approach (top-down or bottom-up) is more suitable and explain why.

1. Identify the main goal of the tool
    - The goal is to build a project management tool that has task tracking, team collaboration and reporting features.
2. Select the top-down or bottom-up approach based on the problem requirements
    Top-Down Approach (Identify Major Components)
        - Task Tracking
        - Team Collaboration
        - Reporting Features

3. Identify and break down the system into features and tasks
    - Task Tracking
        - Create tasks
        - Delete tasks
        - Edit / Update tasks
        - View, Search and Filter for tasks
    - Team Collaboration
        - Person to person messaging
        - Group team messaging
        - Event / Meeting creation
    - Reporting Features
        - Generate report feature
        - View, Search, Filter for specific report
        - Report creation tool to build new report structures 

4. Explain why the chosen approach is appropriate
    - Top-Down: This is the correct approach because the definitions for each feature in the project management tool is clearly defined. The features can be clearly broken down into smaller tasks providing an oranization to the development process.

### Problem 2: Online Health Monitoring System

Problem Statement: Decompose the creation of an online health monitoring system that tracks physical activity, sleep, and heart rate. Decide which approach (top-down or bottom-up) is more suitable and explain why.

1. Identify the main goal of the system
    - Build a online health monitoring system that integrates physical activity, sleep and heart rate tracking.

2. Select the top-down or bottom-up approach based on the problem requirements
    Bottom-Up Approach (Start with small manageable parts)
        - Physical Activity Module
            - build a module that will provide phsycial activity tracking features
        - Sleep Module
            - build a module that will provide sleep data tracking features
        - Heart Rate Module
            - build a module that will track a persons heart rate and record data over time

3. Identify and break down the system into features and tasks
    - Physical Activity
        - Start by building interfaces with hardware
        - Integrate the data captured with databases to store data for retrieval later
        - Integrate UI / UX to display and allow capturing of new data
    - Sleep Module
        - Start by building interfaces with hardware that will capture data
        - Integrate with data pipeliens to store data
        - Build UI / UX for monitoring data and sleep cycles
    - Heart Rate
        - Next the heart rate interface must be built
        - Integrate hardware data pipelines to store data
        - Develop UI / UX for viewing recorded data

    After developing and testing all three modules, they can be integrated into one system that provides the three features for the health monitoring system.

4. Explain why the chosen approach is appropriate
    - Bottom-Up: This is the correct approach because each feature of the health monitoring system can be built independently without having to know about the entire system. The individual components can be combined later to build a cohesive system.