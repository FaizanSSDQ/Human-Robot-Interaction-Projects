# Human-Robot Interaction Projects

**Robots and wearables built for people, and the studies that ask how people experience
them: assistive robotics, wearable sensing and human-centred evaluation.**

![HRI](https://img.shields.io/badge/field-HRI%20%C2%B7%20HCI-7c3aed)
![Embedded](https://img.shields.io/badge/embedded-nRF52840%20%C2%B7%20ESP32-00A9CE)
![Methods](https://img.shields.io/badge/methods-prototypes%20%2B%20user%20studies-2f855a)

> 🔒 **Code hidden by the author.** Source files are published as stubs showing about 10 % of their
> lines; documentation, figures and study materials are complete. Request full access at
> **[faizansaleemsdq@yahoo.com](mailto:faizansaleemsdq@yahoo.com)**.

Each project has two halves: a working system (firmware, robot, tools, tests) and a study
design (research questions, protocol, consent, questionnaires, interview guide, analysis plan).

## Projects

| Project | Question | System | Status |
|---|---|---|---|
| [**Privacy-Aware Camera Robot**](privacy-aware-camera-robot) | Can people next to a camera robot tell what it is sending, and does a physical shutter and head posture help more than a light alone? | ESP32-S3 pan/tilt robot, on-device face detection and redaction before the network, consent requested by the remote side and given at the robot, fail-closed policy, audit log | core verified in simulation (95 checks); firmware written, not yet run on hardware; study designed, not yet run |
| [**Remote Lab Presence Robot**](remote-lab-presence-robot) | In a hands-on lab, does a remote student take part more through a small robot (gaze, gestures, a hand that stays up until answered, driving) than through a video call? | ESP32-S3 2WD robot with pan/tilt head and hand servo, WebSocket control with dead-man and obstacle stop, video that adapts to the Wi-Fi link, participation event log | core verified in simulation (74 checks); firmware not yet run on hardware; study designed, not yet run |
| [**Wearable-Guided Rehabilitation Companion**](rehab-companion) | Does a socially expressive companion robot change motivation and movement quality during arm exercises, compared with the same feedback as numbers? | nRF52840 + BMI270 arm band (repetition detection and scoring over BLE), ESP32 robot with OLED face, servos and buzzer, two study conditions | built and verified in simulation; study designed, not yet run |

![Privacy-aware camera robot](privacy-aware-camera-robot/docs/img/system.png)

![Remote lab presence robot](remote-lab-presence-robot/docs/img/system.png)

![Rehabilitation companion](rehab-companion/docs/img/system.png)

## Approach

- **Measure before you persuade:** a robot that praises a bad movement loses trust, so the sensing is verified first.
- **Isolate the social part:** conditions differ only in how feedback is given, never in when or what.
- **People first:** pilots with healthy adults; work with patients only with clinical partners and ethics approval; pseudonymous data; no video recorded by any study.
- **Privacy by construction:** cameras redact on the device, the person in the room has the last word, and the robot shows what it is doing.
- **Open methods:** questionnaires, analysis scripts and protocols are written before data collection and kept in the repository.

---
## 👤 About the Author

**Faizan Saleem Siddiqui**, Embedded Firmware Engineer | Visiting Faculty | Research Scholar

Electronics engineer with 2+ years of experience in embedded systems and firmware development.
I build firmware for **BLE wearables** and **Bluetooth TWS audio devices** on Nordic nRF52 (Zephyr /
nRF Connect SDK), including **secure OTA updates (MCUboot, signed images)**, **low-power battery
management** and **charging-case firmware**. My background also covers STM32 and ESP32 with
FreeRTOS, real-time data acquisition, digital signal processing, industrial IoT, and Python tooling
for data, automation and machine learning.

- 🎓 MS Electronics, Quaid-i-Azam University, Islamabad (BS Electronics: 1st position, merit scholar)
- 🧑‍🏫 Visiting Faculty Member, Quaid-i-Azam University: teaching Real-Time Systems (STM32, FreeRTOS),
  Microcontroller Interfacing (ESP32) and AI/ML on Embedded Devices (TinyML)
- 🔬 Former Research Assistant, Autonomous Vehicle Engineering (COMSIP Lab, QAU)
- 🌍 Open to embedded / firmware engineering opportunities worldwide

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Faizan%20Saleem%20Siddiqui-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/faizan-saleem-siddiqui-4411bb247/)
[![GitHub](https://img.shields.io/badge/GitHub-FaizanSSDQ-181717?logo=github&logoColor=white)](https://github.com/FaizanSSDQ)
[![Email](https://img.shields.io/badge/Email-faizansaleemsdq%40yahoo.com-6001D2?logo=yahoo&logoColor=white)](mailto:faizansaleemsdq@yahoo.com)

<p align="center">
  <a href="https://faizanssdq.github.io"><img src="https://img.shields.io/badge/Visit%20My%20Website-faizanssdq.github.io-E2BD55?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=232326" alt="Visit My Website" height="42"></a>
</p>

© Faizan Saleem Siddiqui. All rights reserved. The source code of these projects is not published.
