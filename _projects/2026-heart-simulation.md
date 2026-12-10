---
layout: project
title: Effects of Medicine on the Heart
description: Control Systems Project
technologies: System Dynamics, Feedback Control, Mathematical Modeling
image: assets/images/heart-closed-loop.png
wide_layout: true
hide_project_image: true
---

<div class="heart-simulation-page">

<p class="heart-project-kicker">CONTROL SYSTEMS <span>·</span> MAE 3260</p>

<p class="heart-project-lede">A dynamic model of heart-rate response that compares a fixed medication dose with feedback control that adjusts the input using measured heart rate.</p>

<div class="heart-project-meta" aria-label="Project details">
  <div><strong>Project</strong><span>Final Group Project</span></div>
  <div><strong>Author</strong><span>Mouhammad Dia</span></div>
  <div><strong>Focus</strong><span>System Dynamics &amp; Feedback Control</span></div>
</div>

<section class="heart-project-section">
  <h2>System Model</h2>
  <p>The heart is represented as a first-order dynamic system. Its heart rate changes in response to natural regulation, medication, and external disturbances.</p>

  <div class="heart-equation" role="math" aria-label="Rate of change of heart rate equals negative a times heart rate minus resting heart rate, minus b times medication input, plus disturbance">
    <var>dH</var>/<var>dt</var> = −<var>a</var>(<var>H</var> − <var>H</var><sub>0</sub>) − <var>b</var><var>u</var>(<var>t</var>) + <var>d</var>(<var>t</var>)
  </div>

  <div class="heart-variable-grid" aria-label="Model variables">
    <div><strong><var>H(t)</var></strong><span>Actual heart rate (bpm)</span></div>
    <div><strong><var>H</var><sub>0</sub></strong><span>Natural resting heart rate</span></div>
    <div><strong><var>u(t)</var></strong><span>Effective medication input</span></div>
    <div><strong><var>d(t)</var></strong><span>Disease- or stress-related disturbance</span></div>
    <div><strong><var>a</var></strong><span>Natural heart-rate regulation coefficient</span></div>
    <div><strong><var>b</var></strong><span>Medication effectiveness coefficient</span></div>
  </div>
</section>

<section class="heart-project-section">
  <h2>Two Control Strategies</h2>
  <p>The diagrams contrast a predetermined medication input with a closed-loop design that uses the measured heart rate to adjust the dose.</p>

  <div class="heart-diagram-grid">
    <figure>
      <img src="{{ '/assets/images/heart-open-loop.png' | relative_url }}" alt="Open-loop block diagram: constant medication enters the heart, with disease as a disturbance and heart rate as the output" loading="lazy">
      <figcaption><strong>Open loop</strong> · A constant dose is applied without measuring the resulting heart rate.</figcaption>
    </figure>
    <figure>
      <img src="{{ '/assets/images/heart-closed-loop.png' | relative_url }}" alt="Closed-loop block diagram: measured heart rate feeds back to a medicine controller that adjusts input to the heart" loading="lazy">
      <figcaption><strong>Closed loop</strong> · A sensor feeds heart-rate measurements back to a controller that adjusts the medication input.</figcaption>
    </figure>
  </div>
</section>

<section class="heart-project-section">
  <h2>Open-Loop System</h2>
  <p>In an open-loop system, medicine is administered according to a predetermined input, with no automatic adjustment based on measured heart rate.</p>
  <div class="heart-equation" role="math" aria-label="Medication input of t equals constant dose u zero">
    <var>u(t)</var> = <var>u</var><sub>0</sub>
  </div>
  <p>The resulting model is:</p>
  <div class="heart-equation" role="math" aria-label="Rate of change of heart rate equals negative a times heart rate minus resting heart rate, minus b times constant dose, plus disturbance">
    <var>dH</var>/<var>dt</var> = −<var>a</var>(<var>H</var> − <var>H</var><sub>0</sub>) − <var>b</var><var>u</var><sub>0</sub> + <var>d(t)</var>
  </div>
  <p class="heart-note"><strong>Limitation:</strong> If disease severity changes, the dose stays constant and may leave heart rate above or below the desired value.</p>
</section>

<section class="heart-project-section">
  <h2>Closed-Loop System</h2>
  <p>In a closed-loop system, heart rate is measured continuously and the medication input is adjusted in response to the difference between the measured and desired rates.</p>

  <h3>Proportional Feedback Control</h3>
  <div class="heart-equation-stack">
    <div class="heart-equation" role="math" aria-label="Error equals desired heart rate minus actual heart rate">
      <var>e(t)</var> = <var>r(t)</var> − <var>H(t)</var>
    </div>
    <div class="heart-equation" role="math" aria-label="Medication input equals negative proportional gain times error">
      <var>u(t)</var> = −<var>K</var><sub>p</sub><var>e(t)</var>
    </div>
  </div>
  <p>Substituting the feedback law into the system model gives:</p>
  <div class="heart-equation" role="math" aria-label="Rate of change of heart rate equals negative a times heart rate minus resting heart rate, minus b K p times heart rate minus desired rate, plus disturbance">
    <var>dH</var>/<var>dt</var> = −<var>a</var>(<var>H</var> − <var>H</var><sub>0</sub>) − <var>bK</var><sub>p</sub>(<var>H</var> − <var>r</var>) + <var>d(t)</var>
  </div>

  <h3>Control Loop</h3>
  <ol class="heart-control-steps">
    <li><strong>Measure</strong><span>A heart-rate sensor sends the actual rate, <var>H(t)</var>, to the controller.</span></li>
    <li><strong>Compare</strong><span>The controller calculates the error between the desired rate, <var>r(t)</var>, and <var>H(t)</var>.</span></li>
    <li><strong>Adjust</strong><span>The controller changes the medication input based on the error.</span></li>
    <li><strong>Bound</strong><span>The input is constrained to avoid negative or excessive administration.</span></li>
  </ol>
</section>

<section class="heart-project-section">
  <h2>Medication Selection</h2>
  <p><strong>Esmolol</strong> was selected for the model because it is a fast-acting beta blocker with an elimination half-life of about nine minutes. Its short duration makes it useful for illustrating how a controller might adjust medication input over time.</p>
</section>

<section class="heart-project-section">
  <h2>Key Insights</h2>
  <ul class="heart-insights">
    <li>Increasing <var>u(t)</var> increases the modeled heart-rate-reducing effect.</li>
    <li>Decreasing <var>u(t)</var> reduces the medication's influence.</li>
    <li>The coefficient <var>b</var> represents heart-rate sensitivity to medication.</li>
    <li>Feedback control adjusts the input to improve disturbance rejection.</li>
  </ul>
</section>

<section class="heart-project-section heart-limitations">
  <h2>Model Limitations</h2>
  <ul>
    <li><strong>Instantaneous response:</strong> The model assumes the medication acts instantly and linearly.</li>
    <li><strong>Pharmacokinetics:</strong> Real medications have absorption and elimination dynamics.</li>
    <li><strong>Nonlinear effects:</strong> Physiological responses are nonlinear and subject to constraints.</li>
    <li><strong>Clinical validity:</strong> This is a theoretical engineering model, not a clinically validated medication-delivery system or treatment recommendation.</li>
  </ul>
</section>

</div>
