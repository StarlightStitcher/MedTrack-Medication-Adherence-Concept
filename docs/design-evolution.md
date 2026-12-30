# Design Evolution

MedTrack progressed through two concept iterations during the Spring 2026 EGRB 301 project. The transition was driven by feedback about power requirements, maintenance, ease of use, privacy, and the complexity of the original design.

## Iteration 1 — Electronic smart cap

The first proposed design was a reusable, powered prescription-bottle cap. A magnet and reed switch would detect a change in cap/bottle state. A microcontroller and real-time clock (RTC) would timestamp events and support reminder logic. The concept included a rechargeable battery, LED indicator, and an optional display and mobile application.

![Exploded illustration of the original electronic smart-cap concept](../assets/original-smart-cap-exploded.jpg)

*The exploded drawing from the original project presentation illustrates a layered cap concept. It is a design illustration, not a manufacturing drawing or photograph of a fabricated prototype.*

This architecture offered automatic detection of bottle access, but it introduced battery charging, additional electronics, packaging constraints, and more complicated mechanical integration.

## Feedback that prompted reconsideration

The project interviews raised several concerns:

- Battery replacement or charging could become a maintenance burden.
- A screen could increase power consumption.
- Phone notifications might be missed or expose private information.
- A bottle opening does not prove a dose was taken.
- A cap intended for different prescription bottles must account for differing neck/thread geometries.
- The design should stay focused on a manageable use case rather than attempting to solve every medication-management problem.

Feedback also emphasized clear reminders, low setup burden, privacy controls, durable construction, and preservation of child-resistant bottle functionality.

## Iteration 2 — MedTrack 2.0 NFC concept

The revised concept used a removable NFC tag placed inside a compatible prescription-bottle cap and paired with a mobile application. The user would tap a phone to the tag to create a timestamped log entry. The app would compare entries with a user-configured schedule and provide reminders.

![NFC tag placement concept inside a prescription-bottle cap](../assets/medtrack2-nfc-cap.jpg)

*The NFC placement concept is shown in the updated project quad chart.*

The NFC design removed the cap's powered electronics, battery, reed switch, and wireless transmission requirements. The project materials describe the tag as transferable between caps, with adhesive replacement considered as a practical limitation.

## Why the pivot matters

The change was not simply a component substitution. It changed the interaction model from automatic access detection to deliberate user logging. That tradeoff reduces hardware complexity and power needs, but it introduces dependence on the user remembering to tap.

The two iterations should therefore be evaluated as different concepts with different strengths and limitations—not presented as though the NFC design retained automatic sensing from the original cap.
