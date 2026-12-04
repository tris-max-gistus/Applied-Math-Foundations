# Docking Arm · Kinematics and the Chain Rule

A two-link robotic arm on the International Space Station (two equal links, L = 8.5 m, modeled on Canadarm2)
must move a payload in a straight line to a docking port. These notebooks build the math one step at a time:
joint angles → payload position (forward kinematics), position → angles (inverse kinematics), and how fast each joint must turn.

The thread is the course sentence: *a derivative tells you how a small change in the input becomes a small change in the output.*
Here the inputs are joint angles and the output is where the payload is.

| Notebook | What you do | Open |
|---|---|---|
| **Docking Arm 1: Forward Kinematics** | Move the arm with two angle sliders, see the right-triangle legs the formula adds, map the arm's reach, and compare a small turn's actual move with the chain-rule prediction | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/kinematics-chain-rule/arm-1_forward_kinematics.ipynb) |
| **Docking Arm 2: Steady Payload, Unsteady Joints** | Drive the payload along a straight path and watch the joint angles; find the joint speeds two ways (the chain rule run backwards, and a shrinking window); see the speeds blow up near a straight arm | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/kinematics-chain-rule/arm-2_joint_speeds.ipynb) |

In Colab, choose **Runtime ▸ Run all**, then use the sliders. Nothing needs to be uploaded.

## Notation
- θ₁: shoulder angle, measured from the x-axis. θ₂: elbow angle, measured from the direction of link 1 (the robotics standard).
- x, y: payload position in m. Angles are typed in degrees and converted to radians inside the functions.
- Colors: blue #1A68A8 (the quantity that changes), amber #B8640F (the change), ink #1F2933, stone #6B7280.

The notebooks use the same format and requirements as the other calculus notebooks (see [../README.md](../README.md)).
