# Volante: DIY Racing Wheel and Pedals

This project is a low-cost steering wheel and pedal set for racing games. It works on a PC or a game console.

The gamepad PCB is the control unit of the device. You reuse it from a gamepad. The mechanical parts are made from recycled materials, for example PVC pipe, MDF scraps and scrap metal. You also print precise parts on a 3D printer.


**Demonstration:** [Watch the project video](https://www.youtube.com/shorts/A0mmSnaGuP8)

<img src="images/steering-wheel-demo.jpg" alt="The finished steering wheel and pedals during a game test" width="300">


---

## Table of Contents

1. [Project Goals](#project-goals)
2. [Repository Structure](#repository-structure)
3. [System Description](#system-description)
4. [Requirements](#requirements)
5. [Bill of Materials](#bill-of-materials)
6. [Parts List](#parts-list)
7. [Tools](#tools)
8. [Build Procedure](#build-procedure)
9. [Test and Calibration](#test-and-calibration)
10. [Maintenance](#maintenance)
11. [Contribution Rules](#contribution-rules)

---

## Project Goals

- Make a racing wheel and pedals that are strong, fast to respond and low in cost.
- Use a standard gamepad PCB. The PC or console then identifies the device as a normal gamepad. No special software is necessary.
- Do practical electronics work. You find the PCB contacts with a multimeter and you solder the parts.
- Do mechanical work. You make the base by hand and you add parts that are made with CAD and 3D printing.

## Repository Structure

```
volante/
├── images/                                       Photos of the project
├── Especificação de Requisitos.pdf               Requirements
├── TCW Lista de Materiais - Projeto Volante.pdf  Bill of materials and costs
└── Peças do volante/
    ├── Peças para impressão/                     Parts to print (.STL and .3MF)
    └── Peças para corte e montagem/              Parts to cut and assemble (.STL and .3MF)
```

Each part has two file formats:

- `.STL` is a general 3D format. Each slicer can open it.
- `.3MF` is a project format. It keeps the part orientation and print settings.

## System Description

| Subsystem | Function |
|-----------|----------|
| Steering wheel | A gear train transmits the wheel rotation to a WH148 potentiometer. The potentiometer sends a variable voltage. This voltage replaces the horizontal analog axis (X axis) of the gamepad. |
| Return spring | A spring system moves the wheel back to the center when the user releases it. |
| Pedals | The throttle pedal and the brake pedal each operate a separate potentiometer. Each potentiometer connects to an analog trigger of the gamepad (L2/R2 or LT/RT). |
| Buttons | You move the face buttons of the gamepad to push buttons on the center panel of the wheel. |
| Gamepad PCB | The PCB does the data communication and gets the power. The device is therefore plug and play. |

## Requirements

### Functional Requirements

| ID | Name | Description | Priority |
|----|------|-------------|----------|
| RF-01 | Direction control (X axis) | The wheel mechanism changes rotation into a variable electrical signal with a potentiometer. The signal must agree with the horizontal analog axis of the original board. | High |
| RF-02 | Linear actuation (throttle and brake) | Each pedal operates a separate analog potentiometer (linear or rotary). Each potentiometer connects to an original trigger (L2/R2 or LT/RT). | High |
| RF-03 | Button mapping | Remove the face buttons from the PCB, or intercept their signals. Extend them to push buttons on the center panel of the wheel. | Medium |
| RF-04 | Mechanical return to center | The wheel must have a spring system. The system moves the axis to the zero point (center) when the user stops the force. | High |
| RF-05 | Native plug and play | The PC or console must identify the device immediately as a standard gamepad. Use the original data port and power port of the PCB. | High |

### Non-Functional Requirements

| ID | Name | Description | Category |
|----|------|-------------|----------|
| RNF-01 | Sustainable material | Make the main chassis and the pedal base mainly from low-cost or recycled material (MDF sheet, PVC, scrap metal). | Environment and cost |
| RNF-02 | Structural strength | The pedal box must stay intact when the legs apply repeated impact force. It must not buckle, come apart or break at the joints. | Performance |
| RNF-03 | Electronic maintenance | Use screws to fasten the wheel housing. Then the internal circuit is easy to get to. The wire harness between the PCB and the actuators must be easy to examine for broken solder joints. | Maintenance |
| RNF-04 | Hybrid CAD integration | Do not make parts that need a precise fit by hand. Examples are the axis gears and the alignment supports. Model these parts in CAD and print them in 3D. | Quality |
| RNF-05 | Kinesthetic ergonomics | The pedal springs must give a progressive travel. The pedal force must be the same as the force of the pedals in a real car. The brake must feel heavier than the throttle. | Usability |

## Bill of Materials

The total paid is R$ 655,37. This amount includes taxes, fees and discounts.

| Item | Store | Qty | Product subtotal | Total paid |
|------|-------|-----|------------------|------------|
| Screw (see Note 1) | Nichele Materiais de Construção | 3 | R$ 40,89 | R$ 122,67 |
| Stainless steel 304 hex nuts | AliExpress (ScrewMax Supply Store) | 1 | R$ 11,29 | R$ 12,36 |
| WH148 potentiometers | AliExpress (Supplier of electronic c...) | 1 | R$ 22,69 | R$ 24,29 |
| Sport steering wheel | AliExpress (runsco Official Store) | 1 | R$ 129,48 | R$ 154,47 |
| Brass heat-set threaded inserts | AliExpress (XOPIP Official Store) | 1 | R$ 19,90 | R$ 19,91 |
| Wireless gamepad (donor) | AliExpress (Shop1105770840 Store) | 1 | R$ 44,68 | R$ 44,68 |
| M8 threaded rod with nuts and washers | Shopee | 1 | R$ 35,00 | R$ 35,00 |
| M12 threaded rod with nuts and washers | Shopee | 1 | R$ 32,00 | R$ 32,00 |
| Springs (different sizes) | Nichele Materiais de Construção | 13 | R$ 6,00 | R$ 78,00 |
| Light steel frame guide profile, 0.9 mm | Líder Materiais de Construção | 1 | R$ 63,00 | R$ 63,00 |
| Flexible wire, 20 AWG, 9 m | AliExpress (Beteno Connect Store) | 1 | R$ 68,99 | R$ 68,99 |
| **Total** | | **25** | | **R$ 655,37** |

**Note 1:** The original list gives two sizes for the screw: M8x300mm and M8x30mm. Compare the size with the 3D models before you buy.

**Note 2:** These items are not in the bill of materials. Get them separately: push buttons, MDF, PVC or scrap material for the chassis and pedal base, solder, housing screws and adhesive.

## Parts List

### Printed Parts

Folder: `Peças para impressão/`

| File | Purpose |
|------|---------|
| `ENG_EIXO_1_P_1` | Axis gear, stage 1 |
| `ENG_EIXO_3_P_1` | Axis gear, stage 3 |
| `ENG_POTENCIOMETRO` | Gear on the wheel potentiometer |
| `BASE_POTENCIOMETRO_VOLANTE` | Potentiometer base (wheel) |
| `BASE_SUPORTE_POTENCIOMETRO` | Potentiometer support base |
| `SUPORTE_VOLANTE` | Steering wheel support |
| `CAPA_INT_ROLAMENTO` | Inner cover of the bearing |
| `CAPA_EXT_ROLAMENTO` | Outer cover of the bearing |
| `SUPORTE_POTENCIOMETRO_PEDAL` | Potentiometer support (pedal) |

### Cut and Assemble Parts

Folder: `Peças para corte e montagem/`

Use these models as a reference for the dimensions and shapes. Make the parts from MDF, PVC, metal or steel frame profile.

| File | Purpose |
|------|---------|
| `PEDAL_ACELERADOR` | Throttle pedal |
| `PEDAL_FREIO` | Brake pedal |
| `BASE_PEDAL` | Pedal base |
| `EIXO_ROTACAO_PEDAL` | Pedal rotation axis |
| `ATIVADOR_POTENCIOMETRO_PEDAL` | Pedal potentiometer actuator |
| `SUPORTE_POTENCIOMETRO_VOLANTE` | Wheel potentiometer support |

## Tools

**Electronics**

- Soldering iron and solder
- Desoldering pump or desoldering braid
- Multimeter (continuity and voltage)
- Wire stripper
- Heat-shrink tube or tape

**Mechanical**

- Saw for MDF, PVC and metal
- Drill and drill bits
- File and sandpaper
- Wrenches for M8 and M12 hardware

**Fabrication**

- FDM 3D printer
- Slicer software

Use these print settings first: PETG or PLA+ material, 3 to 4 walls and 30% to 50% infill. For gears and load-bearing parts, use more walls and more infill. Change the settings to agree with your printer and material.

## Build Procedure

### Step 1: Examine the Gamepad

**WARNING:** Disconnect the batteries and the USB cable before you open the gamepad.

1. Open the donor gamepad.
2. Take photographs of the PCB before you make any change.
3. Set the multimeter to continuity mode.
4. Find the traces and pads for these items:
   - the potentiometer of the left stick X axis
   - the L2/R2 (or LT/RT) triggers
   - the face buttons
5. Identify the 3 pins of each potentiometer: VCC, signal and GND.
6. Write a label for each pin.
7. Connect the power. Make sure that the PC or console identifies the gamepad. Do this before you make any change to the PCB.

### Step 2: Print the 3D Parts

1. Open the `.3MF` files in the slicer. You can also slice the `.STL` files.
2. Print all the parts in the folder `Peças para impressão/`.
3. Let the parts cool.
4. Heat the brass inserts with the soldering iron. Push each insert into its hole in the printed part.

**CAUTION:** The soldering iron and the inserts become very hot. Do not touch them.

### Step 3: Build the Wheel Assembly

1. Make the wheel housing from reused material. Use screws to fasten the housing.
2. Install the bearings and their inner and outer covers.
3. Install the threaded rod in the bearings.
4. Install the steering wheel on the rod.
5. Install the gear train (`ENG_EIXO_*` and `ENG_POTENCIOMETRO`). When the wheel turns, the WH148 potentiometer must turn.
6. Install the return springs. The wheel must go back to the center when you release it.
7. Install the push buttons on the center panel.
8. Solder the push buttons to the button pads of the PCB.

### Step 4: Build the Pedal Assembly

1. Cut the base, the pedals, the rotation axis and the actuator. Use the models as a reference.
2. Install each pedal on its rotation axis.
3. Install the potentiometer support and the actuator. When the pedal moves, the potentiometer must turn.
4. Install a different spring on each pedal. The brake spring must be stiffer than the throttle spring.
5. Make the joints of the pedal box stronger.

### Step 5: Connect the Wires

1. Use the 20 AWG flexible wire for all connections.
2. Connect the WH148 potentiometers to the PCB:

   | Potentiometer | Connect to |
   |---------------|------------|
   | Wheel | Left stick X axis |
   | Throttle pedal | R2 or RT |
   | Brake pedal | L2 or LT |

3. Connect the push buttons to the PCB.
4. Attach the wire harness with strain relief.
5. Make sure that you can see all the solder joints.

## Test and Calibration

1. Connect the device to the PC or console.
2. Open the controller test of the operating system. On Windows, open "Set up USB game controllers". On Linux, use `jstest` or `evtest`.
3. Do these checks:
   - Turn the wheel through its full range. The X axis must change smoothly and without jumps.
   - Release the wheel. It must go back to the center.
   - Push each pedal fully. Each pedal must give its full range, separate from the other.
   - Push each button. Each button must give a signal.
4. Calibrate the device in the operating system or in the game settings.
5. If the direction of an axis is wrong, swap the two outer pins of that potentiometer.
6. Play a long session. Look for loose parts, gear slip and damaged wires.

## Maintenance

- Remove the housing screws to get to the PCB and the wire harness.
- Solder again each broken joint. Examine the wires near moving parts first.
- Tighten the threaded rods and nuts at regular intervals.
- Replace each spring that loses its tension.

## Contribution Rules

1. Make a new branch for each change.
2. Add new CAD parts in both `.STL` and `.3MF` formats. Use `UPPER_SNAKE_CASE` for the file names.
3. Update the Bill of Materials and the Parts List in this README when a part changes.
4. Open a pull request. Describe the change and the test that you did.
