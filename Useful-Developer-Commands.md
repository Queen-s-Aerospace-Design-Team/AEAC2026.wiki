# Useful Developer Commands

The QADT devcontainer has a command **`sros`** which can be used to quickly source the `install/setup.sh` script required for ros to located newly built ros executables. Under the hood, this has been implemented as an **alias** in the `~/.bashrc` and `~/.zshrc` files as:

```bash
alias sros="source install/setup.sh"
```

Use this command as a quick way to source your ros environment when under your `ros_ws` or equivalent ros workspace directory.