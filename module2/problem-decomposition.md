# Module 2

## Problem Decomposition Using Top-Down Approach and Modularization

### Problem 1: Fitness Tracking App

Problem Statement: Decompose the development of a fitness tracking app that can track users' workouts, monitor their diet, and provide health insights.

1. Define the Overall Goal:
    - Create a fully functional fitness app for users to monitor workouts, diets, and receive health insights

2. Top-Down Approach
    - Step 1: Identify the Major Components & Determine main sections of app
        - Workout Tracker: tracks workout details
        - Diet Monitor: manages food and diet information the user is consuming
        - Health Insights: provides insights into users health based on app data
    - Step 2: Break Down Components & Further decompose each component into tasks
        - Workout Tracker
            - Search & filter for a specific workout the user wants to do
            - Select a specific workout
            - Record details about workout
        - Diet Monitor
            - Form entry for consumed food
            - Display page for all consumed food
            - Provide database of common foods and nutritional information
            - All users to add custom food items
            - Allow users to search and view food and nutritional information
        - Health Insights
            - Display stats based on diet and workout data
            - Provides suggestions for workout / diet
            - Provide health reports

3. Modularization
    - Create separate modules for each component
        - Workout Tracker Module: Manages all workout related features
        - Diet Monitor Module: Manages all diet input and display features
        - Health Insight Module: Manages all health insight features


### Problem 2: Create Online Learning Platform

Problem Statement: Decompose the creation of an online learning platform that supports course creation, user enrollment, content delivery, and progress tracking.

1. Define the Overall Goal:
    - Develop a fully functional website platform that users can go to to enroll into courses to learn, track their progress, view new content, or provide course content themselves.

2. Top-Down Approach
    - Step 1: Identify the Major Components & Determine main sections of the website
        - User Enrollment / Signup: allows new users to sign up to take courses or become a course creator
        - Course Creation: allows course creators to generate new content for users to enroll into
        - Course Content Delivery: manages displaying content in efficient way for users to learn
        - Progress Tracking: stats for user progress for a course
    - Step 2: Break Down Components & Further decompose each component into tasks
        - User Enrollment / Signup
            - Display signup page for user to create new account
            - Display options for user to become course creator or student
            - Display login page for users to use after account creation
        - Course Creation:
            - Interactive form entry for course creators to build new course
            - Display page for managing created courses
        - Course Content Delivery:
            - Generate dynamic content for students to view courses available
            - Display course viewing feature
        - Progress Tracking
            - Develop component to show user progress while in a course
            - Develop user page to show progress and stats for all active courses

3. Modularization
    - Create separate modules for each component
        - User Enrollment / Signup Module
            - Manages all signup and signin functionality
        - Course Creation Module
            - Manages all pages and features related to creating and managing courses
        - Course Content Delivery Module
            - Manages all UI / UX related to displaying courses and the content for users to learn from
        - Progress Tracking Module
            - Provides elements to display throughout website to give user insight into progress for courses they are enrolled into