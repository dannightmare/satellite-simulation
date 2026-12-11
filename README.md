# Satellite simulation

## Introduction

This project was made as my friend and I's bachelor's degree of Computer Science final project.

In this project, we created a visualization of earth as a simple sphere, and took starlink's TLE data from 2024 (when we were creating it) and we visualized the satellites around earth.
Then we went on and pinpointed locations on earth, and we looked for the shortest path for a light signal to travel along the satellites to create a line of sight between the two ground stations.

![New York to Tel Hai College](/single_frame.jpg)

As you can see, in this photo, we can see how the line follows the curvature of the earth, as opposed to being just a straight line.
This 'signal' passes through the satellites.

## Installation

1. Clone the repository
   ```bash
   git clone https://github.com/dannightmare/satellite-simulation.git
   cd satellite-simulation
   ```

2. Install Godot‑Python (the Godot‑3 Python runtime). Follow the instructions in the Godot‑Python repository to build the `pythonscript` module for your platform.

3. Enable the `debug_draw` plugin:
   - Open the project in Godot 3.x.
   - Go to **Project → Project Settings → Plugins**.
   - Enable **DebugDraw**.

4. Set up a Python virtual environment and install the required Python libraries:
There are 3 directories inside the "addons" directory. One for each base OS. Pick the relevant one to you and set up a venv there.
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install sgp4 dijkstar
   ```

5. Run the project in Godot. Press **Play** to start the simulation.


## What this project is NOT

This project does not try to simulate light travel time through the atmosphere, so we don't see any curved light rays.

This project does not compensate precisely for any mountains or elevation changes on earth.

This project does not try to create a network of satellites each acting as their own router.

## Limitations

The runtime is very slow. (About 40 seconds per frame)
There are several improvements that can be done about that, but they will not be implemented yet since I think my time is better spent elsewhere.

The line of sight calculation between the satellites and between the ground stations are very rough.
I preferred to just set the maximum distance that any two lowest satellites can see each other and go with it.
This means that higher up satellites that can see each other, may not see each other in this implementation.
This was done primarily to save runtime, since a simple distance calculation is much quicker than any other calculation.
I think that if this calculation was made properly the runtime would have increased dramatically.

## Credits

This project was made by Daniel Kusai and Tomer Gueta under the directive of Prof. Shlomo Houri at Tel-Hai College
