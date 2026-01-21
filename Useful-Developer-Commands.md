# Building your ROS packages with `colcon build`

Every time you edit or create new ROS packages, you must build them using **`colcon build`**. Once again, ROS packages are held in the `src` directory under `AEAC2026/ros_ws` and `colcon build` will build all packages under the `src` directory from which you called it. Navigate to your ROS workspace directory and run:

```bash
cd ~/AEAC2026/ros_ws
colcon build # This will create an install/, build/, and log/ directory
```

Now your packages are built and can then be 'sourced' with the command:

```bash
source install/setup.sh
```

OR

```bash
sros # an alias for 'source install/setup.sh'
```

# Sourcing your built ROS packages with `sros`

The QADT devcontainer has a custom command **`sros`** which can be used to quickly source the `install/setup.sh` script required for ROS to located newly built ROS executables (typically used after `colcon build`). Under the hood, this has been implemented as an **alias** in the `~/.bashrc` and `~/.zshrc` files as:

```bash
alias sros="source install/setup.sh"
```

Use this command as a quick way to source your ros environment when under your `ros_ws` or equivalent ros workspace directory. Under `ros_ws/src` enter:

```bash
cd ~/AEAC2026/ros_ws/src
sros # same as 'source install/setup.sh'
```

# Building and Launching PX4 SITL 

SITL (Software In The Loop) is the PX4 simulation environment. Typically, when developing on QADT we only really use the command,

```bash
cd ~/PX4-Autopilot
make px4_sitl gz_x500
```

# Connecting to your Dev Container through the Terminal

After opening your dev container is VSCode, you may use your own terminal app to connect to the container by typing the following command:

In your WSL Terminal, Mac Terminal, or Linux Terminal type:

```bash
docker exec -it qadt-devcontainer /bin/zsh # or do /bin/bash if it fails to detect zsh
```

# Simulating an x500 drone with a depth camera for visualizing point clouds

Inside the AEAC2026 repo, I have added a script under the `scripts` directory called `simulateDepth.sh`. This script will automatically launch the command `make px4_sitl gz_x500_depth_walls` to simulate the px4_stil running an x500 drone with a depth camera (via the `_depth` argument) inside the 'walls' gazebo world (via the `_walls` argument). An `rviz2` and `rqt` window will appear showing the point cloud and camera view, respectively.

Run this with the command:

```bash
cd ~/AEAC2026
./scripts/simulateDepth.sh # './' is used to launch scripts or executables
```

