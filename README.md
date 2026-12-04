# Applied Math Foundations

Interactive notebooks that teach calculus ideas through a real river. The Boise River rises every spring, and a USGS gauge records its water level every 15 minutes. Each notebook turns those readings into math you can see, move, and question. No coding is needed: you run the notebook and use the sliders.

## Open a notebook in Google Colab

Click a badge. Colab opens the notebook in your browser (a free Google account is all you need).

| Notebook | What you do | Open |
|---|---|---|
| **2.1 Is the River Rising?** | Average rate of change, units, and what happens as the time window Δt shrinks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/2-1_is_the_river_rising.ipynb) |
| **River Project, Part 1: Readings Are Discrete** | Load real gauge data, zoom in until the separate readings show, and compute rates straight from the data | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/river-1_readings_are_discrete.ipynb) |
| **River Project, Part 2: Fitting a Model** | Fit a line by hand against a cost meter, compare it with the least-squares fit and a quadratic, and test predictions beyond the window | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/river-2_fitting_a_model.ipynb) |
| **Docking Arm 1: Forward Kinematics** | Steer a two-link robotic arm on the ISS: joint angles in, payload position out. Map the arm's reach and watch a small turn become a small move (the chain rule) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/kinematics-chain-rule/arm-1_forward_kinematics.ipynb) |
| **Docking Arm 2: Steady Payload, Unsteady Joints** | Move the payload along a straight docking path and find how fast each joint must turn, two ways: the chain rule and a shrinking window. See the joint speeds blow up near a straight arm | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tris-max-gistus/Applied-Math-Foundations/blob/main/calculus/kinematics-chain-rule/arm-2_joint_speeds.ipynb) |

### How to use a notebook in Colab
1. Click the badge for the notebook.
2. Choose **Runtime ▸ Run all**. The first run takes a few seconds to load the data.
3. Use the sliders. Cells marked with a title and a small arrow hold the plotting code. You can open them to read, but you don't need to.
4. To keep your own copy, choose **File ▸ Save a copy in Drive**. Changes you make to the shared notebook are not saved.

## For instructors
Running the notebooks locally, the notebook format, and how to use your own USGS file are in [calculus/README.md](calculus/README.md). The Docking Arm notebooks are described in [calculus/kinematics-chain-rule/README.md](calculus/kinematics-chain-rule/README.md).

## Data
The river data are USGS gage-height readings (parameter 00065) for station 13206000, Boise River at Glenwood Bridge, 1 April to 15 May 2026. They are provisional USGS data. Details are in [calculus/data/README.md](calculus/data/README.md).

## License
[MIT](LICENSE)
