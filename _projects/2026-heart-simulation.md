---
layout: project
title: Effects of Medicine on the Heart
description: Control Systems Project
technologies: System Dynamics, Feedback Control, Mathematical Modeling
image: assets/images/heart-closed-loop.png
images:
- assets/images/heart-open-loop.png
- assets/images/heart-closed-loop.png
---

## Overview

**Author:** Mouhammad Dia  
**Course:** MAE 3260 – Final Group Project

---

## Problem Statement

This project models medicine meant to keep a patient's heart rate low and steady. It compares a constant-dose (open-loop) approach with a feedback-controlled (closed-loop) approach that adjusts the dose based on measured heart rate.

### System Model

The heart is modeled as a first-order dynamic system:

$$
\frac{dH}{dt} = -a(H - H_0) - b\,u(t) + d(t)
$$

where:
- **$$H(t)$$** = actual heart rate (bpm)
- **$$H_0$$** = natural resting heart rate (bpm)
- **$$u(t)$$** = effective medication input
- **$$d(t)$$** = disturbance caused by disease or stress
- **$$a$$** = natural heart rate regulation coefficient
- **$$b$$** = medication effectiveness coefficient

---

## Open-Loop System

![Open-loop block diagram](/assets/images/heart-open-loop.png)

In an open-loop system, medicine is given according to a predetermined input, with no automatic adjustment based on heart rate measurements:

$$
u(t) = u_0
$$

Therefore:

$$
\dot{H} = -a(H - H_0) - b\,u_0 + d(t)
$$

**Limitation:** If the severity of the disease changes, the medication input stays constant, which can leave the heart rate above or below the desired value.

---

## Closed-Loop System

![Closed-loop block diagram](/assets/images/heart-closed-loop.png)

In a closed-loop system, heart rate is measured continuously and the medication input is adjusted accordingly.

### Proportional Feedback Control

$$
e(t) = r(t) - H(t)
$$

$$
u(t) = -K_p\,e(t)
$$

Substituting into the original ODE:

$$
\dot{H} = -a(H - H_0) - b K_p (H - r) + d(t)
$$

### How It Works

1. **Measure:** A heart rate sensor feeds the actual heart rate $$H(t)$$ back to the controller
2. **Compare:** The controller computes the error between the desired rate $$r(t)$$ and $$H(t)$$
3. **Adjust:**
   - Heart rate **above** the desired value → medication **increases**
   - Heart rate **falling toward** the desired value → medication **decreases**
4. **Bound:** The input is limited to prevent negative or excessive administration

---

## Medication Selection

**Esmolol** fits this model best. It is a fast-acting beta blocker with a short elimination half-life of about **nine minutes**, so its effects can be adjusted more readily than those of longer-acting medications. This makes it well suited to illustrating closed-loop control.

---

## System Dynamics Insights

- Increasing $$u(t)$$ increases the heart-rate-reducing effect
- Decreasing $$u(t)$$ reduces the medication's influence
- $$b$$ represents the sensitivity of heart rate to the medication
- Feedback control adjusts the input to improve disturbance rejection

---

## Model Limitations

1. **Instantaneous Response:** The model assumes the medication acts instantly and linearly
2. **Pharmacokinetics:** Real medications have absorption and elimination dynamics
3. **Nonlinear Effects:** Real physiological responses are nonlinear and subject to constraints
4. **Clinical Validity:** The proposed closed-loop system is a theoretical engineering model, not a clinically validated medication delivery system