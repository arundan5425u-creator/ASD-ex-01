# AIM:
Design and develop a detailed 3D solid model of a stepped prismatic block component in the 3DEXPERIENCE platform, ensuring accurate geometry, dimensional precision, and proper feature alignment.

# DESCRIPTION:
The 3D solid model was created in the Part Design workbench of the 3DEXPERIENCE platform under `PartBody` using the standard reference planes (`xy`, `yz`, and `zx` planes). First, a rectangular base plate was sketched on the horizontal reference plane and extruded using the Pad feature to form the foundation of the component. Next, a vertical rectangular column was modeled rising from the center of the base plate. Finally, stepped horizontal projections were added on both sides of the vertical column at an intermediate height to achieve the final cross-stepped geometry.

The main aim of this modeling exercise is to demonstrate fundamental solid modeling workflows in 3DEXPERIENCE, including 2D sketching, geometric and dimensional constraining, and feature-based 3D extrusion. This process helped in understanding how to build multi-stepped prismatic parts cleanly within a single `PartBody` while maintaining symmetry and dimensional accuracy.

# CHALLENGES FACED TO DEVELOP:
While developing the stepped block model in 3DEXPERIENCE, maintaining exact alignment between the rectangular base, the central vertical column, and the side stepped projections was initially challenging. Ensuring all 2D sketches were fully constrained before applying Pad operations required careful attention, as under-constrained sketches caused unintended shifts in geometry. Selecting the correct sketch planes and reference edges for the upper stepped features also took practice to avoid overlapping bodies or misaligned faces. Overall, managing sketch constraints, maintaining symmetry across the reference planes, and organizing features cleanly inside `PartBody` were the primary challenges during development.

# SOLID MODELS:

<img width="1600" height="731" alt="212224080007_p1" src="https://github.com/user-attachments/assets/d7d17375-8e17-4cfe-8182-2792a8e3df7f" />

# INFERENCE:
The 3D solid model developed in 3DEXPERIENCE demonstrates how basic 2D sketches and feature-based extrusions can be combined to create a precise, multi-stepped mechanical component. It highlights the importance of proper plane selection, fully constrained sketches, and dimensional accuracy during part modeling. Overall, this exercise strengthens practical proficiency in 3D part design, feature tree management, and geometric modeling within the 3DEXPERIENCE platform.
