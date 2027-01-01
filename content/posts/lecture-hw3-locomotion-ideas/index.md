---
title: "Lecture Homework 3: Three Ideas for Locomotion in VR"
date: 2027-01-01T17:00:00+01:00
draft: false
tags: ["5IG01", "VR", "HCI", "Locomotion"]
categories: ["Lecture Homework"]
summary: "Three alternative VR locomotion designs illustrated with real-world references and interaction sketches: Iron Man palm-jet thrusters, a head-lean electric unicycle, and Polaroid Memory Jump."
---

For this assignment, I designed three alternative VR locomotion techniques around three distinct scenarios and goals: 3D flight for a parkour track, hands-free steering when both hands are busy, and low-sickness visual backtracking inside large branching spaces. For each idea, I pair a real-world reference with my own interaction sketch to show both the metaphor and how the system works.

---

## Idea 1: Iron Man Palm-Jet Thrusters

**Scenario:** A 3D city parkour and coin-collecting course with curves, uphill ramps, obstacles, and coins floating high above the street.

**Goal:** Make movement fun, physically expressive, and capable of full 3D navigation (especially vertical lift for aerial targets) while keeping motion sickness manageable.

**User metaphor:** The inspiration is Iron Man's palm thrusters, as seen in *Marvel's Iron Man VR*. Users immediately understand how jet recoil works: pointing both palms backward pushes you forward, pointing downward lifts you into the air, and angling the left and right hands differently lets you bank into turns or brake.

![Marvel's Iron Man VR palm-thruster flight reference](real-idea1-ironman.jpg)
*Reference for the palm-thruster flight metaphor (Marvel's Iron Man VR, Camouflaj / Sony Interactive Entertainment).*

**How it works in Unity:**
As illustrated in the sketch below, Unity reads the 6DoF palm direction vectors (`dL`, `dR`) from both controllers and uses the analog triggers (`0` to `1`) as a throttle. Pressing the triggers applies the opposite net thrust force `F = -k * (tL * dL + tR * dR)` to the player's `Rigidbody`. Since unconstrained 6DoF flight can easily cause motion sickness or feel slippery, three safeguards are built in:

1. The camera horizon stays locked (no roll or pitch tilting).
2. Speed is clamped and paired with strong linear drag, so releasing the triggers smoothly slows the player into a stable hover.
3. Fast flight fades in a peripheral FOV vignette alongside scaled controller haptics and jet audio.

![Sketch of Iron Man palm-jet thrust vectoring and parkour view](idea1-ironman.jpg)
*Control sketch: dual-controller thrust vectoring (left) and first-person 3D parkour view with aerial coins and anti-sickness FOV vignette (right).*

**Evaluation:**
I would run a within-subjects study comparing this technique against two baselines: standard thumbstick smooth locomotion with a jump button, and parabolic ray teleportation. Participants would complete the same 3D parkour course (counterbalanced order) while Unity logs completion time, ground and aerial coin capture rate, and collisions. Afterwards, they would complete enjoyment and immersion ratings (GEQ), the Simulator Sickness Questionnaire (SSQ), and NASA-TLX to check whether keeping arms raised causes noticeable physical fatigue.

---

## Idea 2: Head-Lean Electric Unicycle

**Scenario:** VR environments where both hands need to stay free for other tasks, such as virtual factory inspections, medical or lab training, or carrying tools while navigating long corridors.

**Goal:** Enable smooth, continuous ground movement completely hands-free without interfering with looking around.

**User metaphor:** Riding an electric unicycle (EUC) or Segway. Just like riding a real electric unicycle, both hands stay free while small shifts of your body center of mass control speed and steering: lean slightly forward to accelerate, shift back to brake, and lean left or right to curve smoothly.

![Real-world hands-free electric unicycle rider](real-idea2-unicycle.jpg)
*Real-world reference: hands-free electric unicycle riding driven purely by body balance (Photo via Wikimedia Commons).*

**How it works in Unity:**
A common pitfall with head-based steering is mapping headset pitch or roll rotation directly to movement. That couples looking with steering, so glancing down at a tool in your hand would accidentally move you forward. Instead, as shown in the sketch below, the system calibrates a neutral horizontal center `(x0, z0)` at startup and tracks the 6DoF headset's horizontal position offset `(dx, dz)`, keeping head rotation completely free for looking around.

An 8 to 10 cm circular deadzone filters out small natural sway. Outside the deadzone, forward/back offset maps nonlinearly to speed and lateral offset maps to yaw turn rate. A subtle virtual footplate rendered beneath the user's feet serves as a visual rest frame to reduce sickness and indicate safe lean limits (and the same interaction also works seated).

![Sketch of body-lean hands-free control and top-down deadzone mapping](idea2-unicycle.jpg)
*Mechanism sketch: body lean with free head rotation and free hands (left), and top-down horizontal HMD offset with an 8 to 10 cm deadzone (right).*

**Evaluation:**
I would compare this against standard left-thumbstick locomotion and head-directed gaze steering in a dual-task corridor study where users pick up and inspect objects with both hands while moving. Objective logs would measure path deviation, wall hits, concurrent hand-task completion rate, and total time. Subjective evaluation would use NASA-TLX (cognitive and physical workload), SSQ (motion sickness), and short Likert questions on perceived control and balance comfort.

---

## Idea 3: Polaroid Memory Jump

**Scenario:** Large non-linear puzzle mazes, virtual museums, or multi-room inspections where users explore branching paths and frequently need to backtrack and compare landmarks they visited earlier.

**Goal:** Keep motion sickness close to zero while making multi-point backtracking fast, intuitive, and easy to orient without getting lost.

**User metaphor:** Carrying a magic Polaroid camera. A physical instant print immediately reminds you of a specific place and viewpoint at a single glance. In VR, whenever you reach a useful landmark, you raise both hands in a camera-framing gesture to snap a 3D Polaroid that clips onto your waist belt. Later, no matter how far away you have wandered, you pull that photo up to your eyes and step straight back into that exact view.

![Real-world Polaroid instant print landmark reference](real-idea3-polaroid.jpg)
*Real-world reference: an analog Polaroid instant print acting as an immediate visual landmark (Photo via Wikimedia Commons).*

**How it works in Unity:**
As shown in the sketch below, the interaction has two simple steps (paired with short-range teleportation or physical room-scale walking for nearby steps):

1. **Capture Anchor (Snap):** When Unity detects the two-hand framing pose near eye level plus a dual trigger press, a temporary `RenderTexture` camera captures the current view and saves the user's `(Position, Yaw)` onto a grabbable 3D Polaroid card clipped to a curved waist belt (6 to 8 slots, with easy discard for older snapshots).
2. **Jump Through Photo:** Grabbing a Polaroid from the belt and bringing it within 25 cm of the headset smoothly expands the frame and runs a 200 ms fade-to-black teleport back to the saved `(Position, Yaw)`, with a quick `NavMesh` and collider check beforehand to avoid overlapping dynamic obstacles. Because there is no continuous camera movement, optical flow sickness stays near zero, and the photo itself serves as a natural visual memory cue instead of an abstract menu or text bookmark.

![Sketch of Polaroid Memory Jump capture and pull-to-eyes teleport](idea3-polaroid.jpg)
*Interaction sketch: two-hand framing gesture saving a 3D snapshot to a waist belt (left), and pulling a photo up to the headset for a 200 ms fade teleport preserving view and heading (right).*

**Evaluation:**
I would compare Polaroid Memory Jump against classic ray-based teleportation (where users must retrace hallways step by step) and a 2D minimap point-and-teleport baseline in a branching VR museum clue-matching task requiring repeated backtracking across four key rooms. Objective metrics would include backtracking time, total teleport count, wrong turns, and post-jump re-orientation time. Subjective measures would cover SSQ (to confirm near-zero sickness), SUS (usability), GEQ (enjoyment), and short user interviews on the cognitive load of deciding when to snap and manage photos.
