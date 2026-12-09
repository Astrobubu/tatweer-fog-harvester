# Roadside fog control and water recovery

Team One · Tatweer Hackathon · Environment track

## Executive summary

Team One is developing a solar-powered collector for fog-prone UAE roads. Its primary goal is to give drivers a longer sightline through a short stretch of fog. Its second goal is to recover water for potential irrigation. The first prototype will test a curved perforated metal sheet on the bench. A later closed-course trial will measure how far any visibility improvement extends from the shoulder into the middle lane.

**Progress:** The team has selected the sheet geometry and completed a concept design, component overview and validation plan. Team build photographs, water-yield measurements and visibility results are pending.

[Read the proposal](design/README.md) · [Open the illustrated PDF](design/Roadside-Fog-Concept.pdf) · [View the check-in](design/check-in-2.md)

[![PDF preview showing a roadside solar bay, the proposed clear corridor, and the water path into a tank](design/media/collection-bay.jpg)](design/Roadside-Fog-Concept.pdf)

*Proposed roadside installation. The clear middle lane illustrates the result we want to test.*

## Components

| Component | Role in the proposed module |
| --- | --- |
| Small solar panel and rechargeable battery | Supply energy during collection windows, including early morning fog. Size both from measured daily demand. |
| Voltage booster and simple wire | Provide electrostatic assistance to charge incoming fog droplets. |
| Curved perforated metal sheet | Collect droplets on a surface that allows air to pass. Drops merge and drain from its lower edge. |
| Gutter and measuring vessel | Catch drainage and measure the water that actually reaches storage. |
| ESP32 | Time the runs and log their IDs and duration so water, energy and visibility readings can be matched. |

## From reference to MVP

[![Detail of the perforated sheet in the external bench demonstration](design/media/reference-sheet.jpg)](https://www.youtube.com/watch?v=G2brxBRnRH4)

*Starting geometry. Cropped detail from the supplied Plasma Channel reference. Team One selected this sheet profile for its first test.*

| Stage | Deliverable | Evidence |
| --- | --- | --- |
| Design · available now | Component roles, proposal and seven concept views | [Illustrated proposal](design/README.md) |
| Bench MVP · planned | One collector that drains into a graduated vessel | Matched assisted and passive runs, build photos, raw mL and Wh |
| Roadside pilot · planned | Modular bays on both shoulders of a closed course | Sustained centre-lane visibility gain in metres versus an untreated reference |

[See mounting options, proposed tests and evidence requirements](design/README.md#proof-of-functionality)
