# Camilo Perea

Mechanical engineering student at Universidad de los Andes (Bogotá, Colombia), finishing in
2027. I design and build machines: mechanisms, robots, and the electronics and code that drive
them. I'm interested in robotics, mechatronics and aerospace.

**CV:** [0980491.github.io](https://0980491.github.io/) · [PDF](https://0980491.github.io/Camilo_Perea_CV.pdf)

## Engineering projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/0980491/microfluidic-generator"><img src="media/thesis.jpg" alt="3D-printed pneumatic logic plates driving a matrix of haptic actuators"></a>
<h3><a href="https://github.com/0980491/microfluidic-generator">3D-printed pneumatic logic for haptics</a></h3>
My undergraduate thesis. Pneumatic "transistors" are printed inside the part, so a matrix of
haptic actuators doesn't need one external valve per point. Includes a browser tool that lays out the
logic and generates the plates to print: <a href="https://0980491.github.io/microfluidic-generator/">try it online</a>.
</td>
<td width="50%" valign="top">
<a href="https://github.com/0980491/knee-exoskeleton"><img src="media/knee-exo.jpg" alt="Knee exoskeleton prototype with the X4 actuator"></a>
<h3><a href="https://github.com/0980491/knee-exoskeleton">Knee exoskeleton for squats</a></h3>
A motor-assisted knee exoskeleton: ESP32 control over CAN with a phone interface, a MuJoCo
digital twin that predicts a 15 % lower knee torque when rising, and the story of a printed
cycloidal gearbox that failed.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/0980491/jellyfish-mechanism"><img src="media/jellyfish.jpg" alt="Jellyfish mechanism prototype"></a>
<h3><a href="https://github.com/0980491/jellyfish-mechanism">Jellyfish swimming mechanism</a></h3>
A single-motor double-cam mechanism that reproduces the moon jellyfish's swimming stroke
(RMS path error 11 % of the bell diameter). The bell is built from cut rods and print-in-place joints,
driven by a printed bevel-gear box.
</td>
<td width="50%" valign="top">
<a href="https://github.com/0980491/rover-additive-manufacturing"><img src="media/rover.jpg" alt="Competition excavation rover"></a>
<h3><a href="https://github.com/0980491/rover-additive-manufacturing">R.O.V.E.R.: additive manufacturing</a></h3>
DfAM engineer for a seven-person team in the ASME IAM3D R.O.V.E.R. challenge. I set the
material strategy, built the first all-printed excavation drive, and drove design changes from
failures and FEM: a 42 % lower peak stress, and a steel coupling where print reached its limit.
90 % of the parts are printed.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/0980491/robot-arm-dynamics"><img src="media/robot-arm.jpg" alt="3D-printed robot arm"></a>
<h3><a href="https://github.com/0980491/robot-arm-dynamics">Robot arm: trajectory and dynamics</a></h3>
A* path planning, closed-chain inverse kinematics and Newton–Euler torques for a pick-and-place
task. A spring that cuts motor torque by 37 %, a MuJoCo digital twin that tracks the plan
within 0.8 mm, and the real arm driven from a gamepad.
</td>
<td width="50%" valign="top">
<a href="https://github.com/0980491/esp32-rc-car"><img src="media/rc-car.jpg" alt="Wi-Fi RC car"></a>
<h3><a href="https://github.com/0980491/esp32-rc-car">Wi-Fi RC car</a></h3>
A fully self-designed printed car with a print-in-place steering assembly. An ESP32-C3 hosts
its own network and driving page, streams commands over WebSocket at 40 Hz, and stops by itself
if the link drops.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/0980491/control-systems"><img src="media/control.jpg" alt="Maglev step response"></a>
<h3><a href="https://github.com/0980491/control-systems">Control systems</a></h3>
PID control of an unstable magnetic-levitation table for CNC vibration isolation (3.6 %
overshoot, 0.18 s settling), and IMC-tuned height control of a propeller rig, code-generated
onto an ESP32.
</td>
<td width="50%"></td>
</tr>
</table>

## Software projects

- **[motionfetch](https://github.com/0980491/motionfetch)**: turns videos and images into
  terminal animations that run beside fastfetch (Python, PySide6).
- **[ezmathz](https://github.com/0980491/ezmathz)**: a fast mental-math trainer in the style of
  typing tests. [Live](https://0980491.github.io/ezmathz/).
- **[Autodesk Fusion on Hyprland](https://github.com/0980491/Autodesk_fusion_360_hyprland)**:
  a working Fusion 360 environment on Linux under Wine.
- **[Hyprland config](https://github.com/0980491/Hyprland_config)**: my Linux desktop, with my
  own Quickshell bar and panels.

## Tools

| | |
|---|---|
| **CAD** | Fusion 360, Autodesk Inventor, FreeCAD |
| **Analysis and simulation** | MATLAB, Simulink / Simscape, MuJoCo, FEM, Python (NumPy, SciPy) |
| **Embedded** | ESP32, Arduino, PlatformIO, C++ |
| **Fabrication** | FDM printing (PLA, PETG, TPU), print-in-place design, Klipper |
| **Software** | Python, Linux, Docker, Git |

**Languages:** Spanish (native), English (fluent), German (basic).
