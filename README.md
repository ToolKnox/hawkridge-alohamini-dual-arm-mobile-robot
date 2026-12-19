# AlohaMini2 Dual-Arm Mobile Robot with Lift

![AlohaMini2 dual-arm mobile robot: two arms on a lift tower above a three-wheel omni base, with the power wiring in the rear bay](images/cover.jpg)

AlohaMini2 is a 3D-printed mobile robot with two arms, built for robot-learning projects at home or in a lab. Two 6+1 axis arms ride on a lift tower that moves them up and down, the base drives in any direction on three omni wheels, and five small USB cameras give the views a learning policy needs. A Raspberry Pi 5 on the robot runs the open-source LeRobot-based software. Two lighter leader arms on your desk steer the robot's arms by hand, so you can record demonstrations and train policies with LeRobot. Every joint is a Feetech serial bus servo: 11 standard STS3215, 7 high-torque STS3095 and 14 STS3215 in the leader arms.

Remix of [AlohaMini](https://github.com/liyiteng/AlohaMini) and [AM-ARM200](https://github.com/liyiteng/AM-ARM) by Li Yiteng and Wu Zhiyong, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Everything the guide refers to is in this repository. The 51 print files this build uses are in `print-files/`. The original AlohaMini2 documents (assembly guide, print guide, upstream parts list) and the base and tower assembly photos are in `source/upstream/AlohaMini/AlohaMini2/docs/`, and the follower and leader arm assembly photos are in `source/upstream/AM-ARM/am-arm200/media/assembly/`. STEP files of every part are next to the STL files in `source/upstream/`. The robot software, lerobot_alohamini, is a separate repository: https://github.com/liyiteng/lerobot_alohamini (the guide was checked against commit `92b05d1a3978577fa87f84f6ed0f17beed8e4c8b`).

AlohaMini2 is a mobile robot for robot-learning work. A three-wheel omni base carries a printed lift tower. A shoulder
block rides up and down the tower on track bearings, driven by a gear on a high-torque servo, and two 6+1 axis follower
arms hang from a T-frame on that block. A Raspberry Pi 5 in the rear bay talks to every servo over two serial buses and
streams five USB cameras. On your desk, two lighter leader arms plug into your PC: you move them by hand, and the robot's
arms copy the motion. That is how you record demonstrations for LeRobot.

This guide builds one version: AlohaMini2 with AM-ARM200 arms. It does not cover AlohaMini1 or the Pro model, whose
parts are different.

### What you need

- The printed parts (section 3): about 6 kg of PETG, PLA or ABS.
- Everything in the Bill of Material: 11 STS3215 12 V servos, 7 STS3095 servos, 14 STS3215 7.4 V servos for the leader
  arms, four Waveshare bus servo adapters, the Raspberry Pi 5 with heatsink and microSD card, five USB cameras, two 12 V
  battery packs, the 12-to-5 V USB-C converter, DC and USB cables, bearings, steel pins, the aluminium bar, screws,
  nuts, heat-set inserts, epoxy and cable wrap.
- Three 127 mm omni wheels from Omnia Wheel (https://www.omniawheel.com/, the 127 mm / 5 inch wheel, 74A rollers). The
  printed hex connector on each wheel servo plugs into the hub of this wheel. Common aluminium 127 mm omni wheels have
  a round bore with a bolt flange instead and do not fit the printed connector, so they are not in the Bill of Material.
- A PC with Ubuntu Linux and four free USB ports (two for the leader arms) on the same network as the robot.
- Tools: soldering iron with a heat-set insert tip, hex screwdrivers (1.5 to 3 mm), a digital multimeter, a rubber
  mallet, a hacksaw and a file for the aluminium bar, flush cutters for supports.
- Optional: a small HDMI monitor with a 75 x 75 mm mounting pattern for the rear bracket, and a metal counterweight block
  for the rear bay (see section 12).

### Safety first

- The 12 V packs are lithium-ion. Buy them new with built-in protection, charge them with a 12.6 V charger made for 3S
  packs (many packs include one) on a non-flammable surface, and never leave them charging unattended.
- The STS3095 servos are strong (95 kg.cm). Keep fingers out of the arm joints and the lift rack while the robot is
  powered, and keep a hand near the battery plug during the first tests.
- Never connect 12 V to a leader arm: its 7.4 V servos run from the 5 V adapter only.
- The base can carry a lot of weight but can tip when both arms reach out at the top of the lift. Test with the arms low
  first.

### 1. Install the software first

You set servo IDs, calibrate and drive the robot with lerobot_alohamini, the LeRobot-based software by the same authors
(https://github.com/liyiteng/lerobot_alohamini, Apache-2.0). Install it on both the PC and the Raspberry Pi before you
touch the servos. This guide was checked against commit 92b05d1a.

1. Flash Raspberry Pi OS (64-bit) onto the microSD card with Raspberry Pi Imager. In the imager settings, set a user
   name, your Wi-Fi and enable SSH. Boot the Pi once on a USB-C phone charger and note its IP address.
2. On the PC (x86-64) install Miniconda; on the Pi (ARM64) install Miniforge. Both installers come from their official
   download pages.
3. On both machines run:

```
git clone https://github.com/liyiteng/lerobot_alohamini.git
cd lerobot_alohamini
conda create -y -n lerobot_alohamini python=3.12
conda activate lerobot_alohamini
pip install -e ".[all]"
pip install pyzmq feetech-servo-sdk
conda install -y ffmpeg=7.1.1 -c conda-forge
sudo usermod -a -G dialout $USER
```

4. Reboot both machines so the serial-port permission takes effect.
5. If you want to upload datasets, create a Hugging Face account and log in with `hf auth login`.

### 2. Set the servo IDs

Every servo on a bus needs its own ID, and the software expects fixed numbers. Set them one servo at a time, before the
servo goes into a printed part. Label each servo with its ID on a piece of tape.

Connect one bus servo adapter to the PC with a USB cable, power it (12 V battery for 12 V servos, the 5 V adapter for
the 7.4 V leader servos), and plug a single servo into it. New servos all answer on ID 1. In the lerobot_alohamini
folder, run for example:

```
python examples/debug/motors.py configure_motor_id --id 1 --set_id 8 --port /dev/ttyACM0
```

Find the right port name with `lerobot-find-port` or `ls /dev/ttyACM*`.

| Servo | Type | ID |
|---|---|---|
| Rear-right wheel | STS3215 12 V | 8 |
| Front wheel | STS3215 12 V | 9 |
| Rear-left wheel | STS3215 12 V | 10 |
| Lift axis | STS3095 | 11 |
| Each arm, base to gripper | follower: STS3215 12 V and STS3095; leader: STS3215 7.4 V | 1 to 7 |

The arm joints, in order, are shoulder pan (1), shoulder lift (2), elbow (3), wrist flex (4), wrist yaw (5), wrist roll
(6) and gripper (7). Each follower arm uses three STS3095 at the heavily loaded joints and four STS3215; the AM-ARM200
assembly photos in the GitHub repository show which joint takes the larger STS3095 body.

The 7.4 V servos for the leader arms leave the factory in multi-turn mode. With all seven leader servos of one arm on
the adapter, reset them to single-turn mode and check them:

```
python examples/debug/motors.py configure_motor_phase --set_phase 12 --port /dev/ttyACM0
python examples/debug/motors.py get_motors_states --port /dev/ttyACM0
```

The Feetech FD debug tool (baud rate 1000000) can do the same on Windows if you prefer.

### 3. Print the parts

Print at normal layer height with 15 to 25 % infill. Load-bearing parts (chassis, tower posts, shoulder block, T-frame
and all follower arm parts) need 6 walls; 4 walls is the bare minimum. Leader arm parts are fine with 2 walls. PETG is
tougher than PLA but strings more on the lift rack teeth; ABS needs an enclosed printer. Remove all supports, especially
in the wheel pockets, cable channels, pin slots and insert holes. The parts fit a 256 mm class printer bed.

Mobile base and tower (print once unless a count is given):

| File | Qty | Use |
|---|---|---|
| OB_Chassis_Segment_1of3_PrintOptimized | 3 | the three chassis segments |
| OB_Chassis_Frame_Joiner | 3 | joins the segments |
| OB_Chassis_Locking_Wedge | 3 | tapered wedges that lock the tower base |
| OB_Chassis_Bearing_Cover | 3 | holds the outer wheel bearing |
| OB_Chassis_Wheel_Axle_Connector | 3 | hex connector, wheel servo to omni wheel |
| O_POST4_Connector_Base, O_Main_Assembly_Post4 | 1 each | lowest tower section and its hex base |
| OB_Main_Assembly_Post3, Post2, Post1 | 1 each | upper tower sections with the lift rack |
| OB_POST4_Mount_Adapter, OB_POST4_RPi_Mount | 1 each | rear bay and Raspberry Pi mount |
| OB_Buck_Converter_Mount | 1 | 12-to-5 V converter holder |
| OB_Main_Monitor_Connector | 1 | optional display bracket (75 x 75 mm holes) |
| OB_T_Connector_Left, Middle, Right | 1 each | shoulder T-frame |
| OB_Z_Axis_Servo_Gear | 1 | lift gear on the STS3095 |
| OB_T_Camera_Mount | 1 | chest camera bracket |
| OB_Top_Camera_Mount | 1 | twin top camera mast |
| OB_Top_Camera_Back_Cover | 2 | top camera backs |
| O_Chassis_Dowel_Pin_12_80, O_T_Connector_Dowel_Pin_12_25, O_T_Connector_Cross_Bar | - | printed stand-ins only |

The last row holds printed substitutes for the steel pins and the aluminium bar. They are much weaker: use the steel
pins and the 2040 bar from the Bill of Material for a working robot.

Arms (print each set twice, once per side). Follower: O_F_J1_Base, O_F_J2_Rotation, OB_F_J3_Shoulder, OB_F_J4_Elbow,
OB_F_J5_Elbow_Wrist_Bracket, OB_F_J5_Pin_Bearing (or OB_F_J5_Pin_No_Bearing), OB_F_J56_Bottom, OB_F_J56_Top,
OB_F_J56_Wrist_Housing, OB_F_J7_Gripper, OB_F_J7_Jaw, OB_F_Camera and OB_F_WaveShare_Mounting_Plate. Leader:
O_L_J1_Base, O_L_J2_Rotation, O_L_J3_Shoulder, O_L_J4_Elbow, O_L_J5_Elbow_Wrist_Bracket, O_L_J5_Pin_No_Bearing (or
O_L_J5_Pin_Bearing), O_L_J56_Bottom, O_L_J56_Wrist_Housing, O_L_J7_Handle, O_L_J7_Trigger, O_L_J7_Wrist_Roll and
O_L_WaveShare_Mounting_Plate. If the large shoulder and elbow parts warp when printed flat, print them standing up.

### 4. Build the two leader arms

Work through the AM-ARM200 leader steps for each arm; the assembly photos in the GitHub repository show every stage.

1. Fit the base servo (ID 1) into the base, then the shoulder servo (2) and the shoulder upright, the upper arm link,
   the elbow servo (3) and the elbow link. Start every screw loosely and tighten once the parts are aligned. Use the M3 x
   10 mm screws for printed parts and the small screws that come with each servo for the horns.
2. Heat the M3 inserts into the J56 part with the soldering iron and the insert tip at about 220 to 240 C. Press them in
   straight and flush. A leader arm takes up to 36 inserts (servo mounts and side panels).
3. Fit the wrist servos (4, 5, 6), the elbow-wrist pin (the no-bearing pin is fine on a leader) and the wrist cover.
4. Fit the gripper linkage, the trigger and the gripper servo (7).
5. Clip a bus servo adapter onto the printed plate on the base and chain the servo cables joint to joint.
6. Move every joint by hand: nothing may bind and no cable may be pinched.

### 5. Build the two follower arms

The follower arms follow the same order with 12 V servos. Use 6-wall prints here.

1. Fit the base servo into the base and route its cable through the opening, then the shoulder servos and the shoulder
   link, the opposite shoulder servo and the upper arm shell.
2. Press a 6701 bearing (12 x 18 x 4 mm) and the spacer onto the elbow-wrist pin, then build the elbow housing around the
   elbow servo and close it.
3. Heat 4 M3 inserts into the follower parts that take them.
4. Route the wrist servo cable before you close the wrist section, then fit the wrist extension and gripper linkage.
5. Mount a USB camera on the wrist plate with two M2 x 12 mm screws (section 10 explains the camera sandwich).
6. Put the bus servo adapter into its printed cover and slide the cover into the slot on the base.
7. Optional: glue rubber or silicone pads onto the gripper fingers for more grip.

Each follower arm uses about 74 of the M3 x 10 mm screws.

### 6. Build the chassis

1. Dry-fit the three chassis segments with the frame joiners. They only go together one way.
2. Push the three tapered locking wedges into their slots. Mind the taper direction: the wedges must clamp the tower base
   tight once it is pressed in (section 8).
3. Mix the epoxy, coat the mating faces and the joiners, press the segments together until fully seated and let the
   epoxy cure as its pack says.
4. Fit the three wheel servos (IDs 8, 9, 10) in their pockets in the orientation of the ID table (front wheel 9, rear
   right 8, rear left 10). Fasten them with the screws that come with the servos.
5. Chain the bus: servo 8 to servo 9 and servo 9 to servo 10 with the short cables, and plug a long (90 cm or longer)
   cable into servo 10. That long cable later runs up the tower to the lift servo 11; a 140 cm cable gives more slack.

### 7. Fit the axles and omni wheels

1. Put four M3 x 10 mm screws into each hex wheel connector. Press the connector onto the servo output disc, turn it until
   the four screw tips drop into the disc holes, and tighten them through the access opening.
2. Slide the omni wheel onto the hex connector.
3. Push a 12 x 80 mm steel pin through the chassis wall, the 6701 bearings and the wheel hub into the connector. Add a
   12 mm washer if the wheel has side play.
4. Snap the printed bearing cover over the outer bearing.
5. First drive test: plug the wheel bus into a bus servo adapter, power the adapter from a 12 V pack and connect it to
   the PC. From the lerobot_alohamini folder run `python examples/debug/wheels.py --port /dev/ttyACM0` and drive with W,
   S, A and D. All three wheels must turn smoothly; swap a mis-numbered servo ID now if one wheel turns the wrong way.

### 8. Build and mount the lift tower

1. Stack the tower from the bottom: O_POST4_Connector_Base, then O_Main_Assembly_Post4, OB_Main_Assembly_Post3,
   OB_Main_Assembly_Post2 and OB_Main_Assembly_Post1. Epoxy every contact face, keep the lift rack in one straight line
   and wipe off squeezed-out epoxy before it cures.
2. Set the chassis down with servo 9 (front wheel) toward you. The lift rack also faces you.
3. Press the tower's hex base into the chassis socket. Turn the robot over and tap around all six sides with the rubber
   mallet until the flange sits flush with the chassis.
4. Feed the long cable from servo 10 through the centre hole and the side cable channels of the tower, and stand the base
   upright again.

### 9. Build the shoulder lift block

1. Press the eight 624ZZ bearings (4 x 13 x 5 mm) into the shoulder bearing block. All must sit flush and spin freely.
2. Put four M3 x 10 mm screws into the lift gear. Push the 12 x 25 mm steel pin in from the right side, turn the gear until
   the screw tips find the holes in the STS3095 output disc (ID 11), and tighten them through the side windows.
3. Cut the 2040 aluminium bar to 240 mm with a hacksaw, square and deburr the ends with a file, and epoxy it into the
   T-frame (OB_T_Connector_Left, Middle and Right). Let the epoxy cure fully before the arms go on.
4. Slide the shoulder block onto the tower rails. It must travel the full height without binding. Plug the long cable
   from servo 10 into the lift servo 11.

### 10. Install the cameras

The cameras are small housed 720p USB modules about 36 x 36 mm, like the H65 camera upstream used. Each housing has a
removable back cover: unscrew it, place the printed mount or back cover between the camera body and its cover, and
close it with two M2 x 12 mm screws.

- Two cameras go into the top camera mast (forward and backward view) with OB_Top_Camera_Back_Cover.
- One camera goes into the chest bracket (OB_T_Camera_Mount).
- One camera sits on each follower wrist (section 5).

Use cameras with at least 1 m of cable for the top mast and 2 m for the chest and wrist cameras.

### 11. Mount the follower arms and route the cables

1. Bolt the left and right follower arms to the T-frame with the M3 x 18 mm screws and M3 nuts, one arm on each side.
2. Feed each arm's DC power lead, USB-C data cable and camera cable through the cable ports in the tower.
3. Plug the lift servo bus (from servo 11) into the left arm's bus servo adapter. The wheels and the lift then share the
   left arm's bus. Leave enough slack for the shoulder to travel its full height.
4. Bundle the cables per side and slide spiral cable wrap over them:

| Side | Cables in the bundle |
|---|---|
| Left | arm DC power, arm USB-C, wrist camera USB, chest camera USB, lift servo bus |
| Right | arm DC power, arm USB-C, wrist camera USB |

### 12. Power and compute

1. Fit the heatsink on the Raspberry Pi 5 and mount the Pi on its printed mount in the rear bay. Fit the 12-to-5 V
   converter in its holder.
2. Wire the power:

| Path | Connection |
|---|---|
| Arms | 12 V pack 1 -> 1-to-2 DC splitter -> 1 m DC extension -> each follower arm's bus servo adapter |
| Compute | 12 V pack 2 -> 12-to-5 V USB-C converter -> Raspberry Pi 5 USB-C power port |
| Leader arms (desk) | 5 V 4 A adapter -> 1-to-2 DC splitter -> each leader arm's bus servo adapter |

3. Before the Pi goes on the converter, check its output with the multimeter: 5.0 to 5.2 V. The Pi 5 needs 5 V at up to
   5 A. Unless a supply tells the Pi over USB-C PD that it can deliver 5 A, the Pi limits its USB ports to 600 mA in
   total, which is too little for the cameras. With the 5 V 5 A converter from the Bill of Material, add the line
   `usb_max_current_enable=1` to `/boot/firmware/config.txt` on the Pi and reboot. Never add it on a 3 A supply.
4. Connect the two follower adapters to the Pi with USB-A to USB-C cables.
5. Put both packs in the rear bay. Upstream also places a metal counterweight block there to balance the arms; its mass is
   not given, so add weight until the robot no longer tips forward with both arms stretched out at the top of the lift.
6. Optional: mount a small monitor on the rear bracket with four M3 x 6 mm screws.

The Pi 5 has four USB ports. The two follower adapters take two, and the default camera setting uses two cameras
(forward and right wrist). Upstream advises one USB port per camera rather than a hub, so enable more cameras only as
your ports allow, and test them at the lower resolution the software sets for extra cameras.

### 13. Configure ports and cameras

1. On the Pi, plug in one follower adapter at a time and run `lerobot-find-port`. Put the two port names into
   `left_port` and `right_port` in `src/lerobot/robots/alohamini/config_alohamini.py`. The left port is the bus that also
   carries the wheels and the lift.
2. Run `lerobot-find-cameras` and set each camera path in the same file. The cameras you do not use stay commented out.
3. On the PC, the leader arm scripts expect the ports `/dev/am_arm_leader_left` and `/dev/am_arm_leader_right`. Create
   those names with udev rules as the lerobot_alohamini docs describe, or edit the paths in the scripts consistently.

### 14. Calibrate

1. Follower arms (on the Pi, over SSH): `python -m lerobot.robots.alohamini.alohamini_calibrate --robot_model alohamini2`.
   For each joint, set it to its mechanical middle and press Enter, turn it 90 degrees one way and press Enter, then 90
   degrees the other way and press Enter.
2. Leader arms (on the PC): `python examples/alohamini/calibrate_bi.py --teleop.id am_leader_bi --teleop.arm_profile
   am-leader-6dof`.
3. Power-cycle all four arms after calibration.

### 15. First lift test and first teleoperation

1. Lift test: power the follower arms from pack 1, connect the left arm's adapter to the Pi, and on the Pi run
   `python examples/debug/axis.py --port /dev/ttyACM0` (use the left port). Move with U and J, short moves first.
2. Start the robot host on the Pi: `python -m lerobot.robots.alohamini.alohamini_host --robot_model alohamini2`.
3. On the PC, start teleoperation with the Pi's IP address: `python examples/alohamini/teleoperate_bi.py
   --robot.remote_ip <Pi_IP> --robot.robot_model alohamini2 --teleop.id am_leader_bi --teleop.arm_profile
   am-leader-6dof`.
4. Move the leader arms slowly. The host stops the robot if the PC stops sending for about a second, and it holds a
   joint that stalls against an obstacle until you move the leader back.
5. Record datasets with `examples/alohamini/record_bi.py` using the same robot model and teleop settings, then train and
   evaluate with LeRobot as the lerobot_alohamini docs describe.

### Troubleshooting

- A servo does not answer: two servos on one bus share an ID. Disconnect all but one and read or set its ID again.
- A leader joint jumps or spins past a full turn: the 7.4 V servos are still in multi-turn mode. Run the
  `configure_motor_phase --set_phase 12` step again.
- The robot drives in the wrong direction or turns instead of driving straight: the wheel IDs are swapped. Check 8 (rear
  right), 9 (front), 10 (rear left).
- The lift stalls or chatters: check the lift rack for epoxy or support remains and that the shoulder block slides freely
  by hand with the servo unplugged. Recheck the four gear screws.
- The Pi reboots or shows a power warning: measure the converter output under load (5.0 to 5.2 V) and check that
  `usb_max_current_enable=1` is in `/boot/firmware/config.txt` (section 12).
- A camera drops out: give it its own USB port and lower its resolution, and check that the cable is not pulled when the
  lift is at the top.
- Port names change after a reboot: set fixed port names with udev rules and keep them the same in every script.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-alohamini-dual-arm-mobile-robot/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=alohamini-dual-arm-mobile-robot)
- [Bill of Material (PDF)](docs/AlohaMini2%20Dual-Arm%20Mobile%20Robot%20with%20Lift%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/AlohaMini2%20Dual-Arm%20Mobile%20Robot%20with%20Lift%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 51 print files (STL) this build uses: the mobile_base2 chassis, axle connectors, lift tower posts, shoulder lift block and T-frame, camera, Raspberry Pi and buck converter mounts, and the AM-ARM200 follower and leader arm parts, unchanged from the original.
- `source/upstream/AlohaMini/` - the AlohaMini repository at commit `a8ebf772ee206d682412a01da23e25f917d5c107`: AlohaMini2 hardware (STL and STEP), documents and photos, README and the Apache-2.0 `LICENSE`.
- `source/upstream/AM-ARM/` - the AM-ARM repository at commit `c8dffab5763c34d822f069b64a1dbf3d4437e5c1`: AM-ARM200 follower and leader arm STL and STEP files and assembly photos, README and the Apache-2.0 `LICENSE`. The Pro arm, the URDF simulation meshes, the banner and the demo GIF are left out; they stay at the original commit.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes and the upstream licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Li Yiteng and Wu Zhiyong - AlohaMini, https://github.com/liyiteng/AlohaMini (commit `a8ebf772ee206d682412a01da23e25f917d5c107`), and AM-ARM200, https://github.com/liyiteng/AM-ARM (commit `c8dffab5763c34d822f069b64a1dbf3d4437e5c1`). Software: lerobot_alohamini, https://github.com/liyiteng/lerobot_alohamini.

Apache License 2.0 - see `LICENSE` (the upstream licence text, also kept at `source/upstream/AlohaMini/LICENSE` and `source/upstream/AM-ARM/LICENSE`). The lerobot_alohamini software is Apache-2.0 as well and is linked, not included.

Changes in this repository: a new build guide for the AlohaMini2 version only (software install, servo IDs, printing, leader and follower arms, chassis, omni wheels, lift tower, shoulder lift block, cameras, cable routing, power and compute, port and camera setup, calibration, first lift test and teleoperation, troubleshooting) and a Bill of Material with US-available parts and every fastener, bearing and pin size on its own row. The print files are collected in `print-files/`; OB_Chassis_Segment_1of3.stl is not among them because the print guide uses the PrintOptimized segment. Print files, CAD and photos are unchanged.
