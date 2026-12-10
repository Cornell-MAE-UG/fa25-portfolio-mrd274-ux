---
layout: project
title: Torque Wrench Design
description: Design Project
technologies:
  - MATLAB
  - ANSYS Mechanical
  - Granta EduPack
  - CAD
---

<div class="torque-wrench-page">

<div class="project-meta">
  <p><strong>Course</strong><span>MAE 3270 — Mechanics of Engineering Materials</span></p>
  <p><strong>Institution</strong><span>Cornell University, Fall 2026</span></p>
  <p><strong>Skills</strong><span>Mechanical Design, FEA, Materials Selection, Fracture Mechanics, Fatigue Analysis</span></p>
</div>

<figure class="hero-placeholder" data-image-placeholder>
  <img src="{{ site.baseurl }}/assets/images/torque-wrench-hero.png" alt="Full isometric CAD view of the improved torque wrench">
  <figcaption>Full isometric CAD view of the improved torque wrench</figcaption>
</figure>

<h2>Project Overview</h2>

<p>Designed and analyzed a non-ratcheting, 3/8-inch drive torque wrench rated for 600 in-lbf. The objective was to maximize elastic deflection and improve measurement sensitivity while maintaining resistance to yielding, fracture, and fatigue. The design was developed through analytical calculations, material selection, CAD modeling, and finite element analysis.</p>

<section class="project-metrics" aria-label="Key project outcomes">
  <div><strong>1.185 in</strong><span>Final FEM deflection</span></div>
  <div><strong>154%</strong><span>Increase in FEM deflection</span></div>
  <div><strong>83%</strong><span>Reduction in raw material cost</span></div>
  <div><strong>38%</strong><span>Reduction in initial FEM maximum longitudinal normal stress</span></div>
</section>

<h2>Design Requirements</h2>

<table>
  <thead><tr><th>Parameter</th><th>Requirement</th></tr></thead>
  <tbody>
    <tr><td>Rated torque</td><td>600 in-lbf</td></tr>
    <tr><td>Square drive</td><td>3/8 in</td></tr>
    <tr><td>Minimum deflection</td><td>1.00 in</td></tr>
    <tr><td>Strength safety factor</td><td>≥ 2.0</td></tr>
    <tr><td>Fracture safety factor</td><td>≥ 2.0</td></tr>
    <tr><td>Fatigue safety factor</td><td>≥ 1.5</td></tr>
    <tr><td>Fatigue life</td><td>100,000 cycles</td></tr>
    <tr><td>Loading</td><td>Fully reversed, R = −1</td></tr>
    <tr><td>Assumed crack depth</td><td>0.04 in</td></tr>
  </tbody>
</table>

<h2>1. Baseline Design</h2>

<h3>1.1 Analytical Calculations</h3>

<p>The baseline design consisted of a rectangular M42 steel handle modeled as a cantilever beam subjected to lateral loading.</p>

<table>
  <thead><tr><th>Parameter</th><th>Value</th></tr></thead>
  <tbody>
    <tr><td>Effective length</td><td>16 in</td></tr>
    <tr><td>Width</td><td>0.45 in</td></tr>
    <tr><td>Thickness</td><td>0.50 in</td></tr>
    <tr><td>Young's modulus</td><td>32 Mpsi</td></tr>
    <tr><td>Poisson's ratio</td><td>0.29</td></tr>
    <tr><td>Tensile strength</td><td>370 ksi</td></tr>
    <tr><td>Fracture toughness</td><td>15 ksi√in</td></tr>
    <tr><td>Fatigue strength</td><td>150 ksi</td></tr>
    <tr><td>Density</td><td>0.29 lb/in³</td></tr>
    <tr><td>Material price</td><td>$6/lb</td></tr>
  </tbody>
</table>

<div class="equation-grid" aria-label="Governing equations">
  <div><span>Applied force</span><strong>F = T/L</strong></div>
  <div><span>Moment of inertia</span><strong>I = bh³/12</strong></div>
  <div><span>Maximum bending stress</span><strong>σ = 6T/(bh²)</strong></div>
  <div><span>Deflection</span><strong>δ = 4TL²/(Ebh³)</strong></div>
  <div><span>Strength safety factor</span><strong>X<sub>o</sub> = S/σ</strong></div>
  <div><span>Fracture safety factor</span><strong>X<sub>K</sub> = K<sub>IC</sub>/[1.12σ√(πa)]</strong></div>
  <div><span>Fatigue safety factor</span><strong>X<sub>S</sub> = S<sub>f</sub>/σ<sub>a</sub></strong></div>
</div>

<h3>Baseline Analytical Results</h3>

<table>
  <thead><tr><th>Parameter</th><th>Result</th><th>Status</th></tr></thead>
  <tbody>
    <tr><td>Applied force</td><td>37.5 lbf</td><td>—</td></tr>
    <tr><td>Maximum normal stress</td><td>35.56 ksi</td><td>—</td></tr>
    <tr><td>Deflection</td><td>0.4214 in</td><td><span class="status fail">Fail</span></td></tr>
    <tr><td>Strength safety factor</td><td>10.41</td><td><span class="status pass">Pass</span></td></tr>
    <tr><td>Fracture safety factor</td><td>1.06</td><td><span class="status fail">Fail</span></td></tr>
    <tr><td>Fatigue safety factor</td><td>4.22</td><td><span class="status pass">Pass</span></td></tr>
    <tr><td>Estimated weight</td><td>1.044 lb</td><td>—</td></tr>
    <tr><td>Estimated material cost</td><td>$6.26</td><td>—</td></tr>
  </tbody>
</table>

<p>The baseline design failed the minimum deflection and fracture safety factor requirements, motivating improvements to its geometry and material.</p>

<h3>1.2 Baseline Finite Element Analysis</h3>

<p>The upper 0.40 inches of the square drive were fixed, and a lateral force of 166.81 N was applied at the handle end.</p>

<div class="media-gallery media-gallery-three">
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/baseline-boundary-conditions.png"><img src="{{ site.baseurl }}/assets/images/baseline-boundary-conditions.png" alt="Fixed support and applied lateral force of 166.81 N"></a><figcaption>Fixed support and applied lateral force</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/baseline-directional-deformation.png"><img src="{{ site.baseurl }}/assets/images/baseline-directional-deformation.png" alt="Baseline lateral deformation contour on the X-axis"></a><figcaption>Directional deformation, X-axis</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/baseline-normal-stress.png"><img src="{{ site.baseurl }}/assets/images/baseline-normal-stress.png" alt="Baseline longitudinal normal stress contour on the Z-axis"></a><figcaption>Longitudinal normal stress, Z-axis</figcaption></figure>
</div>

<h3>Analytical vs. FEM Results</h3>

<table>
  <thead><tr><th>Parameter</th><th>Analytical</th><th>FEM</th><th>Difference</th></tr></thead>
  <tbody>
    <tr><td>Maximum normal stress</td><td>35.56 ksi</td><td>84.61 ksi</td><td>137.94%</td></tr>
    <tr><td>Load point deflection</td><td>0.4214 in</td><td>0.4669 in</td><td>10.79%</td></tr>
  </tbody>
</table>

<p><strong>Stress comparison:</strong> The FEM stress was substantially higher because the analytical beam model neglects localized stress concentrations and three-dimensional effects near the square drive.</p>
<p><strong>Displacement comparison:</strong> The relatively close agreement validates the analytical model as a reasonable first-order estimate. Differences can be attributed to shear deformation, drive compliance, and simplified boundary assumptions.</p>

<h2>2. Improved Design</h2>

<h3>2.1 CAD Geometry</h3>

<p>The handle was lengthened and narrowed to increase flexibility, while the head was reinforced and filleted to reduce localized stress concentrations.</p>

<table>
  <thead><tr><th>Feature</th><th>Baseline</th><th>Improved</th></tr></thead>
  <tbody>
    <tr><td>Effective length</td><td>16.00 in</td><td>23.00 in</td></tr>
    <tr><td>Handle width</td><td>0.45 in</td><td>0.40 in</td></tr>
    <tr><td>Handle thickness</td><td>0.50 in</td><td>0.50 in</td></tr>
    <tr><td>Head width</td><td>0.45 in</td><td>0.75 in</td></tr>
    <tr><td>Head length</td><td>—</td><td>1.00 in</td></tr>
    <tr><td>Transition length</td><td>—</td><td>1.00 in</td></tr>
    <tr><td>Drive width</td><td>0.375 in</td><td>0.375 in</td></tr>
    <tr><td>Drive height</td><td>0.50 in</td><td>0.50 in</td></tr>
    <tr><td>Drive base fillet</td><td>Sharp</td><td>R0.08 in</td></tr>
    <tr><td>Head corner radius</td><td>Sharp</td><td>R0.10 in</td></tr>
    <tr><td>Overall length</td><td>—</td><td>23.50 in</td></tr>
  </tbody>
</table>

<div class="media-gallery media-gallery-four">
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/improved-cad-isometric.png"><img src="{{ site.baseurl }}/assets/images/improved-cad-isometric.png" alt="Dimensioned isometric CAD view of the improved torque wrench"></a><figcaption>Dimensioned isometric CAD view</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/improved-cad-top.png"><img src="{{ site.baseurl }}/assets/images/improved-cad-top.png" alt="Dimensioned top view of the improved torque wrench"></a><figcaption>Dimensioned top view</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/improved-cad-side.png"><img src="{{ site.baseurl }}/assets/images/improved-cad-side.png" alt="Dimensioned side view of the improved torque wrench"></a><figcaption>Dimensioned side view</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/improved-cad-head-detail.png"><img src="{{ site.baseurl }}/assets/images/improved-cad-head-detail.png" alt="Reinforced head, fillets, and square drive detail"></a><figcaption>Reinforced head detail</figcaption></figure>
</div>

<h3>2.2 Material Selection</h3>

<p>AISI 4340 low-alloy steel, oil quenched and tempered at 425°C, was selected using Granta EduPack for strength, fracture toughness, fatigue resistance, and low material cost.</p>

<table>
  <thead><tr><th>Property</th><th>Selected Value</th></tr></thead>
  <tbody>
    <tr><td>Young's modulus</td><td>30.9 Mpsi</td></tr>
    <tr><td>Poisson's ratio</td><td>0.29</td></tr>
    <tr><td>Yield strength</td><td>178 ksi</td></tr>
    <tr><td>Tensile strength</td><td>191 ksi</td></tr>
    <tr><td>Fracture toughness</td><td>71.9 ksi√in</td></tr>
    <tr><td>Estimated fatigue strength at 10⁵ cycles</td><td>88 ksi</td></tr>
    <tr><td>Density</td><td>0.2835 lb/in³</td></tr>
    <tr><td>Material price</td><td>$0.7595/lb</td></tr>
  </tbody>
</table>

<!-- Granta screenshots not available yet. To show them, save them as
     assets/images/granta-material-properties.png and granta-fatigue-curve.png and remove these comment markers.
<div class="media-gallery media-gallery-two">
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/granta-material-properties.png"><img src="{{ site.baseurl }}/assets/images/granta-material-properties.png" alt="Granta EduPack material datasheet"></a><figcaption>Granta material properties</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/granta-fatigue-curve.png"><img src="{{ site.baseurl }}/assets/images/granta-fatigue-curve.png" alt="Granta EduPack fatigue S-N curve"></a><figcaption>Granta fatigue S-N curve</figcaption></figure>
</div>
-->

<h3>2.3 Analytical Design Verification</h3>

<table>
  <thead><tr><th>Parameter</th><th>Baseline</th><th>Improved</th></tr></thead>
  <tbody>
    <tr><td>Applied force</td><td>37.50 lbf</td><td>26.09 lbf</td></tr>
    <tr><td>Nominal bending stress</td><td>35.56 ksi</td><td>45.00 ksi</td></tr>
    <tr><td>Deflection</td><td>0.4214 in</td><td>1.284 in</td></tr>
    <tr><td>Strength safety factor</td><td>10.41</td><td><span class="status pass">3.96</span></td></tr>
    <tr><td>Fracture safety factor</td><td>1.06</td><td><span class="status pass">4.02</span></td></tr>
    <tr><td>Fatigue safety factor</td><td>4.22</td><td><span class="status pass">1.96</span></td></tr>
  </tbody>
</table>

<p>The improved handle satisfied all four analytical design requirements. The three-dimensional drive geometry and localized stresses were subsequently evaluated using FEM.</p>

<h3>2.4 FEM Setup</h3>

<p>The upper 0.40 inches of the drive were fixed, and a lateral force of 116.04 N was applied at the handle end to generate the rated torque.</p>

<div class="axis-chips">
  <span><strong>X</strong> lateral loading and deformation</span>
  <span><strong>Y</strong> vertical square drive axis</span>
  <span><strong>Z</strong> longitudinal handle direction</span>
</div>

<p><strong>Applied torque:</strong> 600 in-lbf (67.79 N·m)</p>

<!-- Boundary-condition image for the improved design not available yet. To show it, save it as
     assets/images/improved-boundary-conditions.png and remove these comment markers.
<figure data-image-placeholder>
  <a href="{{ site.baseurl }}/assets/images/improved-boundary-conditions.png"><img src="{{ site.baseurl }}/assets/images/improved-boundary-conditions.png" alt="Schematic of the improved torque wrench loading and boundary conditions"></a>
  <figcaption>Loading and boundary condition schematic (not an ANSYS screenshot)</figcaption>
</figure>
-->

<h3>2.5 FEM Results</h3>

<div class="media-gallery media-gallery-two priority-gallery">
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/improved-directional-deformation.png"><img src="{{ site.baseurl }}/assets/images/improved-directional-deformation.png" alt="Improved torque wrench lateral deformation contour"></a><figcaption>Directional deformation contour</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/improved-normal-stress.png"><img src="{{ site.baseurl }}/assets/images/improved-normal-stress.png" alt="Improved torque wrench longitudinal normal stress contour"></a><figcaption>Longitudinal normal stress contour</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/improved-principal-stress.png"><img src="{{ site.baseurl }}/assets/images/improved-principal-stress.png" alt="Maximum principal stress near the square drive"></a><figcaption>Maximum principal stress</figcaption></figure>
  <figure data-image-placeholder><a href="{{ site.baseurl }}/assets/images/improved-equivalent-stress.png"><img src="{{ site.baseurl }}/assets/images/improved-equivalent-stress.png" alt="Von Mises stress near the square drive"></a><figcaption>Von Mises stress</figcaption></figure>
</div>

<h3>Initial FEM Results</h3>

<table>
  <thead><tr><th>Parameter</th><th>Baseline</th><th>Improved</th></tr></thead>
  <tbody>
    <tr><td>Directional deformation</td><td>0.4669 in</td><td>1.1841 in</td></tr>
    <tr><td>Maximum longitudinal normal stress</td><td>84.61 ksi</td><td>52.58 ksi</td></tr>
    <tr><td>Maximum principal stress</td><td>188.08 ksi</td><td>140.87 ksi</td></tr>
    <tr><td>Maximum von Mises stress</td><td>197.44 ksi</td><td>141.13 ksi</td></tr>
  </tbody>
</table>

<p>The improved design exceeded the minimum deflection requirement and reduced the initial FEM maximum stresses. However, localized peak stresses at the fixed support boundary required further investigation.</p>

<h3>2.6 Mesh Convergence & Stress Singularity</h3>

<table>
  <thead><tr><th>Relative local mesh size</th><th>Maximum von Mises stress</th></tr></thead>
  <tbody>
    <tr><td>100%</td><td>973.05 MPa</td></tr>
    <tr><td>50%</td><td>1,147.40 MPa</td></tr>
    <tr><td>25%</td><td>1,602.70 MPa</td></tr>
  </tbody>
</table>

<figure class="mesh-chart">
  <svg viewBox="0 0 640 320" role="img" aria-label="Maximum von Mises stress increases as the mesh is refined">
    <title>Maximum von Mises Stress vs. Relative Mesh Size</title>
    <g class="chart-grid"><line x1="70" y1="45" x2="610" y2="45"/><line x1="70" y1="115" x2="610" y2="115"/><line x1="70" y1="185" x2="610" y2="185"/><line x1="70" y1="255" x2="610" y2="255"/></g>
    <g class="chart-axis"><line x1="70" y1="255" x2="610" y2="255"/><line x1="70" y1="255" x2="70" y2="35"/></g>
    <polyline class="chart-line" points="70,234 340,207 610,120"/>
    <g class="chart-dots"><circle cx="70" cy="234" r="5"/><circle cx="340" cy="207" r="5"/><circle cx="610" cy="120" r="5"/></g>
    <g class="chart-labels"><text x="70" y="285" text-anchor="middle">100%</text><text x="340" y="285" text-anchor="middle">50%</text><text x="610" y="285" text-anchor="middle">25%</text><text x="70" y="22" text-anchor="start">Maximum von Mises stress (MPa)</text><text x="70" y="220" text-anchor="end">973</text><text x="340" y="193" text-anchor="middle">1,147</text><text x="610" y="106" text-anchor="middle">1,603</text></g>
  </svg>
  <figcaption>Maximum von Mises stress increased with mesh refinement.</figcaption>
</figure>

<p>The peak stress increased by 64.71%, while directional deformation changed by only 0.10%, from 30.075 mm to 30.105 mm. The peak consistently occurred at the fixed support boundary, while nearby stresses remained relatively consistent. This indicates a likely numerical stress singularity associated with the idealized clamping condition.</p>

<h3>Stress Probes Away from the Singularity</h3>

<table>
  <thead><tr><th>Location</th><th>Equivalent Stress</th><th>Maximum Principal Stress</th></tr></thead>
  <tbody>
    <tr><td>A</td><td>80 MPa</td><td>30 MPa</td></tr>
    <tr><td>B</td><td>100 MPa</td><td>80 MPa</td></tr>
    <tr><td>C</td><td>200 MPa</td><td>300 MPa</td></tr>
  </tbody>
</table>

<h3>Safety Factor Assessment</h3>

<table>
  <thead><tr><th>Requirement</th><th>Analytical Handle</th><th>Sampled Drive Locations</th><th>Required</th></tr></thead>
  <tbody>
    <tr><td>Strength</td><td><span class="status pass">3.96</span></td><td><span class="status pass">6.14</span></td><td>≥ 2.0</td></tr>
    <tr><td>Fracture</td><td><span class="status pass">4.02</span></td><td><span class="status pass">4.16</span></td><td>≥ 2.0</td></tr>
    <tr><td>Fatigue</td><td><span class="status pass">1.96</span></td><td><span class="status pass">3.03</span></td><td>≥ 1.5</td></tr>
  </tbody>
</table>

<p>The analytical handle and sampled drive locations satisfied the respective safety factor requirements. However, these sampled values do not establish the minimum safety factors throughout the entire wrench.</p>

<p>An independent nominal square-drive torsion estimate produced an equivalent stress of approximately 94.75 ksi, giving a yield safety factor of 1.88 and an approximate fatigue safety factor of 0.93. Consequently, more realistic socket contact modeling and experimental validation would be necessary to conclusively verify drive safety.</p>

<p><strong>Important:</strong> The global singular stress values are reported transparently and are not treated as converged physical stresses.</p>

<h3>2.7 Torque Wrench Sensitivity</h3>

<p>Sensitivity is load-point deflection divided by applied torque: <strong>S = δ/T</strong>.</p>

<table>
  <thead><tr><th>Design</th><th>FEM Deflection</th><th>Sensitivity</th></tr></thead>
  <tbody>
    <tr><td>Baseline</td><td>0.4669 in</td><td>0.000778 in/(in-lbf)</td></tr>
    <tr><td>Improved, refined mesh</td><td>1.1852 in</td><td>0.001975 in/(in-lbf)</td></tr>
  </tbody>
</table>

<p>The improved design increased measurement sensitivity by approximately 154% while exceeding the minimum deflection requirement.</p>

<h3>2.8 Weight, Cost &amp; Sustainability</h3>

<p>The final solid volume was obtained from the CAD model, including the reinforced head, curved transition, handle, square drive, and fillets.</p>

<table>
  <thead><tr><th>Component</th><th>Volume (in³)</th></tr></thead>
  <tbody>
    <tr><td>Reinforced head</td><td>0.37285</td></tr>
    <tr><td>Curved transition</td><td>0.28750</td></tr>
    <tr><td>Handle</td><td>4.30000</td></tr>
    <tr><td>Square drive and fillets</td><td>0.07257</td></tr>
    <tr><td><strong>Total</strong></td><td><strong>5.03292</strong></td></tr>
  </tbody>
</table>

<div class="equation-grid compact-equations">
  <div><span>Mass</span><strong>5.03292 × 0.2835 = 1.42683 lb</strong></div>
  <div><span>Raw material cost</span><strong>1.42683 × $0.7595 = $1.08</strong></div>
</div>

<figure data-image-placeholder>
  <a href="{{ site.baseurl }}/assets/images/improved-mass-properties.png"><img src="{{ site.baseurl }}/assets/images/improved-mass-properties.png" alt="Mass properties of the improved torque wrench computed from the CAD solid"></a>
  <figcaption>Mass properties computed from the CAD solid</figcaption>
</figure>

<table>
  <thead><tr><th>Property</th><th>Baseline</th><th>Improved</th></tr></thead>
  <tbody>
    <tr><td>Weight</td><td>1.044 lb (estimated)</td><td>1.42683 lb</td></tr>
    <tr><td>Mass</td><td>—</td><td>0.64720 kg</td></tr>
    <tr><td>Raw material cost</td><td>$6.26</td><td>$1.08</td></tr>
    <tr><td>Recyclability</td><td>Yes</td><td>Yes</td></tr>
    <tr><td>Freshwater corrosion resistance</td><td>Acceptable</td><td>Acceptable</td></tr>
    <tr><td>Machinability</td><td>Average</td><td>34 sfm machining speed</td></tr>
    <tr><td>Recycled fraction in supply</td><td>—</td><td>40%</td></tr>
  </tbody>
</table>

<p>The improved design reduced estimated raw material cost by approximately 83%, although its increased length and reinforced geometry resulted in approximately 37% greater weight relative to the baseline beam estimate. The material is recyclable and has acceptable freshwater corrosion resistance, although additional protective coatings may be beneficial.</p>

<p><strong>Cost scope:</strong> These values represent raw material only, not manufacturing or heat-treatment expenses.</p>

<h2>3. Reflection</h2>

<div class="reflection-grid">
  <article><h3>Additional considerations</h3><p>Environmental, economic, safety, and aesthetic factors include manufacturing cost, material waste, ergonomics, corrosion protection, calibration accuracy, and long-term durability. Grip comfort and resistance to accidental overloading are also important for commercial use.</p></article>
  <article><h3>Additional knowledge</h3><p>Machining, heat treatment, manufacturing tolerances, torque wrench calibration, applicable industry standards, and experimental fatigue testing would be valuable areas for further study.</p></article>
  <article><h3>Learning beyond digital sources</h3><p>I would consult experienced engineers, machinists, material suppliers, technical handbooks, and industry standards. I would also collaborate with manufacturing technicians and conduct physical prototype testing.</p></article>
  <article><h3>Lifelong learning</h3><p>Engineering tools, materials, and manufacturing processes are constantly evolving. I intend to continue developing my technical skills through hands-on projects, collaboration, professional development, and exposure to different engineering disciplines.</p></article>
</div>

<h2>4. Conclusion</h2>

<p>The improved torque wrench achieved a final FEM deflection of 1.185 inches, approximately 154% greater than the baseline, while reducing estimated raw material cost by approximately 83%. The project demonstrated the integration of analytical mechanics, material selection, CAD modeling, and finite element analysis, as well as the importance of investigating numerical stress singularities and recognizing simulation limitations.</p>

<p>Further socket contact modeling and experimental testing would be necessary before certifying the entire wrench for its rated torque.</p>

<p class="source-note"><strong>Material data source:</strong> Granta EduPack, Level 3, 2026 R1.<br><strong>Analysis software:</strong> ANSYS Mechanical 2026 R1 and MATLAB.<br><strong>Project collaborators:</strong> Individual project, or add collaborator names here.</p>

<dialog class="image-lightbox" aria-label="Enlarged project image"><button type="button" aria-label="Close image">×</button><img alt=""></dialog>

</div>