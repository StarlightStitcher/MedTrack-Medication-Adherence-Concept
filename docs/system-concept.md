# System Concept

## Purpose

MedTrack explores a low-complexity way to help users record medication-related interactions and review their routines. The concept pairs a prescription-bottle accessory with a mobile application.

## Original electronic-cap architecture

The first design concept included:

| Element | Intended role |
|---|---|
| Magnet and reed switch | Detect a change in bottle-cap state |
| Microcontroller | Process sensor events and manage logic |
| Real-time clock (RTC) | Provide time references for event records |
| LED / optional display | Provide local user feedback |
| Rechargeable battery | Power the electronics |
| Mobile application | Configure schedules, review event history, and receive notifications |

The project drawings illustrate an exploded, layered cap concept. They are design illustrations, not manufacturing drawings or evidence of a fabricated assembly.

## NFC-based architecture

The second concept consists of two main parts:

**Bottle-side component**
- Removable NFC tag.
- Insulating layer described in the project materials.
- Adhesive attachment intended to allow transfer to another compatible cap.

**Phone-side component**
- NFC-capable mobile device.
- Application for medication and schedule entry.
- Timestamp log and reminder logic.
- User-controlled sharing and privacy settings.

## Intended workflow

1. A user enters medication information and a schedule in the application.
2. The NFC tag is placed inside a compatible prescription-bottle cap.
3. The user taps the phone to the tag to log an interaction.
4. The application records the timestamp.
5. The application compares the timestamp with the schedule and can issue reminders based on the configured rules.

## What the system can and cannot infer

An NFC tap can document that the tag was scanned at a particular time. It does not directly sense a pill leaving the container or confirm ingestion. Likewise, the original reed-switch concept could record bottle opening, but opening alone would not establish that medication was taken.

The application should therefore describe its records as interaction or access logs, not verified dose administration.
