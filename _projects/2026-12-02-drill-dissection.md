---
layout: project
title: MAE 3260 Drill Dissection (Final Group Project)
description: Open-loop analysis of a Ryobi corded drill/driver
technologies: [MATLAB, Linearization, State Space, Transfer Functions]
image: /assets/images/drill/drill-teardown.png
imagealt: Labeled teardown photo of the Ryobi corded drill
---

<style>
  main.container { max-width: min(1100px, 94vw); font-size: 1.1rem; }
  main.container p, main.container li, main.container td, main.container th { font-weight: 400; }
  main.container h2 { margin-top: 2.5rem; padding-bottom: .3rem; border-bottom: 1px solid #d9c9b4; }
  main.container h3 { margin-top: 1.75rem; }
  main.container .project-image { display: none; }
  main.container img { display: block; width: 100%; max-width: 820px; height: auto; margin: 1.5rem auto .5rem; }
  main.container p > em:only-child { display: block; text-align: center; font-size: .95rem; }
  main.container table { width: 100%; margin: 1.25rem 0; }
  main.container th, main.container td { border: 1px solid #d9c9b4; padding: .4rem .7rem; }
  mjx-container[display="true"] { overflow-x: auto; overflow-y: hidden; }
</style>

*December 5, 2026 · MAE 3260 Final Group Project*

This page focuses on two features of a Ryobi corded 3/8 in. drill/driver: how it **reverses direction** and how its **adjustable slip clutch** limits torque. The drill is open loop: nothing measures chuck speed or torque to correct it.

## Direction Change and Adjustable Slip Clutch Analysis

### Direction Reversal

Taking a look at some of the more confounding parts of the drill is the direction reverse aspect and the torque output limiter. After looking into the motor design of the drill, we have determined that it is a universal motor. Thus, we learned that swapping the supply polarity cannot reverse the rotation direction of a universal motor. Current flips in both the field and the armature, and torque depends on their product, i × i. This is also why it runs on AC. The selector above the trigger must instead swap the armature connections relative to the field, which changes σ.

The simulation in the diagram below describes two cases. Released, coasting to near rest, then reversed, the drill mirrors its forward start with a peak of about 11 A. Flipped at full speed, back emf *adds* to the supply because R + σKω becomes negative. The electrical dynamics turn momentarily unstable and current spikes to about 85 A. This is why the selector should only be moved with the motor stopped.

![Figure 1: simulated chuck speed and current during reversal]({{ "/assets/images/drill/matlab-reversal.png" | relative_url }})

*Figure 1. Reversal near rest (solid) and at full speed (dashed). MATLAB simulation.*

### Adjustable Slip Clutch

Now diving into the adjustable slip clutch. The yellow ring numbered up to 24 is an **adjustable slip clutch**. It is not a gear shift: the speed ratio never changes. In this design, turning the ring compresses a spring that holds balls or pins against notches on the gearbox ring gear. Past a set torque they ride over the notches and click.

![Figure 2: removed gearbox, clutch ring and chuck]({{ "/assets/images/drill/gearbox-clutch-assembly.jpg" | relative_url }}){: style="max-width: 380px;"}

*Figure 2. Gearbox, clutch ring and chuck removed from the drill. The ring shows setting 24 beside the drill-bit symbol for drill mode.*

![Figure 3: open gearbox showing planetary gears]({{ "/assets/images/drill/planetary-gear-stage.jpg" | relative_url }}){: style="max-width: 380px;"}

*Figure 3. Rear view of the opened gearbox: three planet gears meshing inside an internal ring gear, part of the planetary reduction.*

$$T_{screw} = \min\,(T_{load},\; T_{set}), \qquad T_{set}\propto k_s\,x$$

Here k<sub>s</sub> is the spring stiffness and x its compression. The ring changes only the ceiling on delivered torque, like a torque wrench that clicks. It's a saturation nonlinearity set mechanically as an input rather than an active feedback control loop. Thus, this system still fits within our open loop model.

The simulation assumes the limit rises linearly, about 0.25 N·m per number, which should be checked with a torque wrench. The symbol beyond 24 is taken as drill mode, which locks the clutch. The separate keyless chuck at the tip only grips the bit.

The diagram below simulates seating a screw whose load torque climbs after the head touches. At settings 12 and 24 (about 3 and 6 N·m), torque levels off and the screw stops while the motor keeps spinning. In drill mode, torque passes 22 N·m by 3 s, enough in this model to slow the chuck below 200 rpm.

![Figure 4: simulated torque and chuck speed at two clutch settings and drill mode]({{ "/assets/images/drill/matlab-clutch-screw.png" | relative_url }})

*Figure 4. Seating a screw. Clutch calibration and load values are assumed. MATLAB simulation.*

## Supporting Model

![Figure 5: labeled teardown photo of the drill]({{ "/assets/images/drill/drill-teardown.png" | relative_url }})

*Figure 5. Teardown of the analyzed drill.*

The teardown (Figure 5) shows a commutator, brushes and a wound field, so this is a universal motor. Ratings of 120 V, 4.5 A and 1600 rpm from the [Ryobi D42 manual](https://archive.org/stream/manualzilla-id-7378194/7378194_djvu.txt) are used as stand-ins.

The motor is modeled as a series-wound universal motor, the type identified in the teardown. One electrical and one mechanical energy store give a second-order system, referred to the chuck. The selector is σ = +1 (forward) or −1 (reverse).

$$L\dot{i} = u - Ri - \sigma K i\,\omega \qquad\qquad J\dot{\omega} = \sigma K i^{2} - c\,\omega - T_L$$

| Term | Physical element | Value used |
| --- | --- | --- |
| u | supply voltage, set by trigger | 120 V at full trigger (manual) |
| R, L | winding resistance and inductance | 8 Ω, 0.05 H (estimated) |
| σKiω | back emf: spinning motor opposes the supply | K = 0.430 N·m/A² (fit to 1600 rpm) |
| σKi² | motor torque after gearing | 8.45 N·m net at 4.5 A (predicted) |
| J | armature, gears and chuck inertia | 0.017 kg·m² (armature scaled from photo, about 35 mm and 0.3 kg; gear ratio 18 assumed) |
| cω | friction and fan drag | c = 0.0058 N·m·s (from assumed 1.5 A no-load current) |

Assumptions: AC is replaced by an equivalent DC voltage, the iron does not saturate, and the gear train is rigid. Results show trends, not measured performance. Photo scaling assumes a chuck sleeve about 38 mm across, and J varies with the square of the gear ratio. The model fails for ripple at line frequency, heating and gear backlash.

The products iω and i² make the model nonlinear. Linearizing about an equilibrium (i₀, ω₀) with σ = +1 gives:

$$\begin{bmatrix}\delta\dot{i}\\ \delta\dot{\omega}\end{bmatrix} = \begin{bmatrix}-\frac{R+K\omega_0}{L} & -\frac{K i_0}{L}\\ \frac{2K i_0}{J} & -\frac{c}{J}\end{bmatrix}\begin{bmatrix}\delta i\\ \delta\omega\end{bmatrix} + \begin{bmatrix}\frac{1}{L}\\ 0\end{bmatrix}\delta u + \begin{bmatrix}0\\ -\frac{1}{J}\end{bmatrix}\delta T_L$$

At rated load the voltage-to-speed transfer function is

$$G(s)=\frac{\Delta\Omega(s)}{\Delta U(s)}=\frac{4550}{s^{2}+534s+8980}$$

## Stability and Conclusion

Both poles stay real and negative, so the linearized drill is stable and overdamped: speed changes without oscillating. The slow pole dominates, and it moves with load (Figure 6).

| Quantity | No load | Rated load |
| --- | --- | --- |
| Poles (1/s) | −0.95, −1599 | −17.4, −516 |
| Damping ratio ζ | 20.5 | 2.82 |
| Natural frequency ωn (rad/s) | 39.0 | 94.8 |
| Dominant time constant | 1.05 s | 0.057 s |
| Steady speed drop per added N·m | about 590 rpm | about 33 rpm |

![Figure 6: s-plane pole diagram, no load and rated load]({{ "/assets/images/drill/matlab-poles.png" | relative_url }})

*Figure 6. Poles in the s-plane (x), full view and zoom on the slow poles. All lie on the real axis in the left half-plane, so there is no oscillation and the system is stable. MATLAB plot.*

The last row of the table is the small-signal disturbance gain, valid only near each operating point. It shows the open-loop weakness: near no load, a small torque disturbance changes speed greatly. A speed sensor and PI controller could remove that steady-state error, within the voltage limit of the supply.

Reversal is a sign change in the motor equations, safe when the initial speed is near zero. Torque limiting is a mechanical saturation that protects the screw without measuring anything for the controller.

## References

- [Ryobi D45CK 3/8 in. Drill-Driver Operator's Manual](https://manualzilla.com/doc/7433444/ryobi-d45ck-operator-s-manual), no. 983000-473, 2004
- [Ryobi D42 operator's manual, archived text](https://archive.org/stream/manualzilla-id-7378194/7378194_djvu.txt) (ratings used in the simulation)
- Course files: MAE3260 Lecture 3W (rotating and open-loop systems); Lecture 4M (transfer functions, poles, step response)
- Figures: teardown photo of the analyzed drill and MATLAB simulations
