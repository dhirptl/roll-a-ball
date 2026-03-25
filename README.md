# Roll a Ball - Unity Foundation Project

## Overview
This repository contains my implementation of the classic Unity "Roll a Ball" game. While it serves as a simple interactive game where the player controls a sphere to collect objects, its primary purpose was to serve as a technical sandbox. This project was my initial foray into the Unity game engine, built to develop the foundational skills necessary for a larger research initiative.

## Background & Motivation
This project was completed as the preliminary learning phase for my work at the University of Alberta, developing a gamified Unity-ROS 2 interface for pediatric wheelchair navigation. 

To build an engaging and accurate virtual environment for the wheelchair interface, I needed to deeply understand how Unity handles physics, user inputs, and real-time rendering. "Roll a Ball" provided a stripped-down environment to grasp these concepts without the overhead of the ROS 2 bridge or complex wheelchair kinematics.

## The Learning Curve
Transitioning into Unity required a shift in mindset toward component-based architecture. Here are the key takeaways from this learning process:

* **Physics and Rigidbodies:** Understanding how Unity calculates mass, drag, and forces was a major hurdle. Learning to manipulate the `Rigidbody` component through C# scripts was critical, as this exact physics logic dictates how the virtual pediatric wheelchair responds to joystick inputs.
* **Component Architecture:** Getting used to attaching scripts, colliders, and materials directly to `GameObjects` helped me understand how modular Unity is, which makes scaling up to a larger research simulation much more manageable.
* **Input Handling:** Mapping keyboard inputs to physical movement in the game space built the groundwork for eventually mapping external hardware signals (via ROS 2) into Unity.
* **Camera Tracking:** Writing the script to make the camera smoothly follow the player sphere taught me the basics of the `LateUpdate()` function and transform manipulation, ensuring the user always has a clear view of their movement.

## Tech Stack
* **Engine:** Unity 3D
* **Language:** C#
* **Concepts Explored:** Physics (Rigidbodies, Colliders), Input System, Prefabs, Scene Management, UI Elements.

## How to Run
1. Clone this repository to your local machine.
2. Open the project folder using the Unity Hub.
3. Open the `MainScene` located in the `Scenes` folder.
4. Press the **Play** button at the top of the Unity Editor.
5. Use the `W`, `A`, `S`, `D` or Arrow Keys to move the ball and collect the floating cubes.

You Win Screen: 

<img width="870" height="501" alt="image" src="https://github.com/user-attachments/assets/89fdad68-4842-4bf6-81f3-b8a459661071" />

You Lose Screen: 

<img width="868" height="503" alt="image" src="https://github.com/user-attachments/assets/1f830eae-bf3c-4d2e-b8cb-82389ff3891c" />

---
*Author: Dhir Patel*
