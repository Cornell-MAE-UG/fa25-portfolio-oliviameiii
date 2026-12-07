---
layout: project
title: MAE 3230 FMD Fan Dissection
description: Fluid mechanics analysis of a portable cross-flow tower fan, presented as a team video
technologies: [Excel, Control Volume Analysis, Dimensional Analysis, Autodesk Fusion, Video Production]
image: /assets/images/fan/fan-teardown-photos.jpg
imagealt: Disassembled portable tower fan with labeled parts
---

<div style="position: relative; padding-bottom: 56.25%; height: 0; max-width: 800px; margin: 0 auto 1.5em;">
<iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" src="https://www.youtube.com/embed/FUiYrONr2lo?si=88FiFxRMWiF4ziXB" title="MAE 3230 fan dissection video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## What I Did vs. My Teammates

This was a four-person team project. I did the calculations for the project and helped with the voice-over. I also helped dissect the fan, organize the parts, and take photos and videos. I helped determine which equations to use and formatted the calculations so they work as visuals within the video. I also created the graphs that analyze a range of fan speeds and show how speed affects calculated values such as Reynolds number, blade tip speed (U<sub>tip</sub>) and angular velocity. I built the graphs and the formulas for each calculated value in Excel.

My teammates contributed as follows. Labhya helped me with the dissection, recorded voice-overs and worked on the CAD. Lisa worked on the script for the video, helped dissect the fan and helped present our findings. Josie did the beginning dissection, recorded and reviewed footage, and edited the video. Everyone took part in organizing meetings and coordinating the work.

## About the Project

For MAE 3230 (Fluid Mechanics), our team dissected a portable tower fan (sold online as a portable air conditioner) to see how its cross-flow impeller and housing shape the direction, speed and performance of the airflow. The system is simple: a cross-flow impeller driven by a 12 V DC motor, an inlet through slots in the rear housing, and a louvered outlet grille. We documented the teardown with photos and video, modeled the parts in Autodesk Fusion from caliper measurements, and then analyzed the fan with a control volume model, a speed sweep and a power check.

**Measured geometry.** The impeller is 44.5 mm in diameter and 226 mm long, with 24 forward-curved blades about 11 mm in chord, divided into six bays by support rings. Air enters through 60 slots in the rear housing, crosses the blade row inward, crosses it a second time, and leaves through the grille. The flow is nearly two-dimensional along the rotor, so flow rate scales with its length, which is why the rotor is long and slim.

**Mass conservation.** We drew a control volume around the whole fan. The inlet is 22.5 in² gross with 14.2 in² open (63% open), and the outlet is 21.4 in². For steady, incompressible flow, mass in equals mass out:

$$A_{in}U_{in}=A_{out}U_{out}$$

This gives an inlet-to-outlet speed ratio of about 0.66, so air accelerates through the restricted rear slots before slowing into a wider exit jet.

**Speed sweep.** We could not measure the rotor speed, so we swept a hypothetical 0 to 2500 RPM. Angular velocity, blade tip speed and impeller Reynolds number all rise linearly with speed.

| N (RPM) | ω (rad/s) | U<sub>tip</sub> (ft/s) | Re<sub>D</sub> |
| --- | --- | --- | --- |
| 500 | 52.4 | 3.82 | 3,450 |
| 1000 | 104.7 | 7.64 | 6,900 |
| 1500 | 157.1 | 11.45 | 10,351 |
| 2000 | 209.4 | 15.27 | 13,801 |
| 2500 | 261.8 | 19.09 | 17,251 |

**Power check.** At 12 V and 0.12 A the fan draws about 1.44 W. If all of that became kinetic energy of the exiting air, the exit speed could be at most about 18.3 ft/s, or about 163 CFM, a ceiling no real fan can reach. At a representative 1500 RPM, taking the exit speed as the blade tip speed, the useful pressure rise is only about 0.153 lbf/ft². Adding a minor loss of K = 2 across the grille raises the rotor pressure rise to about 0.459 lbf/ft², so about two-thirds of it is lost at the grille.

## Teardown Photos and Video

![Disassembled tower fan with labeled parts: front housing and grille mounting frame, cross-flow impeller, rear housing and flow-guiding casing, air grille, motor, electronics and bagged screws]({{ "/assets/images/fan/fan-teardown-photos.jpg" | relative_url }}){: style="max-width: 700px; width: 100%; display: block; margin: 0 auto;"}

*Disassembled fan with each part labeled and its screws bagged.*

<video controls preload="metadata" style="max-width: 700px; width: 100%; display: block; margin: 1em auto;">
  <source src="{{ '/assets/videos/fan-teardown.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support embedded video.
</video>

*Teardown video of the portable tower fan.*

## What I Learned

1. **Fan quantities scale predictably with speed, so a short sweep reveals a lot.** Angular velocity, tip speed and Reynolds number all scale with N, reaching a Reynolds number of about 17,300 at 2500 RPM, while every pressure term scales with N². Doubling the speed roughly quadruples the pressure the fan must supply, which is why a small, low-power fan stays at low pressure rises.
2. **Bounding a design with limited data takes engineering judgment.** We never saw the fan run before taking it apart, and the online product listing had no specifications that helped, so characterizing it was difficult and much of the analysis had to be estimated. We could not measure rotor speed, torque or flow rate, so we used a control volume model and a power balance to set an upper limit and estimate losses instead. The result showed that the grille, which protects users from the blades, costs a large share of the available pressure, and that this fan suits quiet, close-range airflow rather than high-pressure ventilation.
