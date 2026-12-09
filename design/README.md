# Proposal · Roadside fog control and water recovery

## Executive summary

Team One is developing a solar-powered collector for fog-prone UAE roads. Its primary goal is to give drivers a longer sightline through a short stretch of fog. Its second goal is to recover water for potential irrigation. The first prototype will test a curved perforated metal sheet on the bench. A later closed-course trial will measure how far any visibility improvement extends from the shoulder into the middle lane.

**Decision at this check-in:** develop one sheet collector and measure its performance before scaling to a corridor. The design and test plan are the team's first piece of work. A working team prototype and field results remain to be demonstrated.

[Open the seven-page proposal PDF](Roadside-Fog-Concept.pdf) · [Repository overview](../README.md) · [Check-in plan](check-in-2.md)

[![Executive summary page of the PDF](media/summary.jpg)](Roadside-Fog-Concept.pdf)

## Starting example and selected design

[![Curved perforated sheet from the supplied Plasma Channel demonstration](media/reference-sheet.jpg)](https://www.youtube.com/watch?v=G2brxBRnRH4)

*External reference from Plasma Channel. The perforated sheet and its drainage edge are visible in the image. The team's prototype will use this collector geometry.*

Fog already contains liquid water. The proposed charging stage helps direct droplets onto the sheet. Drops merge there and run into a gutter. The first trial measures the volume that reaches the vessel after a fixed drain time. For humid air without fog, a separate cooled surface is a future option. Its condensate and energy use would be measured independently.

## Components and operating sequence

| Component | Role in the proposed module |
| --- | --- |
| Small solar panel and rechargeable battery | Supply energy during collection windows, including early morning fog. Size both from measured daily demand. |
| Voltage booster and simple wire | Provide electrostatic assistance to charge incoming fog droplets. |
| Curved perforated metal sheet | Collect droplets on a surface that allows air to pass. Drops merge and drain from its lower edge. |
| Gutter and measuring vessel | Catch drainage and measure the water that actually reaches storage. |
| ESP32 | Time the runs and log their IDs and duration so water, energy and visibility readings can be matched. |

The ESP32 schedules a collection window. During that window, the collection stage helps deposit droplets on the sheet. Gravity carries the water to storage. At the end of each run, the team records recovered volume and battery energy alongside the run ID.

[![PDF cutaway showing the solar panel, droplet capture, gutter and tank](media/collection-bay.jpg)](Roadside-Fog-Concept.pdf)

## Full roadside vision

Repeat the module along both shoulders over a limited road segment. Where existing light poles are suitable after structural review, the bays could span between them. Dedicated supports outside the barrier are the second option. The proposed benefit is a longer sightline in the middle of the road while fog persists around it. Crosswind and incoming fog may confine the effect to the roadside. The pilot must measure that reach.

[![Five future views of a driver sightline, pole-mounted and freestanding bays, a road model and a collection detail](media/future-views.jpg)](Roadside-Fog-Concept.pdf)

*Concept renderings. Crash reduction is the longer-term motivation. The first road trial measures visibility.*

## Proof of functionality

| Stage | Comparison | Evidence and decision |
| --- | --- | --- |
| Current design | External sheet reference and team concept | The PDF documents geometry, component roles, mounting options and the measurement plan. |
| Bench MVP | Use the same sheet, fog exposure, collector area, run time and drain time. Alternate assisted and passive runs over at least three matched pairs. | Photograph the build and record each run's ID, water volume, energy, timing, wind and leaks. Publish raw readings and instrument uncertainty. Advance if additional recovered water repeats above measurement uncertainty. |
| Closed-course pilot | Compare the treated section with a simultaneous untreated reference during changing fog. Measure driver-height optical range near the shoulder and in the middle lane. | Report metres gained, duration, wind direction and speed, time for fog to return, water recovered and Wh. Advance only if the centre-lane improvement repeats beyond measurement uncertainty. |
| Water reuse and scale | Compare daily usable yield with a measured irrigation need and solar supply with daily energy demand. | Check water quality for the proposed use. Retain water recovery as a separate outcome if the visibility effect stays local. |

## References

- [Plasma Channel demonstration of the collector](https://www.youtube.com/watch?v=G2brxBRnRH4)
- [Damak and Varanasi, controlled electrostatic fog collection experiments](https://doi.org/10.1126/sciadv.aao5323)
- [Study comparing fog-collector geometries](https://www.mdpi.com/2073-8994/17/9/1578)
- [FHWA overview of road visibility measurement](https://ops.fhwa.dot.gov/weather/mitigating_impacts/interactive_ess.htm)
