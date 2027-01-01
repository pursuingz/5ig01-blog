---
title: "Lecture Homework 3: Three Ideas for Locomotion in VR"
date: 2027-01-01T15:18:00+01:00
draft: false
tags: ["5IG01", "VR", "HCI", "Locomotion"]
categories: ["Lecture Homework"]
summary: "Three alternative VR locomotion designs: Iron Man palm-jet thrusters, a head-lean electric unicycle, and World-in-Miniature drag-and-drop."
---

For this homework, I sketched three different VR locomotion ideas, each built around a distinct scenario and goal: full 3D flight for a parkour course, hands-free steering for tool-based tasks, and low-sickness teleportation for large buildings.

## Idea 1: Iron Man Palm-Jet Thrusters

![Sketch of Iron Man palm-jet VR locomotion](idea1-ironman.jpg)

**Scenario:** A 3D city parkour and coin-collecting course with curves, ramps, obstacles, and floating coins high above the street.

**Goal:** Make navigation fun, physically expressive, and capable of full 3D movement (including vertical lift) while keeping cybersickness under control.

**How it works:**
The user metaphor is Iron Man's palm thrusters. Pointing both palms backward pushes you forward, pointing downward lifts you up toward aerial coins, and angling the left and right hands differently lets you steer or brake.

In Unity, I would read the 6DoF palm vectors from both controllers (`dL`, `dR`) and use analog trigger depth (`0` to `1`) as a throttle, applying the opposite net force to the player's `Rigidbody`. To prevent users from spinning out or getting sick, the camera stays locked to the horizon (no roll or pitch tilting), maximum speed is clamped, and high linear drag brings the user into a smooth hover when they release the triggers. Fast movement also fades in a peripheral FOV vignette alongside scaled controller haptics and jet audio.

**Evaluation:**
I would run a within-subjects comparison against two baselines: standard thumbstick movement with a jump button, and parabolic ray teleportation. Participants would complete the same 3D parkour track (counterbalanced order) while Unity logs completion time, ground and aerial coin capture rate, and collisions. Afterwards, they would fill out enjoyment/immersion ratings (GEQ), the Simulator Sickness Questionnaire (SSQ), and NASA-TLX to check arm fatigue.

## Idea 2: Head-Lean Electric Unicycle

![Sketch of head-lean electric unicycle VR locomotion](idea2-unicycle.jpg)

**Scenario:** VR environments where both hands need to stay free, such as virtual factory inspections, lab training, or carrying tools while moving through corridors.

**Goal:** Support smooth, continuous ground movement completely hands-free without interfering with looking around.

**How it works:**
The metaphor is riding an electric unicycle or Segway. Leaning your torso forward speeds up, shifting back brakes, and leaning left or right turns smoothly while both hands stay free.

One important engineering detail is not to use headset pitch or roll rotation, because looking down at a tool or glancing sideways would cause accidental movement. Instead, the system records a neutral center position `(x0, z0)` at startup and tracks the 6DoF headset's horizontal position offset `(dx, dz)` relative to that center. An 8 to 10 cm circular deadzone filters out natural sway; beyond that, forward/back offset maps nonlinearly to speed and lateral offset maps to yaw turn rate. A virtual unicycle footplate under the user's feet provides a stable visual anchor to reduce sickness and remind users of safe lean limits (and the same setup can also work seated).

**Evaluation:**
I would compare this against left-thumbstick smooth locomotion and head-directed steering in a dual-task corridor test where users pick up and inspect objects with both hands while moving. Objective metrics include path deviation, wall hits, concurrent hand-task completion rate, and total time. Subjective measures include NASA-TLX workload, SSQ sickness scores, and short Likert questions on perceived control and balance comfort.

## Idea 3: World-in-Miniature (WIM) Drag-and-Drop

![Sketch of World-in-Miniature drag-and-drop VR locomotion](idea3-wim.jpg)

**Scenario:** Architectural walkthroughs or inspecting large multi-story buildings (such as hospitals or museums), where users frequently need to jump between floors and occluded rooms.

**Goal:** Keep motion sickness close to zero while preserving strong global spatial orientation across floors.

**How it works:**
The metaphor is holding a live dollhouse model in your left hand. You look down into the miniature building, pinch the small figurine representing yourself with your right hand, and drop it directly into any room on any floor.

When the user presses a button, a 1:100 real-time cutaway copy of the building appears above the left hand, with a simple toggle to hide upper floors or ceilings. Grabbing the mini-avatar with the right controller checks Unity's `NavMesh` for valid walkable surfaces (showing a green or red halo), and twisting the wrist sets the facing direction on arrival. Releasing the avatar triggers a 200 ms fade-to-black teleport to the mapped world coordinates, eliminating optical flow entirely.

**Evaluation:**
I would compare WIM against classic parabolic ray teleportation (where users have to move room-by-room and climb stairs) in a three-story building search task. Objective metrics include total search time, number of teleports, and a pointing-to-start angle error test to measure spatial orientation. Subjective evaluation uses SSQ (to confirm near-zero sickness), SUS (System Usability Scale), and perceived spatial clarity ratings.
