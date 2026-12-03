# CubeSat Thermal Analysis in Siemens NX

**Assembly-level spacecraft thermal simulation · Siemens NX / Simcenter 3D · Hot and cold environments · Heater assessment**

I performed the complete NX thermal simulation work for our 6U Earth-observation CubeSat project: thermal model setup, meshing, component representation, thermal connections, environmental loading, case solutions, and result interpretation.

This portfolio presents selected outcomes from that work. The editable models, complete analysis package, and full technical report are retained privately.

![Hot-case assembly temperature contour in Siemens NX](media/images/hot-case-temperature-contour.png)

## Project overview

The project examined the thermal behavior of a nominal 6U hyperspectral imaging spacecraft in Sun-synchronous low Earth orbit, inspired by the HYPSO-1 mission concept. The modeled subsystems included a HyperScape50 camera, NanoPower BPX battery, onboard computer, battery bracket, and two antenna assemblies.

The engineering objective was to compare a sunlit hot environment with an eclipse cold environment, identify vulnerable components, and assess whether local battery heating could improve cold-case temperatures.

The analysis was completed as part of an ESSE 3360 Heat Transfer and Thermal Design project at York University. The overall project and report were developed with **Liam Ripley**; **Reza Danesh Askari** carried out the NX thermal simulation work presented here.

## My thermal analysis work

- Built the assembly-level thermal representation in Siemens NX / Simcenter 3D.
- Represented the enclosure using six independently meshed aluminum shells and the internal hardware using six lumped component elements.
- Defined conductive connections between panels, component mounts, and the radiator structure.
- Applied environmental and internal heat loads and radiative heat rejection for hot and cold operating assumptions.
- Solved the steady-state cases and inspected assembly contours and individual component temperatures.
- Evaluated a battery-mounted heater and compared the improvement against temperature requirements and component limits.

## Modeling approach

The model used the Simcenter 3D Thermal/Flow Advanced Thermal steady-state solver. The enclosure was simplified to shell panels, with an Ag-FEP radiator surface on the bottom and effective solar-covered surface properties on the other faces. Electronics and mounts were represented using lumped thermal components connected to the structure.

The hot end-of-life case combined solar input, albedo, Earth infrared, and operating electronics dissipation. The cold beginning-of-life case represented eclipse, with no direct or reflected sunlight, reduced internal dissipation, and continued Earth infrared input. A third solution added a constant-power heater at the battery.

These are engineering idealizations: the results are steady-state predictions under prescribed case assumptions, rather than a transient orbital temperature history or flight qualification.

## Selected temperature results

All temperatures below are in **°C** and are taken from the project report's NX result summaries.

| Case | Assembly minimum | Assembly maximum | Interpretation |
| --- | ---: | ---: | --- |
| Hot end-of-life, archived solution | 11.841 | 22.695 | Warm-case reference; battery connectivity requires a corrected solve |
| Cold eclipse, passive | −84.298 | −82.518 | Passive design falls below the −40°C screening floor |
| Cold eclipse, 24 W battery heater | −31.870 | −16.608 | Minimum improves by 52.428 K and exceeds the screening floor by 8.130 K |

The **24 W heater was a tested constant-power case**, rather than an optimized minimum power or a selected flight hardware rating.

### Cold-case heating result

![Heated eclipse assembly temperature contour](media/images/heated-cold-case-temperature-contour.png)

Local battery heating raised the battery to **−16.608°C**, while the coolest assembly region remained at **−31.870°C**. Heat transfer through the mounts and enclosure created a larger temperature spread than in the passive cold case.

### Selected component temperatures

| Component | Passive cold | Heated cold |
| --- | ---: | ---: |
| Battery | −83.319 | −16.608 |
| Camera | −83.028 | −28.316 |
| Onboard computer | −82.518 | −22.678 |

![Selected component-node temperatures in the heated cold solution](media/images/heated-cold-case-component-temperatures.png)

### Engineering interpretation

- **Battery:** the heated result clears the report's −20°C discharge lower limit by 3.392 K, but remains below its 0°C charging lower limit. Charging would need to be inhibited at that temperature.
- **Camera:** the heated result remains 18.316 K below the report's −10°C operating lower limit. The camera was assumed inactive in eclipse; its non-operating survival limit was not established.
- **System screening:** clearing the −40°C assembly floor does not establish compliance with every component requirement. Heater feasibility also depends on available eclipse power.
- **Hot-case qualification:** the archived hot solution's battery remained at exactly 20°C, which the report identifies as inconsistent with the intended battery–bracket thermal balance. Cold-case connectivity was improved after effective component diameters were assigned; the hot-case battery result still needs a corrected solve.

## Simulation videos

| Visualization | Video |
| --- | --- |
| Hot-case thermal visualization | [Watch or download](media/videos/hot-case-thermal-visualization.mp4) |
| Heated cold-case thermal visualization | [Watch or download](media/videos/heated-cold-case-thermal-visualization.mp4) |

These are result-display animations. Their changing colors should not be interpreted as a validated transient orbital simulation. Use the static contours and report-derived tables above for the quoted temperature extrema; the hot video uses a different display scale. GitHub may open the file page before playback or download.

## Scope and limitations

The thermal model simplifies deployed geometry, detailed shadowing, individual fasteners, and component internal gradients. Radiation uses a simplified environment treatment rather than a geometric orbital view-factor analysis. Component-specific limits were not available for every modeled node, and the camera's eclipse survival remains unverified.

The model demonstrates the thermal impact of the environment and local heating. Further work includes hot-case connectivity verification, heater power-budget assessment, component-specific thermal targets, and transient orbital evaluation.

## Portfolio contents

This repository shares a project overview, selected temperature summaries, three result images, and two visualization videos. Native NX part/FEM/SIM files, solver decks, raw result databases, scripts, detailed coupling and load definitions, and the complete report are intentionally omitted. It is a presentation of engineering work, not a reproducible simulation distribution.

## Credits and use

**NX thermal simulation:** Reza Danesh Askari. **Project and report collaboration:** Reza Danesh Askari and Liam Ripley, York University.

The summary is based on the team's technical report and selected NX result exports dated December 1, 2026. Reported component limits and mission assumptions are retained as project assumptions, not independently verified manufacturer specifications. Siemens NX / Simcenter 3D is the analysis software used; vendor names do not imply endorsement.

See [NOTICE.md](NOTICE.md) for portfolio-use information.
