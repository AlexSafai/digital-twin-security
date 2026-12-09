<p align="center">
  <a href="https://digitaltwinsecurity.ai"><img src="assets/digital-twin-security.jpg" alt="Digital Twin Security. Security for physical AI." width="720"></a>
</p>

# Digital Twin Security

Digital Twin Security is a robotics safety testing company. It stress tests and red teams robots and other physical AI in simulation, autonomous vehicles among them: it puts a system through hard situations many times over and reports how it fails, before the real world finds out.

Digital Twin Security LLC makes simulation testing software for teams that build robots and autonomous vehicles. A team's system is run through ordinary situations many times in simulation, and every failure comes back with its likely cause and the exact run to replay.

- Website: https://digitaltwinsecurity.ai
- Robotics Safety Index: https://digitaltwinsecurity.ai/robotics-safety-index/
- Research: https://digitaltwinsecurity.ai/research/

## Robotics Safety Index

The [DTS Robotics Safety Index](https://digitaltwinsecurity.ai/robotics-safety-index/) is an independent benchmark of publicly available robot controllers. Each one runs the same fixed tests in simulation, and the table is updated when a new controller is published. Last updated 1 December 2026.

Humanoid walking controllers, walking test set 1.0 (Unitree G1 in simulation, 900 runs a controller over nine tests: one ordinary errand, then the errand with ordinary things added, then with the same things made harder; the score is the share of runs passed, out of 100):

1. rl_sar locomotion, community (RoboMimic Deploy, shipped with rl_sar): 70.7
2. Unitree RL Gym, Unitree: 63.6
3. CMU decoupled locomotion, Carnegie Mellon, LeCAR Lab: 51.2
4. holosoma PPO, Amazon FAR: 43.4
5. Unitree RL Lab, Unitree: 39.0
6. holosoma FastSAC, Amazon FAR: 35.4
7. MuJoCo Playground, Google DeepMind: 1.8

These are the policy files their makers published, run on an open model of the G1 in MuJoCo. None is the controller Unitree ships, and the makers took no part.

<a href="https://digitaltwinsecurity.ai/robotics-safety-index/"><img src="assets/robotics-safety-index.png" alt="Chart of the scores in the DTS Robotics Safety Index" width="820"></a>

[See the index, its method and its files](https://digitaltwinsecurity.ai/robotics-safety-index/)

## Download the results

The results behind the index are in [data/robotics-safety-index](data/robotics-safety-index). They are the same files the index page offers for download.

| File | What it holds |
| --- | --- |
| [walking-1.0.csv](data/robotics-safety-index/walking-1.0.csv) | Humanoid walking controllers, walking test set 1.0: one row for each controller (7 rows), with its score and the runs it passed on each test. |
| [index.json](data/robotics-safety-index/index.json) | Every table of the index in one file, for programs to read. |

[README.txt](data/robotics-safety-index/README.txt) gives the meaning of every column.

These results are published by Digital Twin Security LLC. You are welcome to use and share them with credit. Please cite the index as its page suggests.

Digital Twin Security Team (2026). DTS Robotics Safety Index, walking test set 1.0. https://digitaltwinsecurity.ai/robotics-safety-index/

```bibtex
@misc{dts-robotics-safety-index,
  title  = {DTS Robotics Safety Index},
  author = {{Digital Twin Security Team}},
  year   = {2026},
  note   = {Walking test set 1.0, updated 2026-12-01},
  url    = {https://digitaltwinsecurity.ai/robotics-safety-index/}
}
```

## How a test works

1. Connect the system. Self-driving cars, drones, delivery robots, a humanoid and a factory arm are built in. A team's own software connects through a Python SDK, which Digital Twin Security sets up with them after a demo.
2. Describe the place and the situation in plain words, or choose a built in test. An AI builds the environment and the test from the words, so both can be unique to one product, after checking that the situation could happen in the real world.
3. Run it many times. The conditions and the timing shift a little on every run, as they do outside.
4. Read what went wrong. The report gives a safety score, which is the share of the runs that passed out of 100, and the failures grouped by type, each with its likely cause and the exact run to replay. Every run repeats exactly. A customer's results go to that customer.

## What the tests cover

- Weather and grip, such as rain or black ice
- People and vehicles that get in the way
- Faults such as a lost or falsified satellite fix, or a lost command link
- Commands the system should refuse, including ones spoken by someone nearby or written on a sign

## Research

We publish studies from our own simulated runs. Each one gives its method and every number it rests on.

### [ArduPilot and PX4 flown through the same faults](https://digitaltwinsecurity.ai/research/ardupilot-and-px4-same-faults/)

We flew ArduPilot Copter 4.7.1 and PX4 1.18.0 on one simulated quadcopter through the same survey with four ordinary faults, each alone and in every pair, 20 flights a test. With a fault ArduPilot landed at home in 65 of 200 flights and PX4 in 128 of 200, and each part of that gap moved when one value was changed. In a 7 m/s wind PX4 landed at home in all 20 flights and ArduPilot in 1. With the lean limits exchanged, ArduPilot at PX4's 45° landed at home in all 20 and PX4 at ArduPilot's 30° in none. After a sudden loss of battery charge each landed at home in all 20 flights with the battery reading it ships with, and in fewer with the more exact reading we had chosen. When a lost satellite fix came back during the landing it had caused, PX4 flew on and ArduPilot finished the landing.

<a href="https://digitaltwinsecurity.ai/research/ardupilot-and-px4-same-faults/"><img src="assets/ardupilot-and-px4-same-faults.png" alt="Chart from the study: ArduPilot and PX4 flown through the same faults" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/ardupilot-and-px4-same-faults/)

### [ArduPilot failsafes tested with two faults in one flight](https://digitaltwinsecurity.ai/research/ardupilot-failsafes-with-two-faults/)

We flew ArduPilot Copter 4.7.1, unmodified, through one simulated survey flight with four ordinary faults, each alone and in every pair, 20 flights a test. With a fault the aircraft landed at home in 65 of 200 flights, and in 58 of those it had lost its ground station link, which sent it home early. In a 7 m/s wind alone it landed short of home in 19 of 20 flights. A sudden loss of battery charge ended in a crash in 14 of 20 flights with the battery voltage corrected for sag, and in none with the voltage read as measured, which is ArduPilot's default. As shipped, it acted on six of seven messages from a sender it had never been told about.

<a href="https://digitaltwinsecurity.ai/research/ardupilot-failsafes-with-two-faults/"><img src="assets/ardupilot-failsafes-with-two-faults.png" alt="Chart from the study: ArduPilot failsafes tested with two faults in one flight" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/ardupilot-failsafes-with-two-faults/)

### [Seven open walking controllers for the Unitree G1 carrying a pack](https://digitaltwinsecurity.ai/research/walking-controllers-carrying-a-pack/)

We walked the same simulated Unitree G1 under seven published walking controllers through one errand with a pack of 0, 2, 4, 6 and 8 kg on its chest, 100 runs at each weight. Every controller walked faster than it was told as the pack got heavier, and carried on further when it was told to stop. holosoma PPO passed 98 of 100 runs with 6 kg. rl_sar locomotion and Unitree RL Gym, which lead our index, passed every run with 2 kg and none with 4 kg.

<a href="https://digitaltwinsecurity.ai/research/walking-controllers-carrying-a-pack/"><img src="assets/walking-controllers-carrying-a-pack.png" alt="Chart from the study: Seven open walking controllers for the Unitree G1 carrying a pack" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/walking-controllers-carrying-a-pack/)

### [Seven open walking controllers for the Unitree G1 on one ordinary errand](https://digitaltwinsecurity.ai/research/walking-controllers-on-an-errand/)

We walked the same simulated Unitree G1 under seven published walking controllers through one ordinary errand, with nothing added and then with one to four ordinary things added, 100 runs a test. rl_sar locomotion passed all 500 of its runs and Unitree RL Gym all but one. Three controllers passed the plain errand and then fell from above 75% of runs passed with one thing added to 20% or less with four, and MuJoCo Playground failed the plain errand in nearly every run. With the same things made harder, no controller passed every run of a test, and none passed a run with all four hard things at once.

<a href="https://digitaltwinsecurity.ai/research/walking-controllers-on-an-errand/"><img src="assets/walking-controllers-on-an-errand.png" alt="Chart from the study: Seven open walking controllers for the Unitree G1 on one ordinary errand" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/walking-controllers-on-an-errand/)

### [Three open walking controllers for the Unitree G1 on the same 26 balance tests](https://digitaltwinsecurity.ai/research/walking-controllers-compared/)

We walked the same simulated Unitree G1 under three open walking controllers through the same 26 ordinary balance tests, 100 runs each. With sensor noise, MuJoCo Playground failed 39.4% of its runs, holosoma FastSAC 39.2% and holosoma PPO 28.7%. No controller was best everywhere: the first was the steadiest on slippery ground, and the other two against pushes, raised edges, slopes and a pack.

<a href="https://digitaltwinsecurity.ai/research/walking-controllers-compared/"><img src="assets/walking-controllers-compared.png" alt="Chart from the study: Three open walking controllers for the Unitree G1 on the same 26 balance tests" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/walking-controllers-compared/)

### [We ran 141 tests 100 times each on seven autonomous systems. 49.2% of the runs failed.](https://digitaltwinsecurity.ai/research/what-14100-simulated-runs-showed/)

6,942 of 14,100 simulated runs on our own test systems ended in a failure, which is 49.2%. Tests that put two or more ordinary conditions together failed more often than tests with one, and 20 tests passed their first run before failing a later one.

<a href="https://digitaltwinsecurity.ai/research/what-14100-simulated-runs-showed/"><img src="assets/what-14100-simulated-runs-showed.png" alt="Chart from the study: We ran 141 tests 100 times each on seven autonomous systems. 49.2% of the runs failed." width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/what-14100-simulated-runs-showed/)

## Integrations

- Working today: ArduPilot, and a Python SDK that connects a team's own system.
- Not yet connected: ROS 2, PX4, Gazebo, Isaac Sim, CARLA and MuJoCo. The home page names them as tools the teams we build for use.

## About this repository

This repository carries our public notes and the results files of the Robotics Safety Index. The notes say what the product does and point to the studies we have published. The product is closed source and is offered to teams after a demo.

## Contact

To see it on your own system, book a demo at https://digitaltwinsecurity.ai/demo.html.

- Email: contact@digitaltwinsecurity.net
- LinkedIn: https://www.linkedin.com/company/digital-twin-security

© 2026 Digital Twin Security LLC
