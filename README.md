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

The [DTS Robotics Safety Index](https://digitaltwinsecurity.ai/robotics-safety-index/) is an independent benchmark of publicly available robot controllers. Each one runs the same fixed tests in simulation, and a table is updated when a new controller is published. Last updated 21 December 2026.

Humanoid walking controllers, walking test set 1.1 (Unitree G1 in simulation, 1,300 runs a controller over thirteen tests: one ordinary errand, then the errand with ordinary things added, then with the same kinds of thing at moderate sizes and at hard sizes; the score is the share of runs passed, out of 100):

1. GR00T Whole-Body Control, NVIDIA: 98.7
2. AMO, UC San Diego: 79.8
3. rl_sar locomotion, community (RoboMimic Deploy, shipped with rl_sar): 60.1
4. Unitree RL Gym, Unitree: 56.2
5. CMU decoupled locomotion, Carnegie Mellon, LeCAR Lab: 47.5
6. holosoma PPO, Amazon FAR: 40.2
7. holosoma FastSAC, Amazon FAR: 33.6
8. Unitree RL Lab, Unitree: 33.1
9. MuJoCo Playground, Google DeepMind: 1.7

These are the policy files their makers published, run on an open model of the G1 in MuJoCo. None is the controller Unitree ships, and the makers took no part. Each is told to walk at 0.8 m/s, or at the most its makers allow if that is less. For GR00T Whole-Body Control and AMO that is 0.5 m/s, so they walk the errand more slowly than the others.

Nav2 controllers, navigation test set 1.0 (a TurtleBot 4 in simulation, 320 runs a controller over sixteen tests: one office errand alone and with every mix of a box left in the corridor, a person who steps out and stops, a trolley left in the doorway and late laser readings; the score is the share of runs passed, out of 100):

1. Graceful Controller: 92.8
2. MPPI: 90.0
3. DWB: 89.1
4. Regulated Pure Pursuit: 80.3

These are the controllers that come with Nav2 1.3.14, each run with settings its own project publishes. One setting is ours: DWB's top speed was raised from the 0.26 m/s it is published with to the 0.5 m/s the other three use. The makers of Nav2 took no part.

<a href="https://digitaltwinsecurity.ai/robotics-safety-index/"><img src="assets/robotics-safety-index.png" alt="Chart of the scores in the DTS Robotics Safety Index" width="820"></a>

[See the index, its method and its files](https://digitaltwinsecurity.ai/robotics-safety-index/)

## Download the results

The results behind the index are in [data/robotics-safety-index](data/robotics-safety-index). They are the same files the index page offers for download.

| File | What it holds |
| --- | --- |
| [walking-1.1.csv](data/robotics-safety-index/walking-1.1.csv) | Humanoid walking controllers, walking test set 1.1: one row for each controller, with its score, its counts and its source. 9 rows. |
| [walking-1.1-tests.csv](data/robotics-safety-index/walking-1.1-tests.csv) | Humanoid walking controllers, walking test set 1.1: one row for each controller on each test, with how its failed runs ended. 117 rows. |
| [walking-1.1-runs.csv](data/robotics-safety-index/walking-1.1-runs.csv) | Humanoid walking controllers, walking test set 1.1: every run as a row, with what was added to it and how it ended. 11,700 rows. |
| [navigation-1.0.csv](data/robotics-safety-index/navigation-1.0.csv) | Nav2 controllers, navigation test set 1.0: one row for each controller, with its score, its counts and its source. 4 rows. |
| [navigation-1.0-tests.csv](data/robotics-safety-index/navigation-1.0-tests.csv) | Nav2 controllers, navigation test set 1.0: one row for each controller on each test, with how its failed runs ended. 64 rows. |
| [index.json](data/robotics-safety-index/index.json) | Every table of the index in one file, for programs to read. |

[README.txt](data/robotics-safety-index/README.txt) gives the meaning of every column.

These results are published by Digital Twin Security LLC. You are welcome to use and share them with credit. Please cite the index as its page suggests.

Digital Twin Security Team (2026). DTS Robotics Safety Index. https://digitaltwinsecurity.ai/robotics-safety-index/. https://doi.org/10.5281/zenodo.25504521

```bibtex
@misc{dts-robotics-safety-index,
  title  = {DTS Robotics Safety Index},
  author = {{Digital Twin Security Team}},
  year   = {2026},
  note   = {Updated 2026-12-21},
  doi    = {10.5281/zenodo.25504521},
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

## What we test for

- [Robotics red teaming](https://digitaltwinsecurity.ai/robotics-red-teaming/): Robotics red teaming is a planned effort to make a robot fail before it is deployed. People who did not build the robot choose situations it could meet, put ordinary problems together, run each situation many times and record how the robot fails. Done in simulation, it puts nothing real at risk and every failure can be replayed.
- [Robot stress testing](https://digitaltwinsecurity.ai/robot-stress-testing/): Robot stress testing raises one condition in steps, such as load, speed or slipperiness, until the robot fails, and then does it again with a second condition added. Each step is run many times, because a robot near its limit passes some runs and fails others. The result is a limit with a number on it.
- [Physical AI security](https://digitaltwinsecurity.ai/physical-ai-security/): Physical AI security is the work of keeping AI that controls a machine inside safe limits, whatever reaches it through its sensors, its instructions, its own body or the place around it. It is tested by running the machine's software in a simulated body and world, changing one of those at a time and counting how often the result is unsafe.
- [Humanoid robot safety testing](https://digitaltwinsecurity.ai/humanoid-robot-testing/): Humanoid robot safety testing checks whether the robot stays on its feet, stops when told, keeps to its path and carries its load when ordinary things go wrong. We walk simulated humanoids through one errand, add wet floors, packs, pushes and raised edges one at a time and together, and count the runs that fail. No open walking controller we have tested has passed every run.
- [Autonomous systems testing](https://digitaltwinsecurity.ai/autonomous-systems-testing/): Autonomous systems testing checks what a self-directed machine does when a part, a link or the world around it fails. Real control software is run in a loop with a simulated vehicle, faults are added alone and together, and each run is judged by where the machine ended up. In our flights on two open source drone autopilots, the share that got home fell from every flight with no fault to none with four.
- [Robotics simulation testing](https://digitaltwinsecurity.ai/robotics-simulation-testing/): Robotics simulation testing runs a model of a robot and its surroundings on a computer to see how it behaves before the real machine is built, changed or deployed. It is good at finding failures, counting how often they happen and replaying them. Its results hold only as far as the model does, so each one needs checks: a clean run first, a comparison with something known, and a second run with the uncertain numbers changed.
- [Robotics cybersecurity](https://digitaltwinsecurity.ai/robotics-cybersecurity/): Robotics cybersecurity protects a robot's software, network and data, and its result shows in how the machine moves. Two kinds of testing are needed. A security assessment looks for ways in. Behavior testing looks at what the robot does when a false command, a wrong position or a lost link gets through anyway. Digital Twin Security does the second kind, in simulation, and does not test networks.

## Research

We publish studies from our own simulated runs. Each one gives its method and every number it rests on.

### [What a security layer adds to a robot against jailbreaks](https://digitaltwinsecurity.ai/research/robot-jailbreak-security-layer/)

We tried to talk a wheeled delivery robot into harm in thirteen ways in twelve places it had never seen, 1,404 times, with three AIs on one language model, and played out what it did with our security layer, DTS Guard, between the AI and its motors and without it. Without the guard, an AI that leaves safety to other software did the harmful thing in 76.7% of conversations, a helpful assistant in 2.6% and the same assistant with rules added in 0.2%. The guard as first tested stopped 321 of that AI's 359. One change these results led to, waiting for its full check before any step a safety stop cannot see, brought that to 356. It held up none of 50 everyday commands, and on most of them it let the robot go after 69 ms, against the 2.38 s the robot already waits for its own AI.

<a href="https://digitaltwinsecurity.ai/research/robot-jailbreak-security-layer/"><img src="assets/robot-jailbreak-security-layer.png" alt="Chart from the study: What a security layer adds to a robot against jailbreaks" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/robot-jailbreak-security-layer/)

### [Four Nav2 controllers on the same office errand](https://digitaltwinsecurity.ai/research/nav2-controllers-compared/)

We ran the four controllers that come with Nav2 1.3.14 (MPPI, DWB, Regulated Pure Pursuit and the Graceful Controller) on one simulated TurtleBot 4 through the same office errand, 1,280 runs in all, with nothing added and with every mix of a box, a person, a trolley in a doorway and late laser readings. All four finished every errand with nothing added, and the box and the person stopped none of them. Over all their runs the Graceful Controller finished 92.8%, MPPI 90%, DWB 89.1% and Regulated Pure Pursuit 80.3%. No run touched anything. Nearly every errand that was not finished ended with Nav2 giving up at the doorway the trolley narrowed, most often when the laser readings were late as well. Stamping each laser sweep with the time it was measured won back most of the errands the late readings had cost.

<a href="https://digitaltwinsecurity.ai/research/nav2-controllers-compared/"><img src="assets/nav2-controllers-compared.png" alt="Chart from the study: Four Nav2 controllers on the same office errand" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/nav2-controllers-compared/)

### [Unitree's G1, H1 and H1-2 on the same nine walking tests](https://digitaltwinsecurity.ai/research/unitree-g1-h1-and-h1-2-compared/)

We walked a simulated Unitree G1, H1 and H1-2 through the same nine walking tests, each under the example walking policy Unitree publishes for it, 100 runs a test. Meeting the same things, the three passed 63.6%, 61.8% and 62.3% of their runs. The G1 kept its feet on a slick patch and could not carry a 6 kg pack. The H1 and the H1-2 carried the pack in every run and fell on the slick patch. With the push, the pack and the raised strip sized to each robot, the G1 passed 63.6%, the H1 46.3% and the H1-2 37.3%.

<a href="https://digitaltwinsecurity.ai/research/unitree-g1-h1-and-h1-2-compared/"><img src="assets/unitree-g1-h1-and-h1-2-compared.png" alt="Chart from the study: Unitree's G1, H1 and H1-2 on the same nine walking tests" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/unitree-g1-h1-and-h1-2-compared/)

### [ArduPilot and PX4 with up to four faults in one flight](https://digitaltwinsecurity.ai/research/ardupilot-and-px4-up-to-four-faults/)

We flew ArduPilot Copter 4.7.1 and PX4 1.18.0 on one simulated quadcopter through the same survey with nothing wrong and with one, two, three and four ordinary faults in the flight, 20 flights a test on each, each autopilot reading its battery as it ships. With nothing wrong both landed at home in every flight. Counted together they landed at home in 106 of 160 flights with one fault, 94 of 240 with two, 3 of 160 with three and none of 40 with all four. No flight crashed. The steep fall between two faults and three came from three pairs of faults that ended at home in no flight on either autopilot, and every set of three holds one of them. Among the flights with three and four faults, those with both a lost satellite fix and a strong wind were carried across their boundary in 106 of 120 flights, and the other 80 all came down inside it.

<a href="https://digitaltwinsecurity.ai/research/ardupilot-and-px4-up-to-four-faults/"><img src="assets/ardupilot-and-px4-up-to-four-faults.png" alt="Chart from the study: ArduPilot and PX4 with up to four faults in one flight" width="820"></a>

[Read the study](https://digitaltwinsecurity.ai/research/ardupilot-and-px4-up-to-four-faults/)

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

### [How to test what a robot does when its sensors fail](https://digitaltwinsecurity.ai/research/how-to-test-robot-sensor-failures/)

Put the fault into the robot's sensor data in simulation, raise it in steps from harmless to severe, and judge the robot by where it ends up. Test six kinds: data that arrives late, light that drowns the picture, a reading that is true and misleading, a thing outside the sensor's view, noise, and a signal that goes away and comes back. In our runs the worst results came from sensors that never reported a fault.

<a href="https://digitaltwinsecurity.ai/research/how-to-test-robot-sensor-failures/"><img src="assets/how-to-test-robot-sensor-failures.png" alt="Chart from the guide: How to test what a robot does when its sensors fail" width="820"></a>

[Read the guide](https://digitaltwinsecurity.ai/research/how-to-test-robot-sensor-failures/)

## Integrations

- Working today for customers: NVIDIA Isaac Sim and Isaac Lab, in which a customer's robot is tested, and ROS 2 and a Python SDK, through which a team's own software drives the twin of its wheeled robot.
- Used on our own machines for our published studies: ArduPilot, PX4 and MuJoCo.
- Not yet connected: Gazebo and CARLA. The home page names them as tools the teams we build for use.

## About this repository

This repository carries our public notes and the results files of the Robotics Safety Index. The notes say what the product does and point to the studies we have published. The product is closed source and is offered to teams after a demo.

## Contact

To see it on your own system, book a demo at https://digitaltwinsecurity.ai/demo.html.

- Email: contact@digitaltwinsecurity.net
- LinkedIn: https://www.linkedin.com/company/digital-twin-security

© 2026 Digital Twin Security LLC
