# RacingIllini RoboRacer Setup

This guide gets the RoboRacer simulator and Docker devkit running on Windows or macOS.

## Setup Architecture

```text
Native AutoDRIVE Simulator on Windows/macOS
+
Docker Desktop container running AutoDRIVE Devkit
+
Host networking
```

The simulator runs as a normal desktop app. The ROS 2 devkit and racing code run inside Docker.

## 1. Install Requirements

### Windows
Install:
- Docker Desktop for Windows
- AutoDRIVE Simulator for Windows
- Git
- Optional: WSL 2 Ubuntu for development

Open Docker Desktop once after installing.

### macOS
Install:
- Docker Desktop for Mac
- AutoDRIVE Simulator for macOS
- Git

Apple Silicon Macs may need the `--platform linux/amd64` flag.

## 2. Enable Docker Host Networking

Open Docker Desktop:

```text
Settings → Resources → Network → Enable host networking → Apply and restart
```

If you do not see this setting, update Docker Desktop.

## 3. Pull the Devkit Container

Open PowerShell on Windows or Terminal on macOS:

```bash
docker pull autodriveecosystem/autodrive_roboracer_api:2026-icra-practice
```

For Apple Silicon Mac, use:

```bash
docker pull --platform linux/amd64 autodriveecosystem/autodrive_roboracer_api:2026-icra-practice
```

## 4. Start the Devkit Container

### Windows PowerShell

```powershell
docker run --name autodrive_roboracer_api --rm -it --entrypoint /bin/bash --network=host --ipc=host --privileged autodriveecosystem/autodrive_roboracer_api:2026-icra-practice
```

### macOS Intel

```bash
docker run --name autodrive_roboracer_api --rm -it --entrypoint /bin/bash --network=host --ipc=host --privileged autodriveecosystem/autodrive_roboracer_api:2026-icra-practice
```

### macOS Apple Silicon

```bash
docker run --platform linux/amd64 --name autodrive_roboracer_api --rm -it --entrypoint /bin/bash --network=host --ipc=host --privileged autodriveecosystem/autodrive_roboracer_api:2026-icra-practice
```

You should now be inside the container:

```bash
root@docker-desktop:/#
```

## 5. Start the Devkit Bridge

Inside the container:

```bash
source /opt/ros/humble/setup.bash
source /home/autodrive_devkit/install/setup.bash
cd /home/autodrive_devkit
ros2 launch autodrive_roboracer bringup_headless.launch.py
```

Leave this terminal open.

## 6. Start AutoDRIVE Simulator

Open AutoDRIVE Simulator normally on your laptop.

Inside the simulator:
1. Load the RoboRacer practice environment.
2. Start the simulation.
3. Click the Connection / communication bridge button.

Expected terminal output:

```text
Connected!
```

If you see `Connected!`, the simulator is connected to the Docker devkit.

## 7. Open a Second Terminal for Teleop

Keep the first terminal running. Open a second PowerShell or Terminal window.

```bash
docker exec -it autodrive_roboracer_api bash
```

Inside the container:

```bash
source /opt/ros/humble/setup.bash
source /home/autodrive_devkit/install/setup.bash
ros2 run autodrive_roboracer teleop_keyboard
```

## 8. Move the Car

Click inside the teleop terminal and use:

```text
W = increase throttle / move forward
S = decrease throttle / slow down
A = steer left
D = steer right
X = stop
R = reset
```

The car should move in the simulator.

## 9. Success Checklist

Your setup works if:
- The container starts.
- The devkit bridge prints `Connected!`.
- `teleop_keyboard` moves the car using W/A/S/D.

## 10. Common Fixes

### Simulator does not connect
Make sure Docker host networking is enabled:

```text
Docker Desktop → Settings → Resources → Network → Enable host networking
```

Restart Docker Desktop and try again.

### Windows Firewall blocks simulator
When prompted, click `Allow access`.

Allow:
- Private networks
- Public networks

If you denied it earlier:

```text
Windows Security → Firewall & network protection → Allow an app through firewall → Allow AutoDRIVE Simulator
```

### Container name already exists

```bash
docker ps -a
docker rm autodrive_roboracer_api
```

Then rerun the Docker command.

### Apple Silicon Mac has platform issues
Use the AMD64 flag:

```bash
docker run --platform linux/amd64 --name autodrive_roboracer_api --rm -it --entrypoint /bin/bash --network=host --ipc=host --privileged autodriveecosystem/autodrive_roboracer_api:2026-icra-practice
```

### Teleop does not move the car
Check:
- Did the first terminal print `Connected!`?
- Is the simulator running, not paused?
- Did you click inside the teleop terminal?
- Did you source both setup files?
- Are you in the RoboRacer practice environment?

Rerun:

```bash
source /opt/ros/humble/setup.bash
source /home/autodrive_devkit/install/setup.bash
ros2 run autodrive_roboracer teleop_keyboard
```

## 11. Development Workflow

Everyone should follow this order:
1. Pull the container.
2. Run the devkit bridge.
3. Open the simulator.
4. Click Connection.
5. Confirm `Connected!`.
6. Run teleop.
7. Move the car.
8. Start autonomy development.

## 12. Team Standard

Use this standard setup:

```text
Simulator: native Windows/macOS app
Devkit: Docker container
Networking: Docker host networking
Manual test: teleop_keyboard
```

If the car moves with teleop, your machine is ready for development.
