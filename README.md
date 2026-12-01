<p align="center">
  <a href="https://digitaltwinsecurity.ai"><img src="assets/digital-twin-security.jpg" alt="Digital Twin Security. Security for physical AI." width="720"></a>
</p>

# Digital Twin Security

Digital Twin Security red teams robots and autonomous vehicles in simulation. It puts a system through hard situations many times over and reports how it fails, before the real world finds out.

Digital Twin Security LLC makes simulation testing software for teams that build robots and autonomous vehicles. A team's system is run through ordinary situations many times in simulation, and every failure comes back with its likely cause and the exact run to replay.

- Website: https://digitaltwinsecurity.ai
- Research: https://digitaltwinsecurity.ai/research/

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

This repository carries our public notes: what the product does and the studies we have published. The product is closed source and is offered to teams after a demo.

## Contact

To see it on your own system, book a demo at https://digitaltwinsecurity.ai/demo.html.

- Email: contact@digitaltwinsecurity.net
- LinkedIn: https://www.linkedin.com/company/digital-twin-security

© 2026 Digital Twin Security LLC
