# MedTrack — Medication Adherence Concept

![MedTrack design concept banner](assets/medtrack-banner.png)

![Project status](https://img.shields.io/badge/status-design%20concept-7b6aa8)
![Project type](https://img.shields.io/badge/project-biomedical%20engineering-527c9a)

**A user-centered medication-adherence concept exploring simple ways to record medication access and support consistent routines.**

MedTrack is an academic biomedical engineering design project developed in EGRB 301 at Virginia Commonwealth University. The project explored how a prescription-bottle accessory and a companion mobile experience could help users remember medication routines through timestamp records and reminders.

> **Project scope:** MedTrack is a design concept, not a fabricated or validated prototype. The repository documents the design process, proposed architecture, research, and evolution of the concept. No functional performance or clinical benefit is claimed.

## Project evolution

The project developed through two distinct design iterations. Keeping both is important: the change in direction reflects feedback about usability, cost, complexity, privacy, and power requirements.

### 1. Original electronic smart-cap concept

The initial concept used a reusable prescription-bottle cap with a magnet and reed switch to detect bottle access. A microcontroller and real-time clock (RTC) would record timestamps, while a local LED/display and connected mobile application would support reminders.

![Exploded illustration of the original electronic smart-cap concept](assets/original-smart-cap-exploded.jpg)

*Original smart-cap design illustration from the course presentation. This is a conceptual drawing, not a photograph or evidence of a fabricated prototype.*

Proposed elements included:
- Reed switch and magnet to detect cap/bottle state changes.
- Microcontroller and RTC for event timing and reminder logic.
- LED indicator and an optional display.
- Rechargeable battery.
- Mobile application for schedules, timestamp history, and notifications.

The early design investigation also considered water resistance, child-resistant closure compatibility, battery life, affordability, and simple setup.

### 2. MedTrack 2.0 — NFC-based concept

The second iteration simplified the design by replacing the powered electronic cap with a removable NFC tag integrated inside a compatible prescription-bottle cap.

![NFC tag placement concept inside a prescription-bottle cap](assets/medtrack2-nfc-cap.jpg)

*MedTrack 2.0 NFC placement concept shown in the updated project quad chart.*

**Intended interaction**
1. The user configures medication details and a schedule in a mobile application.
2. The user taps the phone against the NFC tag when logging a medication interaction.
3. The application records a timestamp and compares the interaction with the configured schedule.
4. The application can provide reminders for upcoming or missed entries.

The NFC approach removes the need for a battery, powered sensor, and wireless radio in the cap. It was selected to reduce maintenance, cost, and hardware complexity.

## Design rationale

The design direction was informed by literature review, interviews with potential users and healthcare professionals, and comparisons with existing medication-management products.

Key considerations included:
- **Usability:** minimal setup and a familiar tap-based interaction.
- **Affordability:** avoid expensive dispensing hardware and recurring electronics maintenance.
- **Privacy and autonomy:** users should control access to their medication records and decide whether to share information.
- **Practicality:** preserve compatibility with familiar prescription containers where possible.
- **Feedback:** reminders should support routines without becoming intrusive.

## Important technical limitations

MedTrack records a user interaction or bottle-access event; it does **not** independently verify that a medication was swallowed. Opening a bottle, scanning an NFC tag, or recording a timestamp cannot by itself establish ingestion.

The NFC concept also depends on the user remembering to tap the tag. A missed scan may represent a missed logging interaction rather than a missed medication dose. The application would need to communicate this uncertainty clearly and avoid presenting adherence records as definitive proof of medication intake.

No prototype fabrication, bench validation, usability validation, or clinical testing is documented for this project. The proposed functionality remains conceptual.

## Repository contents

Documentation is organized to distinguish the two design iterations and preserve the project’s research trail.

```text
MedTrack-Medication-Adherence-Concept/
├── README.md
├── docs/
│   ├── design-evolution.md
│   ├── system-concept.md
│   ├── user-research-and-design-decisions.md
│   ├── prior-art-and-standards.md
│   └── ethics-and-limitations.md
└── assets/
    ├── original-smart-cap-exploded.jpg
    ├── medtrack2-nfc-cap.jpg
    └── README.md
```

## Project information

- **Course:** EGRB 301 — Biomedical Engineering Practicum II
- **Institution:** Virginia Commonwealth University
- **Project team:** Sarah Garza, Emma Clements, Regina Velazquez, and Xavi Goodwin
- **Project period:** Spring 2026
- **Project type:** Academic design concept

---

*MedTrack demonstrates an iterative, user-centered biomedical engineering design process. Its value in this portfolio is the reasoning behind the concept and its refinement—not a claim that a working medical device was built.*
