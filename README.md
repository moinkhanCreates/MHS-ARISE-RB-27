<div align="center">

![Status](https://img.shields.io/badge/Status-CAD%20Development-0284c7?style=flat-square)
![CAD Format](https://img.shields.io/badge/CAD%20Format-STL%20Assembly-dc2626?style=flat-square)
![Scope](https://img.shields.io/badge/Scope-Mechanical%20Chassis%20%26%20Manipulator-ea580c?style=flat-square)
![Envelope](https://img.shields.io/badge/Envelope-700%20%C3%97%20690%20%C3%97%20685%20mm-7dd3fc?style=flat-square&labelColor=334155&color=bae6fd)
![License](https://img.shields.io/badge/License-Not%20Yet%20Specified-64748b?style=flat-square)

# MHS-ARISE-RB-27

### Mechanical Chassis & Two-Stage Lift Manipulator · CAD Development

</div>

Mechanical chassis, drivetrain, retractable payload deck, slew-ring turret, two-stage telescoping lift, and parallel-jaw gripper CAD for a four-wheel mecanum mobile manipulator (`rev B`). Designed to fold within a **700 × 700 × 700 mm** start-zone envelope (`700 × 690 × 685 mm` folded) while carrying up to three payload blocks up a **3500 mm (9.7°)** ramp to an elevated **1000 × 1000 mm** drop-off platform.

---
## REALTIME SIMULATION https://drive.google.com/file/d/1_ZIABBNiRDB6Qk3nwXzBpHye3Yy01zIi/view?usp=drivesdk 
## CAD Preview

<p align="center">
  <img src="assets/cad_preview_iso.png" alt="MHS-ARISE-RB-27 Isometric CAD Assembly" width="100%" />
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/cad_preview_alt.png" alt="Rear Isometric CAD View" width="100%" />
    </td>
    <td width="50%" align="center">
      <img src="assets/cad_preview_top.png" alt="Top Orthographic CAD View" width="100%" />
    </td>
  </tr>
  <tr>
    <td align="center"><sub><b>Rear Isometric View</b> — Turret slew ring, pocketed frame rails, and recessed gripper pads</sub></td>
    <td align="center"><sub><b>Top Orthographic View</b> — 534 mm wheelbase, 624 mm track, dual component bays, and deck plate</sub></td>
  </tr>
</table>

<p align="center">
  <img src="assets/cad_preview_front.png" alt="Front Orthographic CAD View" width="80%" />
  <br />
  <sub><b>Front Orthographic View</b> — Dual sliding front gate leaves, 500 mm claw beam, and 152 mm mecanum wheels</sub>
</p>

---

## Design Highlights

- **Compact Start-Zone Envelope (`700 × 690 × 685 mm`)**: Fits inside the `700 × 700 × 700 mm` start box with a `534 mm` wheelbase, `624 mm` track width, and `450 mm` clear inner rail spacing (`686 × 47 × 95 mm` pocketed side rails).
- **Holonomic Mecanum Drivetrain**: Four `152 mm` diameter × `66 mm` wide mecanum wheels (axle height `76 mm`) driven by compact `60 × 53 × 60 mm` drive motor assemblies for zero-radius heading corrections and lateral alignment at storage columns.
- **Retractable Payload Deck & Dual Sliding Front Gate**:
  - `388 × 390 × 10 mm` sliding floor plate (top face at `z = 40 mm`) that retracts `400 mm` rearward beneath the turret (`x = 300–688 mm` to `x = -100–288 mm`).
  - `16 × 364 × 93 mm` flanged back-stop (`z = 42–135 mm`) retains the onboard payload block as the floor plate slides out.
  - Dual `223 × 175 × 12 mm` front gate leaves (`z = 45–220 mm`) slide `200 mm` outward each, creating a `402 mm` clear front opening (`848 mm` open width) for direct ground/platform release.
- **Slew-Ring Turret & Two-Stage Telescoping Lift**:
  - `230 × 450 × 10 mm` turret plate (`z = 45–55 mm`) and `200 mm` diameter slew ring (`z = 55–70 mm`, rotation axis at `x = 110 mm`) allow `180°` rotation on the spot without moving the chassis.
  - Two-stage vertical mast: `40 × 80 × 2 mm` fixed aluminum column (`z = 70–660 mm`) + `40 × 60 mm` moving stage (`570 mm` long, `430 mm` travel) + `135 × 80 × 12 mm` carriage plate (`430 mm` travel on stage), delivering **`860 mm` total grip travel** (`z = 100` to `960 mm`).
  - Guided by one `MGN15C` linear rail per stage (`90 mm` block spacing), actuated by a `DJI M3508 + C620` motor with module-2 20-tooth rack-and-pinion on stage 1, `2:1` belt on the carriage, an `~80 N` constant-force spring counterbalance, and a bottom home limit switch.
- **Parallel-Jaw Recess Gripper**:
  - `500 × 42 × 50 mm` claw beam housing a single `MGN12` linear rail with belt-linked parallel jaws driven by one current-limited motor.
  - Inner jaw opening adjusts from `410 mm` (max open) down to `180 mm` (closed on spherical payload), `200 mm` (single block), and `350 mm` (earth block).
  - `200 × 150 × 15 mm` silicone/PU-faced pads with a `~230 mm` dia × `20 mm` deep spherical/cylindrical recess centered `30 mm` below pad center.
- **Dual Component Bays & Safety**: Two `250 × 85 × 118 mm` bays (`z = 72–190 mm`) house the battery pack and controller/PDB assemblies below `z = 190 mm` outside the `280 mm` dia lift well, paired with a chassis-mounted emergency stop (`estop.stl`).

---

## Dimensions & Pose Kinematics

All dimensions are in **mm**, referenced from origin at **rear face, centerline, floor (`z = 0`)**.

### Key Pose Table

| Pose | Grip `z` (mm) | Stage Travel (mm) | Carriage `z` (mm) | Jaw Inner (mm) | Mast Top (mm) | Max Overall Length (mm) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Start (Folded)** | 100 | 0 | 158 | 410 | 685 | 700 |
| **Upper Block Pick** | 100 | 0 | 158 | 200 | 685 | 1070 |
| **Single Base Block** | 175 | 38 | 233 | 350 | 723 | 1070 |
| **2-Block Stack (Joint)** | 350 | 125 | 408 | 350 | 810 | 1145 |
| **Elevated Pillar Pick (500 mm)** | 584 | 242 | 642 | 180 | 927 | 1070 |
| **High Reach Pose** | 905 | 403 | 963 | 180 | 1088 | 1070 |
| **Maximum Extension** | 960 | 430 | 1018 | 180 | 1115 | 1070 |

### Subassembly Envelope Summary

| Subassembly | Size `L × W × H` (mm) | Elevation `z` (mm) | Qty |
| :--- | :---: | :---: | :---: |
| Side Rail | `686 × 47 × 95` | `45 – 140` | 2 |
| Mecanum Wheel | `152 dia × 66` | `axle 76` | 4 |
| Component Bay | `250 × 85 × 118` | `72 – 190` | 2 |
| Turret Plate / Slew Ring | `230 × 450 × 10` / `200 dia × 15` | `45 – 70` | 1 + 1 |
| Floor Plate | `388 × 390 × 10` | `30 – 40` | 1 |
| Back-Stop | `16 × 364 × 93` | `42 – 135` | 1 |
| Front Gate Leaf | `12 × 223 × 175` | `45 – 220` | 2 |
| Claw Beam | `38 × 500 × 50` | `grip +95 to +145` | 1 |
| Gripper Finger | `120 × 15 × 55` | `grip +40 to +95` | 2 |
| Gripper Pad | `200 × 15 × 150` | `grip -75 to +75` | 2 |

---

## Operational Sequence

Based on the kinematic route simulation (`TR_match_route (1).mp4`):

1. **Start Zone Exit (`t = 0–3 s`)**: Robot exits the `700 × 700 mm` Start Zone using mecanum drive with constant heading.
2. **Approach & Turret Orientation (`t = 5–11 s`)**: Drives to the storage area while rotating the turret so jaws face the storage columns.
3. **Pick 1 & Deck Loading (`t = 13–23 s`)**: Grips one top block, pulls clear, rotates the turret `180°` on the spot, and sets the block onto the front floor plate.
4. **Pick 2 + 3 (`t = 25–33 s`)**: Turret swings back, robot strafes to the adjacent column, and grips a full 2-block stack (`3 blocks` total carried).
5. **Ramp Climb (`t = 35–41 s`)**: Aligns with and climbs the `3500 mm` long, `1000 mm` wide, `600 mm` rise (`9.7°`) ramp.
6. **Elevated Platform Drop-Off (`t = 43–61 s`)**: Enters the `1000 × 1000 mm` elevated platform, slides the front gate halves apart, retracts the floor plate rearward (`-400 mm`) to settle the front block onto the deck, swings the 2-block stack `180°` forward through the open deck, lowers and releases, then backs out cleanly.

---

## Control & Safety Interlocks

1. **Turret Rotation Height Interlocks**: Turret rotation is permitted only when grip height satisfies:
   - `z ≥ 280 mm` (unloaded)
   - `z ≥ 375 mm` (carrying 1 block)
   - `z ≥ 550 mm` (carrying a 2-block tower)
2. **Current-Limited Actuation**: Parallel jaws close on payloads under motor current limiting; lift motion halts immediately on current spike.
3. **Mass & Stability Target**: Total robot mass kept under `50 kg`; frame deflection and tipping margin verified at full lift extension.

---

## CAD Files & Assembly Inventory

| Part | Format | Category |
| :--- | :--- | :--- |
| `chassis.stl` | `.STL` | Frame |
| `floor_plate.stl` | `.STL` | Deck & Gate |
| `back_stop.stl` | `.STL` | Deck & Gate |
| `gate_left.stl` | `.STL` | Deck & Gate |
| `gate_right.stl` | `.STL` | Deck & Gate |
| `drive.stl` | `.STL` | Drivetrain |
| `wheels.stl` | `.STL` | Drivetrain |
| `turret_base.stl` | `.STL` | Turret & Lift |
| `turret_top.stl` | `.STL` | Turret & Lift |
| `mast.stl` | `.STL` | Turret & Lift |
| `carriage.stl` | `.STL` | Turret & Lift |
| `jaw_left.stl` | `.STL` | Gripper |
| `jaw_right.stl` | `.STL` | Gripper |
| `electronics.stl` | `.STL` | Electronics & Safety |
| `estop.stl` | `.STL` | Electronics & Safety |

> **Reference Documents**: Dimensional engineering drawings are available in [TR_revB_drawings.pdf](TR_revB_drawings.pdf) and the route kinematic simulation in [TR_match_route (1).mp4](TR_match_route%20(1).mp4).
