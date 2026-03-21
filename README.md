# Amoeba Standalone

This repository provides only the `amoeba` robot package as an extension-style layer, while all other core packages are pulled into the workspace as an external dependency.

Target workspace layout:

```text
amoeba_new_ws/
└── src/
    ├── amoeba_pkg/            # this repository
    │   └── robots/amoeba
    └── MPC_tilt_mt/           # pulled by rosinstall
```

## Installation

### 1. Install `acados`

The version of `acados` should be aligned with `3rdparty/acados/CMakeLists.txt` in `MPC_tilt_mt` (`GIT_TAG`).

Clone **v0.5.0** from `acados`:

```bash
git clone https://github.com/acados/acados.git --branch v0.5.0
```

Then follow:
- acados installation: https://docs.acados.org/installation/index.html
- Python interface: https://docs.acados.org/python_interface/index.html (do **not** create a virtual env in step 2; it may conflict with ROS env)
- Execute step 5 in the Python interface guide to verify installation and install `t_renderer`
- If needed, follow step 6 to install `t_renderer` manually

Optional solver configuration during acados CMake:

```bash
cmake -DACADOS_WITH_QPOASES=ON -DACADOS_WITH_DAQP=ON -DACADOS_WITH_QPDUNES=ON -DACADOS_WITH_OSQP=ON ..
```

For aarch64/arm64 (e.g. VIM4), build `t_renderer` from source if prebuilt binaries are not compatible.

### 2. Prepare the workspace and fetch code

Create workspace folders:

```bash
mkdir -p ~/[path_to_ws]/src
cd ~/[path_to_ws]/src
```
#### A. Place this repository as `amoeba_pkg`

Still in `src`:

```bash
git clone https://github.com/ZCen-Xiong/amoeba_standalone amoeba_pkg
```

#### B. Pull `MPC_tilt_mt` dependencies by rosinstall (pinned)

From inside `src`, create and update with the rosinstall file from this repository:

```bash
wstool init .
wstool merge -t . amoeba_pkg/amoeba_dep.rosinstall
wstool update -t .
```

Then pin the `gazebo_model` submodule commit explicitly:

```bash
cd MPC_tilt_mt
git submodule update --init aerial_robot_simulation/gazebo_model/model
git -C aerial_robot_simulation/gazebo_model/model checkout 19bb718
cd ..
```

What this does:
- pulls `MPC_tilt_mt` at commit `5e0886833abf8ea4f96c1bbdde1b87f60fa7a6dd`
- pins `aerial_robot_simulation/gazebo_model/model` to commit `19bb718`

This avoids submodule ambiguity while staying compatible with `wstool` path constraints.

At this point your `src` should contain both `amoeba_pkg` and `MPC_tilt_mt`.

### 2.1 For Ubuntu 20.04 + ROS Noetic

Install ROS Noetic and source:

```bash
source /opt/ros/noetic/setup.bash
```

If first time using `rosdep`:

```bash
sudo rosdep init
rosdep update
```

Then install ROS dependencies from package manifests:

```bash
cd ~/[path_to_ws]
wstool merge -t src src/MPC_tilt_mt/aerial_robot_noetic.rosinstall
wstool update -t src
rosdep install -y -r --from-paths src --ignore-src --rosdistro noetic
```

### 2.2 For Ubuntu 22.04 + ROS-O

Run configure script and source ROS-O:

If you already have installed ROS-O, skip this to `ros dependencies`: 
```bash
./src/MPC_tilt_mt/configure.sh
source /opt/ros/one/setup.bash
```

If first time using `rosdep`:

```bash
sudo rosdep init
rosdep update
```

Then install `ros dependencies`:

```bash
cd ~/[path_to_ws]
wstool merge -t src src/MPC_tilt_mt/aerial_robot_${ROS_DISTRO}.rosinstall
wstool update -t src
rosdep install -y -r --from-paths src --ignore-src --rosdistro $ROS_DISTRO
```

### 3. Install python packages and link to acados

```bash
pip install -r src/MPC_tilt_mt/aerial_robot_control/scripts/requirements.txt
```

For VIM4 (Ubuntu 20.04 / Python 3.8), use:

```bash
pip install -r src/MPC_tilt_mt/aerial_robot_control/scripts/requirementsVIM4.txt
```

For first run, uncomment model entries in:

`src/MPC_tilt_mt/aerial_robot_control/scripts/nmpc/gen_nmpc_code_all.sh`
or the first run, **uncomment** these code in `MPC_tilt_mt/aerial_robot_control/scripts/nmpc/gen_nmpc_code_all.sh`
```bash
MODELS=(
    NMPCFixQdAngvelOut
    NMPCFixQdThrustOut
    NMPCTiltQdNoServo
    NMPCTiltQdServo
    NMPCTiltQdServoDist
    NMPCTiltQdServoImpedance
    NMPCTiltQdServoThrustDist
    NMPCTiltQdServoThrustImpedance
    NMPCTiltTriServo
    NMPCTiltBiServo
    NMPCTiltBi2OrdServo
    MHEWrenchEstAccMom
)
```

### 4. Build

```bash
cd ~/[path_to_ws]
catkin build
```

Optionally add to `~/.bashrc`:

```bash
source ~/[path_to_ws]/devel/setup.bash
```

### 5. If build is successful

Comment back the temporary first-run model edits in `gen_nmpc_code_all.sh`.

## Notes

- If catkin jobserver-related errors appear (often in `aerial_robot_control`), run `catkin build` again.
- If NumPy version conflicts appear in ROS-O, use `numpy==1.21.5`.
