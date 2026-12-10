# App specification

Describe what the app should do here.
# Beam Designer

## Purpose
Shear, moment, and deflection diagrams for a beam, with a check of
whether the beam is strong and stiff enough.

## Inputs
- Simply supported or cantilever, and the span (ft)
- Point loads and uniform loads
- A steel W-shape or a lumber size

## Calculations
- Use static equilibrium: ΣFy = 0 and ΣM = 0, to find support reactions. Reactions and shear are in kips; positions and span are entered in feet; moment is in kip-ft. Use a consistent sign convention, with positive shear and sagging moment shown above the diagram axis.
- Calculate shear V(x) and moment M(x) along the beam from the reactions and applied loads. Point loads cause jumps in shear; uniform loads change shear continuously over their loaded length. Moment is the integral of shear.
- Calculate elastic deflection from EI·v''(x) = −M(x) when downward deflection is positive and sagging moment is positive, applying the selected support boundary conditions. Convert lengths to inches, loads to kip/in, and moments to kip-in for this calculation. Use E in ksi and I in in⁴; deflection v is in inches. Report downward deflection as positive.
- Calculate maximum bending stress as fb = |Mmax|/S, where Mmax is the maximum absolute moment in kip-in and S is the section modulus in in³. The result fb is in ksi. Pass if fb ≤ the selected material's allowable bending stress Fb, in ksi.
- Calculate the deflection limit as L/360, with span L converted to inches. Pass if maximum absolute deflection is ≤ this limit.
- For the initial steel example, use W12×26 properties Ix = 204 in⁴ and Sx = 33.4 in³ from the AISC Shapes Database v16.0, and assume A36 steel with E = 29,000 ksi and Fy = 36 ksi. For this educational example only, use Fb = 0.66Fy = 23.8 ksi; this is not a complete code design check. Lumber checks remain unavailable until species and grade are selected. Identify the property source and assumptions used.

## Outputs
- A beam view showing the beam, supports, and applied loads.
- Shear force, bending moment, and deflection diagrams.
- Bending check: maximum bending stress, allowable bending stress, margin (allowable minus maximum), and pass or fail.
- Deflection check: maximum absolute deflection, allowable deflection (L/360), margin (allowable minus maximum), and pass or fail.

## Look and feel
- Use a clean, professional engineering interface with a restrained mountain and nature theme.
- Use mountain imagery or illustrations as subtle visual accents; keep diagrams, inputs, and results clear and easy to read.
- Use a natural color palette inspired by mountains, forests, and sky, with strong contrast for text and engineering diagrams.
- Open with an example beam and its loads already displayed.

## Validation
20 ft simply supported W12x26 with 1 kip/ft: M = 50.0 kip-ft,
deflection 0.609 in.

## Out of scope
Continuous beams and buckling.