# Useful Developer Commands

# `sros`

The QADT devcontainer has a custom command **`sros`** which can be used to quickly source the `install/setup.sh` script required for ROS to located newly built ROS executables (typically used after `colcon build`). Under the hood, this has been implemented as an **alias** in the `~/.bashrc` and `~/.zshrc` files as:

```bash
alias sros="source install/setup.sh"
```

Use this command as a quick way to source your ros environment when under your `ros_ws` or equivalent ros workspace directory.

# Building and Launching PX4 SITL 

SITL (Software In The Loop) is the PX4 simulation environment. Typically, when developing on QADT we only really use the command,

```bash
cd ~/PX4-Autopilot
make px4_sitl gz_x500
```