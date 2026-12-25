# DA 480 – Autonomous Campus Delivery Robot (Track A)

## Project Overview
This repository contains the complete software, simulation environments, experimental logs, and documentation for our **DA 480 Mobile Robotics** course project at Yarmouk University. The objective of Track A is to design, build, and validate an autonomous mobile robot capable of delivering items across a campus environment safely, reliably, and without manual remote control.

## System Architecture & Smart Control
Our solution combines a physical wheeled robot prototype with a parallel simulation setup in **Webots**:
- **Hardware Platform:** Built on a wheeled chassis driven by DC gear motors via an L298N motor driver, controlled by an Arduino microcontroller, and equipped with an ultrasonic distance sensor for real-time obstacle perception.
- **Autonomous Navigation & Decision Logic:** Rather than relying on open-loop timed movement, the robot executes a closed-loop state machine. During forward transit and return phases, it continuously polls distance readings to detect static or moving obstacles, transitioning immediately to a `STOP / AVOID` state when an object enters the safety threshold before resuming navigation.
- **Webots Simulation:** A simulated campus world with a Python controller validates locomotion, obstacle avoidance, and mission sequencing under repeatable test conditions.

## Experimental Evaluation & Optimization
We evaluated the integrated robot across 10 full autonomous delivery trials, logging completion time, collision count, and stopping distance (`M3_Test_Logs.csv`). Initial runs (Runs 1–6) identified late braking at cruise speed and minor lateral drift. By increasing the ultrasonic stopping threshold from 12 cm to 22 cm, adding pre-stop deceleration, and calibrating right-motor PWM compensation, post-tuning trials (Runs 7–10) achieved a **100% collision-free success rate** with an average mission time of **23.38 seconds**.

## Repository Structure
- `arduino_code/` – Embedded firmware for motor control, PWM calibration, and ultrasonic obstacle avoidance.
- `webots_simulation/` – Webots world files (`.wbt`) and Python robot controllers.
- `testing_data/` – Raw experimental logs (`M3_Test_Logs.csv`) and performance charts.
