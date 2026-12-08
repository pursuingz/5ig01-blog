---
title: "Class Homework 2: Perceptual VR"
date: 2026-12-08T22:08:00+01:00
draft: false
tags: ["IGD301", "VR", "HCI", "Perception"]
categories: ["Lecture Homework"]
summary: "Notes on two ACM CHI papers using non-visual senses in VR: galvanic vestibular stimulation and fingertip wetness illusions."
---

Most VR headsets only really cover vision and audio. For this week's assignment, I looked at two ACM CHI papers that bring in other senses in very different ways: one targets the inner ear to simulate motion, and the other uses cooling and touch to make dry fingertips feel wet.

## 1. Galvanic Vestibular Stimulation for VR Motion

- **Title:** *Adding Proprioceptive Feedback to Virtual Reality Experiences Using Galvanic Vestibular Stimulation*
- **Authors:** Misha Sra, Abhinandan Jain, Pattie Maes (MIT Media Lab, ACM CHI 2019)
- **Link:** https://doi.org/10.1145/3290605.3300905

![Concept diagram of GVS synced with VR motion](gvs-diagram.jpg)

When you play a driving, flying, or rollercoaster game in VR, your eyes see turns and acceleration while your body stays completely still. That mismatch is one of the main reasons people get cybersickness. In this paper, the authors focus on **vestibular and proprioceptive perception** by building a small wireless wearable that attaches two electrodes behind the ears. Over Bluetooth, the device sends tiny electrical currents (Galvanic Vestibular Stimulation, or GVS) timed with virtual turns and tilts, nudging the inner ear so you actually feel a sense of movement.

Rather than relying on huge motion platforms, the prototype stays lightweight and also includes heart rate and skin-conductance sensors. In their study with 20 participants, adding GVS significantly reduced cybersickness and led to higher immersion ratings compared to visuals alone. Adding the vestibular sense here is not just for extra realism; it directly fixes a sensory conflict that otherwise makes VR uncomfortable to use.

## 2. Mouillé: Wetness Illusion on Fingertips

- **Title:** *Mouillé: Exploring Wetness Illusion on Fingertips to Enhance Immersive Experience in VR*
- **Authors:** Teng Han, Sirui Wang, Sijia Wang, Xiangmin Fan, Jie Liu, Feng Tian, Mingming Fan (ACM CHI 2020)
- **Link:** https://doi.org/10.1145/3313831.3376138

![Concept diagram of Mouillé fingertip wetness illusion](mouille-diagram.jpg)

What stood out to me in this paper is that human skin has no dedicated wetness receptors. We judge whether something is wet by combining **thermal cooling** (from evaporation or heat transfer) with **tactile and friction cues**. While earlier studies mostly tested wetness illusions on the forearm or face, *Mouillé* focuses on the fingertips during active actions like gripping, lifting, and squeezing. The authors built a fingertip haptic device combining thermoelectric cooling with tactile/force feedback, and tested it in VR demos with a melting ice cube, a cold cola bottle with condensation, and a wet sponge.

In their user studies, rapid cooling paired with matched tactile cues reliably created a feeling of wetness on dry fingers. Participants could tell apart three different levels of simulated wetness, and the effect worked on both hard and soft objects of different weights. Bringing real water anywhere near VR headsets and controllers is messy and impractical, so faking wetness through temperature and touch is a clean way to make virtual objects feel much more convincing.

## Short Reflection

I like that neither paper tries to rebuild physical reality with heavy machinery or real liquids. Instead, both take advantage of how human perception combines cues, getting much stronger presence out of compact wearables. Still, both approaches run into practical limits around calibration: people react quite differently to electrical stimulation behind the ears, and thermoelectric modules need power and cooldown time when switching quickly between objects.
