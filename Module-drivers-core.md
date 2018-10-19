# Module `drivers/core`

## Maintainers
| | Slack | Github |
| --- | --- | --- |
| Stefan | @stefandebruyn | @stefandebruyn |

## Related Issues
- [Abstract threaded robot type](https://github.com/ut-ras/r5-2019/issues/24)

## Usage

### `robotcore` module
`core.robotcore` contains abstract representations of robot subsystems intended to provide a common interface for both simulated and actual robots.

#### `RobotFrame`
A `RobotFrame` represents an entire robot. It holds collections of various mechanisms, namely `Motor`s.

#### `Motor`
Encapsulates the kinematic state of a motor (its instantaneous position, velocity, acceleration, and jerk). Descendants of `Motor` define an `update` method that updates the state in some way. For example, a `StepperMotor` is updated with a position `x` and a timestamp `t`, and its kinematics are calculated by approximating the slopes of dx/dt, dx2/dt2, and dx3/dt3.

### `robotmotion` module
`core.robotmotion` contains things relating to motion planning and profiling. Like `robotcore`, this module is built to be common ground for the simulator and the robot.

#### `MotionProfile`
A motion profile, at its simplest, is a velocity vs. time graph that describes the movement of an object in one dimension. Usually the graph is constructed in such a way that the object travels a precise distance and never violates some maximum velocity, acceleration, and jerk.

Motion profiles are described by the shape of the velocity vs. time graph they create. The common types are triangular, trapezoidal, and S-curve.

`make_tri`, `make_trap`, and `make_scurve` generate their respective profiles for some motion constraints and set of endpoints. `MotionProfile.state_at(t)` returns a `MotionState` representing the target state at time `t`.