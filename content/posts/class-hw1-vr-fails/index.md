---
title: "Class Homework 1: VR Fails"
date: 2026-12-06T00:15:00+01:00
draft: false
tags: ["IGD301", "VR", "HCI"]
categories: ["Lecture Homework"]
summary: "Two common VR collision scenarios from real-world fails and practical ways to reduce these risks."
---

Because VR headsets block out the physical world, users react to virtual events while forgetting the limits of the room around them. After watching the VR fails compilation below, I picked two different types of accidents: hitting static furniture at high speed, and accidentally running into other people or pets.

{{< youtube YrGYgWdDTIU >}}

## Scenario 1: Fast Movements into Static 3D Obstacles

![A player jumps toward a television during a virtual plank walk.](scenario-1-tv.png)

In fast games like boxing or plank-walking experiences, players often throw a full punch into a TV, lunge into a wall, or hit a hanging lamp overhead.

**Why it happens:** Standard boundary grids (like Meta Guardian) mostly check how close you are to a 2D floor line. When someone punches or dives quickly, the warning shows up too late for them to stop. Floor boundaries also miss overhead hazards like lamps or shelves.

**How to fix it:**
Instead of only checking distance, the headset should factor in controller and head velocity to estimate time-to-collision. If a hand is moving fast toward a wall, the warning should trigger much earlier, combining a visual cue with a sharp haptic pulse on the controller. On top of that, scanning a simple 3D room mesh during setup would let the system catch tables and low ceilings, fading in only the wireframe or passthrough view of the nearby obstacle instead of cutting the whole screen to camera view.

The main downside is false alarms in small rooms, so the speed check should only trigger when movement is directed straight toward an obstacle, not parallel to it.

## Scenario 2: Bystanders or Pets Walking into the Play Area

![A VR player swings a motion controller close to a person standing beside her.](scenario-2-bystander.png)

A different problem happens in shared rooms. Even if the play space starts empty, a roommate, child, or pet can walk in quietly while the user has headphones on. The user cannot see them, and the bystander often misjudges how far the user might swing or step.

**How to fix it:**
Safety here needs to work in both directions. For the VR user, the headset's outward cameras can run lightweight person/pet detection and reveal the intruder progressively, similar to the engagement-dependent Augmented Virtuality idea from McGill et al. (CHI 2015): a directional audio cue or small edge indicator when someone enters an outer buffer zone, followed by a translucent passthrough silhouette once they get within arm's reach. For bystanders, simple external cues help a lot, such as a textured floor mat marking the play boundary (which the user can also feel with their feet) and a visible status LED on the headset when high-motion play is active.

Front-facing headset cameras still leave a blind spot behind the user, so full 360-degree coverage would eventually need either rear-facing sensors on the strap or an external room camera.

## References

- SpotlightTV, *VR Fails Compilation*: https://www.youtube.com/watch?v=YrGYgWdDTIU&ab_channel=SpotlightTV
- McGill, M., Boland, D., Murray-Smith, R., & Brewster, S. (2015). *A Dose of Reality: Overcoming Usability Challenges in VR Head-Mounted Displays*. CHI 2015.
