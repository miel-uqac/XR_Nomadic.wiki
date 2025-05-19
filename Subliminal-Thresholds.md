# **Body Follows Eye: Unobtrusive Posture Manipulation Through a Dynamic Content Position in Virtual Reality **

| DOF Type   | Axis                 | Undetectable Speed / Displacement                                                                 |
|------------|----------------------|----------------------------------------------------------------------------------------------------|
| Translation | x (left/right)       | 3.36 mm/s (slow), 12 mm/blink (range: -0.90 to 0.77 mm/s, -14.78 to 16.76 mm)                      |
| Translation | y (up/down)          | 2.66 mm/s (slow), 9.14 mm/blink (range: -0.60 to 1.14 mm/s, -11.81 to 9.14 mm)                     |
| Translation | z (forward/backward) | 9.22 mm/s (slow), 30 mm/blink (range: -1.89 to 2.56 mm/s, -44.10 to 47.25 mm)                      |
| Rotation    | x (pitch: up/down)   | ~0.03°/s (slow), 0.11°/blink (range: -0.40 to 1.20°/s, -2.91 to 2.58°)                             |
| Rotation    | y (roll: left/right) | Lower sensitivity (range: -0.45 to 0.51°/s, -1.98 to 1.38°)                                        |
| Rotation    | z (yaw/clockwise)    | Highest sensitivity (range: -0.05 to 0.08°/s, -0.27 to 0.41°)                                      |

# **Slow Robots for Unobtrusive Posture Correction**
| Type                     | Speed / Trigger                    | Obtrusiveness    | Behavioral Response                                                                 |
|--------------------------|-------------------------------------|------------------|--------------------------------------------------------------------------------------|
| Subtle Translation       | ≤ 0.5 mm/s                          | Unobtrusive      | Slow, subconscious head/torso adjustments over 60+ seconds                          |
| Subtle Rotation          | ≤ 0.05 deg/s                        | Unobtrusive      | Gradual head tilts; often not consciously noticed; follows text slowly              |
| Monitor Delay Trigger    | ≥ 5 seconds in unbalanced posture  | Semi-obtrusive   | System waits, then starts slow motion to correct posture if imbalance is sustained  |
| Fast Reset Motion        | 30 mm/s translation, 3 deg/s rotation | Obtrusive     | Immediate attention shift; fast posture correction even if resisted earlier         |
| Ignored Motion Recovery  | User resists correction repeatedly | Obtrusive        | Monitor moves further to disrupt task, forcing user to realign                      |
| Comfort Disruption Limit | Displacement too far for interaction | Obtrusive      | Makes interaction difficult (text too high/side), prompting manual correction       |


# **Expanding the Bounds of Seated Virtual Workspaces**
**Manipulation Techniques Used**

| Mapping Condition           | Mechanism                                                              | Purpose / Behavior Affected                                  |
|----------------------------|------------------------------------------------------------------------|--------------------------------------------------------------|
| No Assistance (Control)    | No display movement; user must turn full head/neck                     | Baseline; highest fatigue/discomfort                         |
| Constant Gain (2×)         | Displays rotate 2× opposite head rotation                              | Reduces head movement; may feel unstable                     |
| Central Deadzone (±12.5°)  | No motion in center; gain activates outside                            | Stabilizes gaze; some confusion due to mixed motion          |
| All Displays Have Deadzones| Deadzones in all displays; transitions at edges                        | Perceived as stable; best overall comfort                    |

**Manipulation Parameters and Thresholds**
| Parameter                      | Value / Threshold                           | Effect / Description                                            |
|-------------------------------|---------------------------------------------|-----------------------------------------------------------------|
| Peripheral Display Span       | ±120° (5 displays), ±60° (3 displays)       | Unassisted range; may exceed ergonomic comfort                  |
| Central Deadzone Width        | ±12.5°                                      | Prevents display drift near center                              |
| Gain Magnitude (Constant)     | 2×                                          | Amplifies virtual motion to reduce physical head rotation       |
| Transition Motion (Deadzones) | Instantaneous (at display edges)           | Sliding/jumping feel; perceptible transitions                   |
| Assisted Head Rotation Range  | ±60° (5 displays), ±30° (3 displays)        | Kept within ergonomic comfort limits                            |

**Behavioral & Physiological Responses**
| Mapping Type        | User Impact                                                               |
|---------------------|---------------------------------------------------------------------------|
| No Assistance       | High neck strain, discomfort, especially in 5-display condition            |
| Constant Gain (2×)  | Reduced effort but felt unstable; higher real-world targeting accuracy     |
| Central Deadzone    | Helped focus but caused overshoots; mixed user reactions                  |
| All Deadzones       | Most preferred; felt natural and comfortable with stable display behavior  |

Perceived Movement: Users disliked Constant Gain for amplifying small motions (e.g., breathing).

Re-targeting Behavior: More overshoot corrections occurred in Central Deadzone mapping.

Neck Fatigue: Worst in No Assistance (5-display) condition.

Ranking: All Deadzones was most preferred, followed by Constant Gain, Central Deadzone, and lastly, No Assistance.





