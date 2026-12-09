---
title: "Class Homework 2: Perceptual VR"
date: 2026-12-09T01:58:00+01:00
draft: false
tags: ["5IG01", "VR", "HCI", "Perception"]
categories: ["Lecture Homework"]
summary: "Two ACM CHI papers exploring VR experiences beyond vision: Galvanic Vestibular Stimulation for motion perception and Mouillé for fingertip wetness illusions."
---

Most commercial VR experiences focus mainly on vision and stereo audio. For this assignment, I looked at two ACM CHI papers that each engage a very different non-visual sense: one stimulates the inner ear to simulate motion, and the other combines cooling and touch to create the illusion of wetness on fingertips.

---

## Paper 1: Galvanic Vestibular Stimulation (GVS) in VR

- **Title:** *Adding Proprioceptive Feedback to Virtual Reality Experiences Using Galvanic Vestibular Stimulation*
- **Authors:** Misha Sra, Abhinandan Jain, and Pattie Maes (MIT Media Lab, ACM CHI 2019)
- **Original Paper:** https://doi.org/10.1145/3290605.3300905

### Why Add Vestibular Feedback?

In dynamic VR experiences like riding a roller coaster, racing a car, climbing, or flying in Google Earth VR, your eyes see strong turns and acceleration while your body stays completely still. That mismatch between visual motion and inner-ear balance is one of the main triggers of VR cybersickness. Mechanical motion platforms can help, but they are far too large and expensive for everyday VR setups.

![VR motion scenarios tested with GVS](gvs-scenes.png)
*VR scenarios paired with GVS proprioceptive feedback (Figure 1, Sra et al., CHI 2019).*

### How It Works & Prototype

To engage the **vestibular and proprioceptive senses**, the authors use Galvanic Vestibular Stimulation (GVS). Two small adhesive electrodes placed on the mastoid bone behind the ears send mild electrical currents synced over Bluetooth with virtual turns and tilts, nudging the vestibular nerve so users feel matching physical motion.

![Concept diagram of GVS synced with VR motion](gvs-diagram.jpg)
*Concept overview: behind-the-ear electrodes align inner-ear balance cues with virtual turns.*

Rather than building a stationary motion rig, the team built a compact wireless neck collar (MoveU) holding a small PCB and LiPo battery. It sends short stimulation pulses (averaging about 3 seconds per turn) and includes plug-and-play ports for heart rate (HR) and electrodermal activity (EDA) sensors.

![Neck-worn wireless GVS collar prototype](gvs-device.png)
*Final neck-worn wireless GVS prototype with PCB, battery, and ear electrodes (Figure 3, Sra et al., CHI 2019).*

### Study Findings

The authors ran a within-subjects study with 20 participants riding a VR roller coaster in an HTC Vive, once with GVS and once without. Participants stood so they could sway naturally and completed standard sickness, presence, and game experience questionnaires.

With GVS enabled, cybersickness dropped significantly compared to visuals alone (average total SSQ score rose to 8.0 with GVS versus 16.3 without GVS). Presence, flow, and positive affect were also significantly higher, and 85% of participants (17 out of 20) preferred the with-GVS experience because they could feel lateral g-forces on the turns.

![Presence scores with and without GVS](gvs-presence.png)
*Presence scores comparing with-GVS and without-GVS trials (Figure 8, Sra et al., CHI 2019).*

### Contributions & Limitations

- **Contributions:** Directly reduces visual-vestibular conflict and cybersickness; replaces bulky motion platforms with a portable wireless collar; increases presence, flow, and user preference (85%); supports modular biometric sensing.
- **Limitations:** Electrical current sensitivity varies widely across users, so personal calibration is required before playing; attaching adhesive electrodes behind the ears adds setup friction; the slight tingling during calibration makes fully blind sham controls hard to run; and in the study a faulty HR sensor lost biometric data for 14 of 20 participants.

---

## Paper 2: Mouillé — Wetness Illusion on Fingertips

- **Title:** *Mouillé: Exploring Wetness Illusion on Fingertips to Enhance Immersive Experience in VR*
- **Authors:** Teng Han, Sirui Wang, Sijia Wang, Xiangmin Fan, Jie Liu, Feng Tian, and Mingming Fan (ACM CHI 2020)
- **Original Paper:** https://doi.org/10.1145/3313831.3376138

### Why Simulate Wetness Without Water?

In everyday life, wetness is a key cue for recognizing objects like a cold drink, melting ice, or a soaked sponge. Bringing real water anywhere near VR headsets and electronics, however, is messy, unhygienic, and unsafe.

What makes waterless wetness possible is an interesting biological fact: human skin has no dedicated wetness receptors. Our brain infers wetness by combining **thermal cooling** with **tactile pressure and friction**. Earlier work mostly tested passive skin areas like the forearm or face, whereas *Mouillé* brings the illusion to the **fingertips** during active hand manipulation.

![Concept diagram of Mouillé fingertip wetness illusion](mouille-diagram.jpg)
*Thermal cooling and tactile cues combine on dry fingertips to simulate wetness.*

### Hardware Prototype & VR Setup

The authors built a compact handheld box with brass plates cooled by thermoelectric coolers (TECs) on the outside, and an internal servo-and-spring lock mechanism that adjusts stiffness between rigid and soft objects.

![Mouillé internal stiffness mechanism and brass cooling surfaces](mouille-hardware.png)
*Mouillé internal structure (a) and brass thermal contact surface (b) (Figure 4, Han et al., CHI 2020).*

In their VR study with 12 participants wearing an HTC Vive Pro, *Mouillé* was mounted with a Vive Tracker as a physical proxy for four virtual items across six actions: squeezing and lifting an ice cube, squeezing and lifting a cold cola bottle, squeezing a wet sponge, and scratching a wet glass table. Each condition was tested at three cooling drops: 5°C, 10°C, and 15°C below fingertip temperature.

![Participant interacting with tracked Mouillé prop in VR](mouille-setup.png)
*VR study setup using an HTC Vive Pro and the tracked Mouillé prop (Figure 6a, Han et al., CHI 2020).*

### Study Findings

Across all six tasks, stronger cooling consistently produced higher perceived wetness ratings. Participants distinguished the three simulated wetness levels with at least 89% average accuracy on the cola bottle and sponge, and up to 94–97% when lifting the ice cube or bottle, since lifting naturally combines pressure and friction. Even though their hands were completely dry, some participants felt their fingers were so wet that they asked the experimenter to wipe them.

![Wetness perception ratings across cooling levels and six VR tasks](mouille-ratings.png)
*Wetness perception ratings at T-5°C, T-10°C, and T-15°C across six tasks (Figure 7, Han et al., CHI 2020).*

### Contributions & Limitations

- **Contributions:** Extends waterless wetness illusions to active fingertip gripping, lifting, squeezing, and scratching in VR; reliably renders three distinguishable wetness levels across both hard and soft items; adds convincing material realism safely without real liquids.
- **Limitations:** At the lowest temperature (T-15°C), some users start perceiving coldness more than wetness; the sensation vanishes immediately once fingers let go (unlike real water lingering on skin); thermoelectric coolers draw power and require cooldown reset intervals between touches; and a fixed box geometry cannot match arbitrary virtual shapes.
