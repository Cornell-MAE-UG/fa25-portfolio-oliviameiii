---
layout: project
title: MAE 3270 Final Homework (Torque Wrench Design)
description: Hand calculations, materials selection and FEM of a beam-style torque wrench
technologies: [ANSYS Mechanical, CAD, FEM, Granta, Materials Selection]
image: /assets/images/torque-wrench/thumb.png
imagealt: CAD view of the square drive stub on the torque wrench bar
---

<style>
  main.container { max-width: min(1100px, 94vw); }
  main.container h2 { margin-top: 2.5rem; padding-bottom: .3rem; border-bottom: 1px solid #d9c9b4; }
  main.container h3 { margin-top: 1.75rem; }
  main.container .project-image { display: none; }
  main.container img { display: block; width: 100%; max-width: 820px; height: auto; margin: 1.5rem auto .5rem; }
  main.container p > em:only-child { display: block; text-align: center; font-size: .95rem; }
  main.container table { display: block; overflow-x: auto; width: 100%; margin: 1.25rem 0; border-collapse: collapse; }
  main.container th, main.container td { border: 1px solid #d9c9b4; padding: .4rem .7rem; }
  mjx-container[display="true"] { overflow-x: auto; overflow-y: hidden; }
</style>

*MAE 3270 · HW14*

## Problem and Requirements

I'm designing a torque wrench that shows torque by bending. I modeled it as a cantilever beam clamped at the drive and loaded 16 in away at the tip (L = 16 in). At 600 in-lbf, the tip load works out to F = T/L = 37.5 lbf.

| Requirement | Value |
| --- | --- |
| Load-point deflection at 600 in-lbf | at least 1 in |
| Safety factor, strength | 2 |
| Safety factor, crack (0.04 in crack) | 2 |
| Safety factor, fatigue (10<sup>5</sup> cycles, R = -1) | 1.5 |
| Also consider | cost, weight, recyclability, corrosion resistance, machinability |

## Baseline Design Analysis

### Model and Equations

- **Bending stress:** $$\sigma = Mc/I$$, with $$c = h/2$$ and $$I = bh^3/12$$. I think of it this way: stress rises linearly with distance from the neutral axis, so it peaks at the outer fibre of the root.
- **Tip deflection:** $$\delta = FL^3/(3EI)$$. This assumes small deflection, linear elastic behavior, Euler-Bernoulli (so I'm neglecting shear) and a uniform section.
- **Crack:** $$K = 1.12\,\sigma\sqrt{\pi a}$$, a = 0.04 in; SF<sub>K</sub> = K<sub>IC</sub> / K.
- **Safety factors:** for strength, yield divided by σ. For fatigue, the fatigue strength at 10<sup>5</sup> cycles divided by σ.

### Hand-Calculation Results

| Quantity | Baseline (M42 steel, b = 0.5 in, h = 0.45 in) |
| --- | --- |
| I | 0.003797 in<sup>4</sup> |
| Max normal stress | 35.56 ksi |
| Load-point deflection | 0.421 in (fails the 1 in requirement) |
| SF strength | 10.4 |
| SF crack | 1.06 (fails 2) |
| SF fatigue | 4.22 |
| Weight / cost | 1.044 lb / \$6.26 |

### FEM of the Baseline (ANSYS Mechanical 2026 R1)

For the FEM, I used a 16.5 x 0.45 x 0.5 in bar with a 3/8 in square drive stub (0.5 in tall). The material is M42 (E = 32 Msi, ν = 0.3, density 0.29 lb/in³). I put a Fixed Support on the five stub faces, a 37.5 lbf load in -y on the end face, and used a 0.08 in element size.

| Result | Hand | FEM | Difference |
| --- | --- | --- | --- |
| Tip deflection | 0.421 in | 0.4284 in | +1.8% |
| Max principal stress | 35.56 ksi | 83.2 ksi (at the drive/bar junction) | 2.3 times higher |

![Figure 1: baseline FEM directional deformation]({{ "/assets/images/torque-wrench/baseline-deflection.png" | relative_url }})

*Figure 1. Baseline FEM, directional deformation (y)*

![Figure 2: baseline FEM maximum principal stress]({{ "/assets/images/torque-wrench/baseline-stress.png" | relative_url }})

*Figure 2. Baseline FEM, maximum principal stress*

## Hand vs. FEM Comparison

**Stress.** The FEM maximum (83.2 ksi) is much higher than the hand value (35.56 ksi) because it sits at the drive/bar junction. The load passes through a small stub into the bar and turns a sharp corner, which concentrates stress. The hand value is the nominal Mc/I of a straight beam and ignores that geometry. However, a sharp inside corner is a stress singularity, so the peak keeps growing as the mesh is refined. It shows where the problem is, not a converged number. To improve the design, I'd add a fillet.

**Deflection.** FEM (0.428 in) is slightly larger than hand (0.421 in). The hand formula assumes a perfectly rigid clamp and neglects shear. In the FEM the root is held only by the stub, so it rotates slightly, and shear deformation is included. Shear/bending deflection is about (E/G)(h/L)², which is small for a slender beam, so the hand value is still good.

## Improved Design and Justification

### Design History

My first screening used approximate property values, and it picked 7075-T6 at b = 0.80 x h = 0.40 in. Then I looked the material up in Granta, and three of my assumed values turned out to be too optimistic:

| Property (7075-T6) | First draft | Granta |
| --- | --- | --- |
| Fatigue strength, 10<sup>5</sup> cycles, R = -1 | 45 ksi | about 30 to 37 ksi (used 30) |
| Fracture toughness | 27 ksi√in | 24.2 to 24.4 ksi√in |
| Price | \$1.6/lb | \$2.57 to 2.87/lb |

With those values, the 0.80 x 0.40 design only had a fatigue SF of 1.07 (it needs 1.5), so I dropped it. I re-ran the search and got the final design below.

For a rectangular cantilever, $$\delta = \sigma L^2/(3Ec)$$. I noticed deflection depends only on the allowed stress, the modulus and the depth h. To get 1 in, I want a high σ<sub>allow</sub>/E (spring-like material), with stress set by the tightest of three limits:

$$\sigma_{allow} = \min\left(\frac{\text{yield}}{2},\ \frac{K_{IC}}{2 \times 1.12\sqrt{\pi \times 0.04}},\ \frac{\sigma_{fatigue,\,10^5}}{1.5}\right)$$

I think the baseline failed because M42 is stiff (E = 32 Msi) but not very tough (K<sub>IC</sub> = 15 ksi√in). Crack growth limits the stress to about 19 ksi, and with such a stiff modulus I only get 0.42 in of deflection at that stress.

At fixed stress, $$\sigma = 6M/(bh^2)$$ is constant, so bh² is fixed. Then $$\delta = 4FL^3/(Ebh^3)$$: smaller h gives more deflection, and a larger b holds stress constant. I think the limit is lateral-torsional buckling and awkward ergonomics for a very wide strip.

### Granta Data Used

| Property | 7075-T6 | Ti-6Al-4V (aged) |
| --- | --- | --- |
| Young's modulus | 10 to 11 Msi (used 10.4) | 16.1 to 17.3 Msi (used 16.5) |
| Yield strength | 66.7 to 76.9 ksi (used 66.7) | 148 to 157 ksi (used 148) |
| Tensile strength | 76.9 to 84.1 ksi | 160 to 184 ksi |
| Fracture toughness | 24.2 to 24.4 ksi√in | 74.6 to 91 ksi√in |
| Fatigue, 10<sup>7</sup> cycles, R = -1 | 22 to 24.4 ksi | 88.9 to 92.5 ksi |
| Fatigue, 10<sup>5</sup> cycles (chart estimate) | about 30 to 37 ksi (used 30) | about 97 ksi lower edge (used 95) |
| Density | 0.100 to 0.102 lb/in³ | 0.16 lb/in³ |
| Price | \$2.57 to 2.87/lb (used 2.72) | \$10.8 to 12.4/lb (used 11.6) |
| Recyclable | Yes; 34% recycled fraction in supply | Yes; 49% recycled fraction in supply |
| Corrosion | Fresh water excellent, salt water acceptable; stress-corrosion cracking highly susceptible | Fresh and salt water excellent; stress-corrosion cracking susceptible in chloride |
| Machinability | 250 sfm; hot forming excellent; weldability poor | 39 sfm machining speed; hot forming acceptable, cold forming limited; weldability good |

### Materials Screening

| Material | b x h (in) | δ (in) | σ (ksi) | SF str / crack / fat | Weight (lb) | Cost | Data |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M42 | none feasible | | | | | | handout |
| 6061-T6 | 1.56 x 0.34 | 1.00 | 20.0 | 2.0 / 3.7 / 1.5 | 0.83 | \$1.00 | approx. |
| 4340 Q&T | 0.49 x 0.35 | 1.01 | 60.0 | 2.5 / 2.5 / 1.5 | 0.78 | \$0.70 | approx. |
| 7075-T6 | 1.705 x 0.325 | 1.01 | 20.0 | 3.3 / 3.0 / 1.5 | 0.90 | \$2.44 | Granta |
| Ti-6Al-4V | 0.20 x 0.535\* | 1.22 | 62.9 | 2.4 / 3.0 / 1.5 | 0.27 | \$3.18 | Granta |

### Recommendation: Ti-6Al-4V (aged), b = 0.25 in, h = 0.52 in

**Pros**

- **Weight:** 0.33 lb, about a third of the baseline (1.04 lb) and of the 7075 option (0.98 lb).
- **Cost:** about \$3.86 of material versus \$6.26 for the baseline; not the cheapest (4340 and 6061 are cheaper on paper) but below the baseline.
- **Corrosion:** titanium resists fresh and salt water well (Granta: excellent), but Granta also lists it as susceptible to stress-corrosion cracking in chloride. 7075 is rated highly susceptible and 4340 rusts.

**Cons**

- Titanium is harder to machine and costs more per pound, so real manufacturing cost will exceed the initial material cost.

**Why not other options?**

- **7075:** it works only as a very wide strip and is marginal on fatigue. It's the cheaper alternative.
- **4340:** cheapest and light enough, but it is prone to corrosion and rust.

### Requirements Check (Hand Calculation)

| Requirement | Result | Required | Pass |
| --- | --- | --- | --- |
| Tip deflection | 1.059 in | at least 1 in | yes |
| Max stress | 53.25 ksi | n/a | n/a |
| SF strength (yield 148 ksi) | 2.78 | 2 | yes |
| SF crack (K<sub>IC</sub> 74.6 ksi√in, a = 0.04 in) | 3.53 | 2 | yes |
| SF fatigue (95 ksi at 10<sup>5</sup>, R = -1) | 1.78 | 1.5 | yes |
| Weight | 0.333 lb (CAD with stub and end block: 0.354 lb) | n/a | n/a |
| Material cost (about \$11.6/lb) | about \$3.86 | n/a | n/a |

## Final CAD and FEM

For the CAD, I made the bar 16.5 x 0.52 x 0.25 in, with a 0.5 in end block behind the drive. The 3/8 in square drive stub is 0.5 in tall and sits 0.5 in from the end. The volume is 2.215 in³ and the weight is 0.354 lb. One thing to flag: the drive figure in the handout was a hand sketch, so I read it as 3/8 in square and 0.5 in tall.

![Figure 3: full CAD model of the wrench]({{ "/assets/images/torque-wrench/final-cad.png" | relative_url }}){: style="max-width: 100%;"}

*Figure 3. Final CAD model, full wrench (rendered from the STEP file)*

![Figure 4: close-up of the square drive stub]({{ "/assets/images/torque-wrench/drive-stub.png" | relative_url }}){: style="max-width: 500px;"}

*Figure 4. Close-up of the 3/8 in square drive stub*

### FEM Setup (ANSYS Mechanical 2026 R1)

1. **Engineering Data:** Ti-6Al-4V with E = 16.5 Msi, ν = 0.36, density 0.16 lb/in³ and yield 148 ksi.
2. **Geometry:** built from DesignModeler boxes with the dimensions above (volume 2.2153 in³, which matches the CAD).
3. **Fixed Support:** on the five drive-stub faces.
4. **Force:** 37.5 lbf in the -y direction on the end face.
5. **Mesh:** 0.08 in element size, then Directional Deformation (y) and Maximum Principal Stress.

### Results

| Result | Hand | FEM | Difference |
| --- | --- | --- | --- |
| Tip deflection | 1.059 in | 1.0625 in | +0.3% |
| Max principal stress | 53.25 ksi (nominal) | 64.2 ksi (at the drive/bar junction) | +20% |

![Figure 5: final design FEM directional deformation]({{ "/assets/images/torque-wrench/final-deflection.png" | relative_url }})

*Figure 5. Final design FEM, directional deformation (y)*

![Figure 6: final design FEM maximum principal stress]({{ "/assets/images/torque-wrench/final-stress.png" | relative_url }})

*Figure 6. Final design FEM, maximum principal stress*

### Safety Factors Using the FEM Peak Stress (64.2 ksi)

- **Strength:** 148 / 64.2 = 2.31, and it needs 2, so it passes.
- **Crack:** K = 1.12 x 64.2 x √(π x 0.04) = 25.5 ksi√in, so SF = 74.6 / 25.5 = 2.93. It needs 2, so it passes.
- **Fatigue:** 95 / 64.2 = 1.48, and it needs 1.5. So it's essentially at the limit and slightly under. I think this is conservative, since the peak is at a sharp corner and I used the lower-edge fatigue value, but I'd rather say it honestly. A fillet of about 0.1 in at the stub base, or a slightly larger b, would probably fix it. I didn't run that version, so I can't say what its stress would be.

Why does the final design show only +20% over nominal while the baseline showed 2.3 times? I'm not sure I can isolate that. Both used the same coarse mesh with the peak at a sharp corner, so both peaks depend on the mesh and I wouldn't present them as converged. A convergence study is the step I'm missing.

### Disclosed FEM Approximations

1. My Fixed Support covers the full 0.5 in stub, not just the upper 0.4 in.
2. I used one mesh size (0.08 in), with no convergence study and no fillet.
3. The peak stress is at a sharp re-entrant corner (a singularity), so I think it's conservative, but it depends on the mesh.
4. The peak stress I report is the maximum principal stress over the whole model.

## Summary

The final design weighs 0.354 lb (CAD) and costs about \$3.9 in material. Granta says it's recyclable (49% recycle fraction in supply), corrosion resistance is excellent in water but it is susceptible to stress-corrosion cracking in chloride, and the machining speed is only 39 sfm, so I think it's harder to machine.

## Reflection

**What else would I consider?** I'd probably try to consider ergonomics. I'm not sure that a 1.95" wide bar would be comfortable to hold. I'd also look into repeatability, user safety, pre-existing standards, finish and aesthetics.

**What would a real product still need?** Dial mechanism design, tolerance and fit analysis, manufacturing processes, surface treatment, true fatigue analysis with stress concentrations and surface finish, DFM, cost estimating, testing standards, and detailed FEM including mesh convergence and fillets.

**Where would I learn it?** I'd start by looking through text examples like tool standards documents and textbooks like Shigley's. I think a strong resource would also be talking to experienced engineers if possible or other tooling data sheets. I think there might also be some interesting hobbyists on YouTube that could go into greater depth about this information.

**Lifelong learning.** I deeply value lifelong learning because engineers are constantly designing solutions to problems. However, every single problem engineers work to solve are layered. For instance, when designing something seemingly simple like a mop, there are a lot more design considerations than just building something that is good at absorbing liquids and distributing them. How about ease of use? Storage? Ergonomics? Average applied force? Aesthetics? and more. This requires an understanding of a variety of topics and choosing to understand the customer and the audience is what separates a good engineer from a great one. Furthermore, having a varied background in a variety of subjects builds the way you think. Every single mechanical engineer is pushed through the same course line and knows the same fundamental topics, so what makes you differentiable? I think that the individual background that you bring in impacts the way you choose to design immensely. For example, I come from an arts background, and I work a lot with static structural parts. I love exploring interesting forms and analyzing if added complexity and organic form shapes can improve simple design.
