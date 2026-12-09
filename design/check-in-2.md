# Can morning fog supplement irrigation?

**Team One · Tatweer Hackathon · Environment track · Check-in 2 · 9 December 2026**

**Stage:** Prototype in development. Our first deliverable is this concept design and measurement plan. Build photos, field observations and team yield measurements are pending.

## Proposed collection system

Fog contains suspended liquid droplets. On a passive net, some follow the airflow around the mesh and escape. We want to test whether electrostatic assistance brings more droplets to the collection surface. Once droplets merge, gravity carries the water into a gutter. The first prototype will drain into a measuring vessel so we can quantify what a grower might actually receive.

```mermaid
flowchart TD
  fog["Morning fog"] --> mesh["Collection mesh"]
  panel["Small solar panel"] --> battery["Rechargeable battery"]
  battery --> control["ESP32 timer and run log"]
  battery --> assist["Enclosed electrostatic collection stage"]
  control -->|Schedules run| assist
  assist -->|Guides fog droplets| mesh
  mesh --> gutter["Drainage gutter"]
  gutter --> vessel["Graduated vessel"]
```

*Concept diagram. Arrows describe component functions. The collection stage is shown as a subsystem pending engineering review.*

## How we will test the idea

| Step | What we will do | Evidence to keep |
| --- | --- | --- |
| Establish drainage | Add a known volume of water to the mesh and measure what reaches the vessel after a fixed drain time. | Input and recovered mL, drain time, photo of the setup |
| Measure the passive baseline | Expose the mesh to a repeatable fog source with assistance off. Start with a dry collector and an empty vessel. | Run ID, area, exposure time, fog setting, airflow, collected mL |
| Compare assisted collection | Repeat with the same mesh, exposure and drain time. Alternate run order over at least three matched pairs. Meter total device energy for each run. | Paired results, Wh at the battery output, any leaks or interruptions |
| Check field relevance | If the gain repeats, repeat the comparison in natural fog. Record fog duration, wind and weather, including mornings that yield zero. | Water per morning and per square metre, daily battery use, measured water demand for a representative planting |

For each pair, subtract passive volume from assisted volume. Report the difference in mL alongside both raw readings. Report yield per area and time in mL/m²/h. Divide extra mL by extra Wh only when the energy difference is positive and measurable. A zero passive reading still permits an absolute comparison. Retain weak and zero-yield runs.

**Decision for the next build.** Move to field trials if the additional volume is repeatable and exceeds the uncertainty of the volume measurement. Assess solar sizing and irrigation coverage using measured daily energy and water demand.

## Basis for the design

Damak and Varanasi (2018) demonstrated electrostatic collection of fog droplets under controlled conditions. Their study supports the capture mechanism. Yield at our site, solar autonomy and irrigation contribution remain open questions. The supplied independent demonstration informed the comparison with passive mesh. All performance figures from that demonstration belong to its creator.

[Read the peer-reviewed study in Science Advances](https://doi.org/10.1126/sciadv.aao5323)
