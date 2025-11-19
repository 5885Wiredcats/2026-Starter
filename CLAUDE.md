# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an FRC (FIRST Robotics Competition) robot codebase for the 2025 season, built using AdvantageKit for comprehensive logging and replay capabilities. The robot features a swerve drive system with REV Spark motor controllers (NEO motors) and uses WPILib's command-based framework.

## Build Commands

**IMPORTANT**: This project uses Java from WPILib. When running Gradle commands via Bash, set JAVA_HOME first:
```bash
export JAVA_HOME="C:\Users\Public\wpilib\2025\jdk" && ./gradlew <command>
```

Alternatively, use WPILib VS Code which automatically sets up the Java environment.

### Basic Operations
- **Build the project**: `./gradlew build`
- **Deploy to robot**: `./gradlew deploy`
- **Run simulation**: `./gradlew simulateJava`
- **Run tests**: `./gradlew test`
- **Format code**: `./gradlew spotlessApply` (runs automatically on compile)
- **Check formatting**: `./gradlew spotlessCheck`

### AdvantageKit Specific
- **Replay logs**: `./gradlew replayWatch` - Watches for new log files and automatically replays them

### Code Quality
- Code formatting is enforced via Spotless and runs automatically before compilation
- Uses Google Java Format for Java files
- JSON, Gradle, and Markdown files are also formatted automatically

## Architecture

### AdvantageKit IO Layer Pattern

This codebase follows AdvantageKit's IO abstraction pattern, which separates hardware interfaces from business logic:

**Pattern Structure:**
- `*IO` interface: Defines inputs/outputs for a hardware component using `@AutoLog` annotations
- `*IOInputsAutoLogged`: Auto-generated class for logging inputs
- `*IO[Hardware]`: Real hardware implementation (e.g., `ModuleIOSpark`, `GyroIONavX`)
- `*IOSim`: Simulation implementation for testing
- Main subsystem class: Uses IO implementations and processes logged inputs

**Key IO Interfaces:**
- `ModuleIO`: Swerve module interface with implementations for Spark controllers (`ModuleIOSpark`) and simulation (`ModuleIOSim`)
- `GyroIO`: Gyro interface with implementations for NavX (`GyroIONavX`) and Pigeon2 (`GyroIOPigeon2`)

**Benefits:**
- All sensor data is automatically logged via AdvantageKit
- Easy to switch between real hardware, simulation, and log replay
- Hardware failures don't crash the code - empty implementations are used during replay

### Robot Modes

The robot operates in three modes (defined in `Constants.java`):
- **REAL**: Running on actual robot hardware, logs to USB stick at `/U/logs`
- **SIM**: Running physics simulation, logs to NetworkTables
- **REPLAY**: Replaying from log file for analysis/debugging

Switch between SIM and REPLAY by changing `Constants.simMode`.

### Subsystem Architecture

**Drive Subsystem** (`frc.robot.subsystems.drive`):
- `Drive`: Main subsystem managing 4 swerve modules, odometry, and PathPlanner integration
- `Module`: Individual swerve module logic (processes IO inputs, handles setpoints)
- `DriveConstants`: All drive-related constants (CAN IDs, PID values, physical dimensions, zero rotations)
- `SparkOdometryThread`: High-frequency odometry thread (100Hz) for accurate pose estimation
  - Runs asynchronously to reduce latency
  - Uses queues to pass samples to main thread
  - Validates all Spark signals before queuing

**Key Drive Features:**
- Field-relative driving with automatic alliance flipping
- PathPlanner integration with LocalADStar pathfinding
- Pose estimation with gyro fallback (uses kinematics if gyro disconnects)
- SysId routines for characterization
- Custom characterization commands for wheel radius and feedforward

### Hardware Configuration

**Swerve Module Layout** (order in arrays: FL, FR, BL, BR):
- Index 0: Front Left
- Index 1: Front Right
- Index 2: Back Left
- Index 3: Back Right

**CAN IDs** (configured in `DriveConstants.java`):
- Pigeon gyro: 9
- Drive motors: 13 (FL), 12 (FR), 10 (BL), 11 (BR)
- Turn motors: 23 (FL), 22 (FR), 20 (BL), 21 (BR)

**Module Zero Rotations**: Absolute encoder offsets stored in `DriveConstants` (frontLeftZeroRotation, etc.)

### Vendor Dependencies

Located in `vendordeps/`:
- **AdvantageKit**: Logging and replay framework
- **REVLib**: For Spark motor controllers
- **PathplannerLib**: Autonomous path following
- **Phoenix6**: CTRE devices (Pigeon2 gyro support)
- **URCL**: Unofficial REV-C Library for additional logging
- **NavX**: Gyro support (alternative to Pigeon2)

## Important Implementation Details

### Module Zero Calibration

When setting up swerve modules, you need to calibrate the zero positions:
1. Manually align all wheels pointing forward
2. Read the absolute encoder values
3. Update the zero rotations in `DriveConstants.java` (e.g., `frontLeftZeroRotation`)

### SparkUtil Error Handling

The `SparkUtil` class provides utilities for safely reading from Spark controllers:
- `ifOk()`: Only processes values if no REVLib error occurred
- `tryUntilOk()`: Retries configuration commands until successful
- `sparkStickyFault`: Tracks if any error occurred in current cycle

This prevents logging invalid data when CAN communication fails.

### Odometry Thread Synchronization

The `SparkOdometryThread` runs at 100Hz and uses a lock (`Drive.odometryLock`) to prevent race conditions:
- Lock is acquired in `Drive.periodic()` when processing inputs
- Lock is acquired in odometry thread when sampling sensors
- All module positions are timestamped and queued for processing

### Event Branch Auto-Commit

The build system includes an `eventDeploy` task that automatically commits changes when deploying on branches starting with "event". This helps track code versions during competitions.

### Build Constants

`BuildConstants.java` is auto-generated by the gversion plugin and includes:
- Git SHA, branch, and dirty status
- Build date and time
- Maven project name

## Simulation

The project supports WPILib simulation with physics:
- Sim GUI is disabled by default to support AdvantageKit replay
- Enable with `wpi.sim.addGui().defaultEnabled = true` in `build.gradle`
- Run with `./gradlew simulateJava`
- Uses `ModuleIOSim` and empty `GyroIO` implementation

## Testing and Characterization

**Characterization Commands** (available in auto chooser):
- "Drive Wheel Radius Characterization": Measures actual wheel radius by spinning in circles
- "Drive Simple FF Characterization": Measures kS and kV for velocity control
- "Drive SysId (Quasistatic/Dynamic)": Standard WPILib SysId routines

**Running Characterization:**
1. Select routine from dashboard auto chooser
2. Enable autonomous mode
3. Results print to console when command finishes (typically when disabled)

## Code Organization

- `frc.robot.Robot`: Main robot class, extends `LoggedRobot` from AdvantageKit
- `frc.robot.RobotContainer`: Configures subsystems, commands, and button bindings
- `frc.robot.Constants`: Runtime mode configuration (REAL/SIM/REPLAY)
- `frc.robot.commands.DriveCommands`: Static factory methods for drive commands
- `frc.robot.subsystems.drive`: Complete swerve drive implementation
- `frc.robot.util`: Utility classes (SparkUtil, LocalADStarAK pathfinder)

## PathPlanner Integration

- Autonomous routines stored in `src/main/deploy/pathplanner/`
- Paths: `.path` files define trajectories
- Autos: `.auto` files define complete autonomous routines
- Uses LocalADStarAK (AdvantageKit-compatible version) for pathfinding
- Configured in `Drive` constructor with holonomic drive controller (P=5.0)
