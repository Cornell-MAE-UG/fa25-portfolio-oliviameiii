---
layout: project
title: MAE 3260 Drill Dissection (Final Group Project)
description: Open-loop analysis of a Ryobi corded drill/driver
technologies: [MATLAB, Linearization, State Space, Transfer Functions]
image: /assets/images/drill/drill-teardown.png
imagealt: Labeled teardown photo of the Ryobi corded drill
---

*December 5, 2026 · MAE 3260 Final Group Project*

## Introduction

This analysis explains how a Ryobi corded 3/8 in. drill/driver reverses direction and how its 24-position clutch ring limits torque. The drill is open loop: the trigger and direction selector set the input, and nothing measures chuck speed or torque to correct it. A change in load changes the speed unless the user reacts.

$$\text{trigger, selector}\;\rightarrow\;u(t)\;\rightarrow\;\text{motor + gears}\;\leftarrow\;T_L\;(\text{disturbance})\;\rightarrow\;\omega(t)\;(\text{output})$$

The teardown (Figure 1) shows a commutator, brushes and a wound field, so this is a universal motor. It drives a cooling fan and an enclosed gear reduction. The unit was supplied as a D42, but the [D42 manual](https://archive.org/stream/manualzilla-id-7378194/7378194_djvu.txt) mentions no clutch, so the model number needs checking. Its ratings of 120 V, 4.5 A and 1600 rpm are used here as stand-ins.

![Figure 1: labeled teardown photo of the drill]({{ "/assets/images/drill/drill-teardown.png" | relative_url }}){: style="max-width: 600px; width: 100%; display: block; margin: 0 auto;"}

*Figure 1. Teardown of the analyzed drill.*

## Methods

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

## Direction Change and Adjustable Slip Clutch Analysis

Taking a look at some of the more confounding parts of the drill is the direction reverse aspect and the torque output limiter. After looking into the motor design of the drill, we have determined that it is a universal motor. Thus, we learned that swapping the supply polarity cannot reverse the rotation direction of a universal motor. Current flips in both the field and the armature, and torque depends on their product, i × i. This is also why it runs on AC. The selector above the trigger must instead swap the armature connections relative to the field, which changes σ.

Think of rowing: flipping both the boat and the oar stroke leaves you moving the same way. Only flipping one of them reverses you.

The simulation in the diagram below describes two cases. Released, coasting to near rest, then reversed, the drill mirrors its forward start with a peak of about 11 A. Flipped at full speed, back emf *adds* to the supply because R + σKω becomes negative. The electrical dynamics turn momentarily unstable and current spikes to about 85 A. This is why the selector should only be moved with the motor stopped.

![Figure 2: simulated chuck speed and current during reversal]({{ "/assets/images/drill/matlab-reversal.png" | relative_url }}){: style="max-width: 700px; width: 100%; display: block; margin: 0 auto;"}

*Figure 2. Reversal near rest (solid) and at full speed (dashed). MATLAB simulation.*

Now diving into the adjustable slip clutch. The yellow ring numbered up to 24 is an **adjustable slip clutch**. It is not a gear shift: the speed ratio never changes. In this design, turning the ring compresses a spring that holds balls or pins against notches on the gearbox ring gear. Past a set torque they ride over the notches and click. These internals sit inside the closed housing, so they are not visible in Figure 1.

$$T_{screw} = \min\,(T_{load},\; T_{set}), \qquad T_{set}\propto k_s\,x$$

Here k<sub>s</sub> is the spring stiffness and x its compression. The ring changes only the ceiling on delivered torque, like a torque wrench that clicks. It's a saturation nonlinearity set mechanically as an input rather than an active feedback control loop. Thus, this system still fits within our open loop model.

The simulation assumes the limit rises linearly, about 0.25 N·m per number, which should be checked with a torque wrench. The symbol beyond 24 is taken as drill mode, which locks the clutch. The separate keyless chuck at the tip only grips the bit.

The diagram below simulates seating a screw whose load torque climbs after the head touches. At settings 12 and 24 (about 3 and 6 N·m), torque levels off and the screw stops while the motor keeps spinning. In drill mode, torque passes 22 N·m by 3 s, enough in this model to slow the chuck below 200 rpm.

![Figure 3: simulated torque and chuck speed at two clutch settings and drill mode]({{ "/assets/images/drill/matlab-clutch-screw.png" | relative_url }}){: style="max-width: 700px; width: 100%; display: block; margin: 0 auto;"}

*Figure 3. Seating a screw. Clutch calibration and load values are assumed. MATLAB simulation.*

## Connection to MAE 3260 and Conclusion

Both poles stay real and negative, so the linearized drill is stable and overdamped: speed changes without oscillating. The slow pole dominates, and it moves with load (Figure 4).

| Quantity | No load | Rated load |
| --- | --- | --- |
| Poles (1/s) | −0.95, −1599 | −17.4, −516 |
| Damping ratio ζ | 20.5 | 2.82 |
| Natural frequency ωn (rad/s) | 39.0 | 94.8 |
| Dominant time constant | 1.05 s | 0.057 s |
| Steady speed drop per added N·m | about 590 rpm | about 33 rpm |

![Figure 4: s-plane pole diagram, no load and rated load]({{ "/assets/images/drill/matlab-poles.png" | relative_url }}){: style="max-width: 600px; width: 100%; display: block; margin: 0 auto;"}

*Figure 4. Poles in the s-plane (x), full view and zoom on the slow poles. All lie on the real axis in the left half-plane, so there is no oscillation and the system is stable. MATLAB plot.*

The last row of the table is the small-signal disturbance gain, valid only near each operating point. It shows the open-loop weakness: near no load, a small torque disturbance changes speed greatly. A speed sensor and PI controller could remove that steady-state error, within the voltage limit of the supply.

| Course skill | Where it appears |
| --- | --- |
| Modeling electromechanical systems | circuit loop and rotor torque balance |
| Linearization about equilibrium | iω and i² terms |
| State space and transfer functions | A matrix and G(s) |
| Poles, ζ, ωn, dominant pole | Figure 4 and table above |
| Step response and initial conditions | start-up, coast and reversal |
| Disturbance, saturation, open vs. closed loop | load torque, clutch limit, no sensor |

Reversal is a sign change in the motor equations, safe when the initial speed is near zero. Torque limiting is a mechanical saturation that protects the screw without measuring anything for the controller.

## References

- [Ryobi D42 operator's manual, archived text](https://archive.org/stream/manualzilla-id-7378194/7378194_djvu.txt)
- [Ryobi D42 listing](https://www.ebay.com/itm/185133648546)
- Course files: MAE3260_Lecture_3W(annotate).pdf (rotating and open-loop systems); MAE3260_Lecture_4M(annotate).pdf (transfer functions, poles, step response)
- Teardown photo of the analyzed drill. Universal motor and clutch mechanics: general engineering knowledge, not from the course files
- Figures: MATLAB simulation
