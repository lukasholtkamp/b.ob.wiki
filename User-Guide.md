# Quick Start guide
* Connect the Raspberry pi to a monitor via HDMI.
* Connect Battery to motor drivers.
* Wait until the open terminal on the monitor shows the "Turn on Xbox controller".
* Start up the controller by pressing the guide button in the center of the controller as shown in the diagram  (button must light up continuously)
* Press Button X for Basic Driving (This should be displayed on the screen also).
* Unplug the monitor from the Raspbery pi and place in an open area for safe driving. 

* Steering:
  * RT --> Forward
  * LT --> Reverse
  * LSB --> Turning
![Diagram](https://github.com/lukasholtkamp/b.ob/assets/138714463/38bd3be8-b94b-432c-b7cb-f6677a8d4dc2)
Source: [https://gist.github.com/palmerj/586375bcc5bc83ccdaf00c6f5f863e86](https://gist.github.com/palmerj/586375bcc5bc83ccdaf00c6f5f863e86)

* Press Button B to shut the program down

# Configuration Guide
## Teleoperation Configuration
### Parameters

- **`require_enable_button`** (bool, default: true)
  - Whether to require the enable button for enabling movement.

- **`enable_button`** (int, default: 0)
  - Joystick button to enable regular-speed movement.

- **`axis_linear.<axis>`**
  - Joystick axis to use for linear movement control.
    - `axis_linear.x` (int, default: 5)
      - For B.ob, this is the "RT" button, which is number 4, used for forward movement.
    - `axis_linear.y` (int, default: -1)
    - `axis_linear.z` (int, default: -1)

- **`scale_linear.<axis>`**
  - Scale to apply to the joystick linear axis for regular-speed movement.
    - `scale_linear.x` (double, default: 0.5)
    - `scale_linear.y` (double, default: 0.0)
    - `scale_linear.z` (double, default: 0.0)

- **`axis_linear_reverse.<axis>`**
  - Joystick axis to use for linear movement control for backward movement.
    - `axis_linear_reverse.x`
      - For B.ob, this is the "LT" button, which is number 5, used for backward movement.

- **`scale_linear_reverse.<axis>`**
  - Scale to apply to the joystick linear axis for regular-speed backward movement.
    - `scale_linear_reverse.x` (double, default: 0.5)

- **`axis_angular.<axis>`**
  - Joystick axis to use for angular movement control.
    - `axis_angular.yaw` (int, default: 2)
      - For B.ob, this is the "LSB" left joystick, which is number 0.
    - `axis_angular.pitch` (int, default: -1)
    - `axis_angular.roll` (int, default: -1)

- **`scale_angular.<axis>`**
  - Scale to apply to the joystick angular axis.
    - `scale_angular.yaw` (double, default: 0.5)
    - `scale_angular.pitch` (double, default: 0.0)
    - `scale_angular.roll` (double, default: 0.0)

## Controller Limits Configuration
### Parameters

- **`publish_rate`** (double, default: 50.0)
  - Frequency (in Hz) at which the odometry is published. Used for both tf and odom.

- **`wheel_separation_multiplier`** (double, default: 1.0)
  - Multiplier applied to the wheel separation parameter. This is used to account for a difference between the robot model and a real robot.

- **`wheel_radius_multiplier`** (double, default: 1.0)
  - Multiplier applied to the wheel radius parameter. This is used to account for a difference between the robot model and a real robot.

- **`cmd_vel_timeout`** (double, default: 0.5)
  - Allowed period (in seconds) between two successive velocity commands. After this delay, a zero speed command will be sent to the wheels.

- **`base_frame_id`** (string, default: base_link)
  - Base frame ID, which is used to fill in the child_frame_id of the Odometry messages and TF.

- **`linear.x.has_velocity_limits`** (bool, default: false)
  - Whether the controller should limit linear speed or not.

- **`linear.x.max_velocity`** (double)
  - Maximum linear velocity (in m/s).

- **`linear.x.min_velocity`** (double)
  - Minimum linear velocity (in m/s). Setting this to 0.0 will disable backwards motion. When unspecified, -max_velocity is used.

- **`linear.x.has_acceleration_limits`** (bool, default: false)
  - Whether the controller should limit linear acceleration or not.

- **`linear.x.max_acceleration`** (double)
  - Maximum linear acceleration (in m/s^2).

- **`linear.x.min_acceleration`** (double)
  - Minimum linear acceleration (in m/s^2). When unspecified, -max_acceleration is used.

- **`linear.x.has_jerk_limits`** (bool, default: false)
  - Whether the controller should limit linear jerk or not.

- **`linear.x.max_jerk`** (double)
  - Maximum linear jerk (in m/s^3).

- **`angular.z.has_velocity_limits`** (bool, default: false)
  - Whether the controller should limit angular velocity or not.

- **`angular.z.max_velocity`** (double)
  - Maximum angular velocity (in rad/s).

- **`angular.z.min_velocity`** (double)
  - Minimum angular velocity (in rad/s). Setting this to 0.0 will disable counter-clockwise rotation. When unspecified, -max_velocity is used.

- **`angular.z.has_acceleration_limits`** (bool, default: false)
  - Whether the controller should limit angular acceleration or not.

- **`angular.z.max_acceleration`** (double)
  - Maximum angular acceleration (in rad/s^2).

- **`angular.z.min_acceleration`** (double)
  - Minimum angular acceleration (in rad/s^2). When unspecified, -max_acceleration is used.

- **`angular.z.has_jerk_limits`** (bool, default: false)
  - Whether the controller should limit angular jerk or not.

- **`angular.z.max_jerk`** (double)
  - Maximum angular jerk (in m/s^3).

- **`enable_odom_tf`** (bool, default: true)
  - Publish to TF directly or not.

- **`wheel_separation`** (double)
  - The distance between the left and right wheel(s). The diff_drive_controller will attempt to read the value from the URDF if this parameter is not specified.

- **`wheel_radius`** (double)
  - Radius of the wheels. It is expected they all have the same size. The diff_drive_controller will attempt to read the value from the URDF if this parameter is not specified.

- **`odom_frame_id`** (string, default: "/odom")
  - Name of the frame to publish odometry in.


- **`velocity_rolling_window_size`** (int, default: 10)
  - The number of velocity samples to average together to compute the odometry twist.linear.x and twist.angular.z velocities.
