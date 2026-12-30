<h1 align="center">Robotic Hand</h1>

<p align="center">
  <img src="docs/design/RoboticHand.png" width="650">
</p>

<p align="center">
  Robotic hand developed as a school project using ESP32, C++, servo motors and 3D-printed components.
</p>

---

## About the Project

This is a **school project** developed for the **Embedded Systems** subject at **ETEC da Zona Leste (ETEC ZL)**.

The project consists of developing a functional **robotic hand** controlled by an ESP32 and physical buttons. The hand combines **embedded programming, electronics, mechanical design, 3D printing and assembly** into a single practical project.

The project was collaboratively developed by the members of **CHEB-Labs**, a group of students from ETEC ZL, as an opportunity to apply concepts learned throughout the technical course in **Systems Development**.

---

## Objectives

The main objectives of the project are:

* Develop a functional robotic hand using ESP32.
* Control the hand's movements through physical buttons.
* Apply C++ programming to an embedded system.
* Integrate electronic and mechanical components.
* Design and manufacture the physical structure of the hand.
* Apply 3D printing techniques to manufacture mechanical components.
* Explore the integration between software and hardware.
* Develop teamwork and project organization skills.
* Document the development process and technical decisions.

---

## Project Status

**Status:** In Development

The project is being developed progressively, from the mechanical design and 3D printing to the electronic assembly, programming and testing.

* [x] Project planning
* [x] 3D modeling
* [x] 3D printing
* [x] Mechanical assembly
* [x] Electronic assembly
* [x] ESP32 programming
* [x] Movement testing
* [x] Final adjustments
* [ ] Final documentation
* [x] Final demonstration

---

## How It Works

The robotic hand receives commands through **physical buttons** connected to the ESP32.

The Arduino processes these inputs using a program developed in C++ and controls the servo motors responsible for the hand's movements.

The system can be divided into three main layers:

<div align="center">

<pre>
┌─────────────────┐
│     Buttons     │
│    User Input   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│      ESP32      │
│  C++ Processing │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Servo Motors   │
│ Movement Control│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Robotic Hand   │
│    Movement     │
└─────────────────┘
</pre>

</div>

---

## System Architecture

The general architecture of the project is represented below:


<div align="center">
<pre>
┌──────────────┐
│   BUTTONS    │
│  User Input  │
└──────┬───────┘
      │
     ▼
┌──────────────┐
│    ESP32     │
│     C++      │
└──────┬───────┘
       │
  ┌────┼────┐
  │    │    │
  ▼    ▼    ▼
┌────┐ ┌────┐ ┌────┐
│ S1 │ │ S2 │ │ S3 │
└─┬──┘ └─┬──┘ └─┬──┘
  │      │      │
  └──────┼──────┘
         ▼
┌──────────────┐
│ ROBOTIC HAND │
└──────────────┘
</pre>
</div>

The final architecture may be updated as the electronic assembly and control system are completed.

---

## Technologies

| Technology          | Purpose                                          |
| ------------------- | ------------------------------------------------ |
| **ESP32**           | Microcontroller platform and hardware control    |
| **C++**             | Embedded programming and movement logic          |
| **Arduino IDE**     | Development and programming environment          |
| **Blender Software**    | 3D modeling and mechanical design            |
| **FDM 3D Printing** | Manufacturing of structural components           |
| **Git & GitHub**    | Version control, collaboration and documentation |

---

## Hardware

The project uses a combination of electronic and mechanical components, including:

* ESP32 board
* Servo motors
* Push buttons
* Connecting wires
* Power supply
* 3D-printed structural components
* Mechanical supports and joints

The complete list of components and their technical specifications will be documented as the project progresses.

---

## 3D Design & Manufacturing

The mechanical structure of the robotic hand was designed and manufactured by the team using **3D modeling and FDM 3D printing**.

The development process involved conceptual design, dimensional adjustments, 3D modeling, virtual assembly and manufacturing of the components.

### Mechanical Design

Before manufacturing the components, the mechanical structure was planned to define dimensions, mounting points and the positioning of the different parts.

<p align="center">
  <img src="docs/design/mechanical-design.jpeg" width="700">
</p>

The design includes the main base, secondary base and top support, which were developed to accommodate the mechanical and electronic components of the project.

### 3D Modeling

The components were modeled in 3D before manufacturing, allowing the team to evaluate dimensions, positioning and assembly.

<p align="center">
  <img src="docs/design/Modeling.jpeg" width="700">
</p>

The model was progressively developed to integrate the robotic hand, support structure and controller into a single assembly.

### 3D Assembly Preview

The virtual assembly was used to verify the positioning and interaction between the mechanical components before physical assembly.

<p align="center">
  <img src="docs/design/3d-assemblyGif.gif" width="700">
</p>

### 3D Printing

After the modeling and validation stages, the components were manufactured using **FDM 3D printing**.

<p align="center">
  <img src="docs/printing/Video Printing.gif" width="700">
</p>

The printable files are organized in the `3d-models/` directory.

| Component | Material |     X     |     Y      |     Z     |
| --------- | -------- | --------  | ---------  | --------- |
| Hand      | PLA      | 320.2mm   | 133.5mm    | 119.1mm   |
| Main Base | PLA      | 231.2mm   | 195.8mm    | 80mm      |
| Secondary Base       | PLA       | 231.2mm    | 195.8mm   | 61mm  |
| Top Base  | PLA      | 105.7mm   | 187.8mm    | 46.8mm    |
| Cover     | PLA      | 88.3mm    | 112mm      | 9.91mm    |
| Glauntlet | PLA      | 14.5mm    | 24.9mm     | 4.54mm    |

The manufacturing parameters will be updated as the printing process is finalized.

---

## Development

The project is being developed through several stages, allowing the team to document its progress from the initial design to the final working prototype.

### Mechanical Assembly

After the 3D-printed components were manufactured, the next stage is the mechanical assembly of the robotic hand and its support structure.

<p align="center">
  <img src="docs/assembly/ArduinoHandTest.gif" width="700">
</p>

Additional photos will be added as the physical assembly progresses.

### Electronic Assembly

The electronic components will be connected to the Arduino and integrated with the mechanical structure.

<p align="center">
  <img src="docs/assembly/ElectronicAssembly.jpeg" width="700">
</p>

The circuit diagram and wiring details will be documented in the `docs/schematics/` directory.

### Final Result

<p align="center">
  <img src="docs/images/final/robotic-hand.jpg" width="700">
</p>

The final result will be documented after the mechanical and electronic assembly is completed.

---

## Mechanical Adjustments

During the physical assembly and movement testing of the robotic hand, some mechanical issues were identified. To address these issues, two new 3D models were designed and printed, improving the stability and reliability of the mechanical structure.

### Finger Return Stops

During movement tests, the fingers could move too far backward when returning to their initial positions due to the elastic bands, causing them to hang backward.

To solve this issue, **four small finger return stops** were designed and 3D-printed, with one component installed on each finger, excluding the thumb. These components act as mechanical stops, limiting the backward movement of the fingers and keeping them in their intended resting positions.

The solution effectively prevented excessive backward movement and improved the consistency of the finger return mechanism.

<p align="center">
  <img src="3d-models/gauntlet/Gauntlet.jpeg" width="700">
</p>

### Top Base Stabilization Cover

Another issue identified during assembly was the instability of the robotic hand when positioned on the top base of the case. The hand's support structure was slightly loose, resulting in unwanted movement.

To address this issue, the available space beneath the top base was measured and used to design a custom 3D-printed cover. The new component fits into this space, helping secure the top base and reducing unwanted movement.

This adjustment improved the stability of the assembly and provided a firmer fit between the components.

<p align="center">
  <img src="3d-models/cover/Cover.jpeg" width="700">
</p>

### Results

Both adjustments were designed and manufactured based on issues identified during physical testing. The new components resolved the observed problems, improving finger positioning and the stability of the robotic hand's support structure.

---
## Software

The robotic hand is programmed in **C++ using the Arduino IDE**.

The software is responsible for:

* Reading button inputs.
* Processing user commands.
* Controlling the servo motors.
* Managing the interaction between the inputs and hardware.
* Defining the programmed movements of the robotic hand.

The source code will be available in the `src/` directory.

---

## Demonstration

A demonstration of the completed robotic hand will be added after the mechanical and electronic assembly is finished.

The demonstration will show the hand responding to user input and performing its programmed movements.

<p align="center">
  <img src="docs/images/final/demonstration.gif" width="700">
</p>

---

## Documentation

The complete technical documentation of the project will cover:

* Project planning
* Hardware and components
* Circuit and connections
* Mechanical structure
* 3D modeling
* 3D printing
* Software architecture
* Programming logic
* Mechanical assembly
* Development challenges
* Testing and results
* Individual contributions
* Possible improvements

The complete documentation will be available in the `docs/` directory.

---

## Future Improvements

Possible improvements for future versions of the project include:

* Improve movement precision.
* Optimize the control system.
* Improve the mechanical structure.
* Add new control methods.
* Improve the electrical design.
* Develop more complex movement patterns.
* Increase the overall reliability of the system.
* Add additional sensors.
* Explore alternative methods of controlling the robotic hand.

---

## Repository Structure

```text
Robotic-Hand/
│
├── README.md
│
├── src/
│   └── robotic_hand.ino
|
├── .github/
|    ├── contributor-mural.yml
|    └── workflows/
|        ├── update-contributors.yml
|        └── deploy-pages.yml
|
├── 3d-models/
|   ├── assembly/
│   ├── base/
│   ├── cover/
│   ├── fingers/
│   ├── forearm/
|   ├── gauntlet/
│   └── palm/
│
├── docs/
|   ├── assembly/
|   ├── design/
│   ├── final/
|   └── printing/
|
├── schematics/
│         └── circuit.png
│
├── website/
|   ├── index.html
|   ├── _css/
|   ├── _img/
|   └── _js/
|
|
├── CONTRIBUTOR_MURAL.SVG
|
├── README.md
|
└── LICENSE
```

---

## Academic Context

This project was developed as part of the **Embedded Systems** subject at **ETEC da Zona Leste**, providing the team with practical experience in the integration of:

**Programming + Electronics + Mechanical Design + 3D Printing**

The project aims not only to produce a functional robotic hand, but also to demonstrate the practical application of concepts studied throughout the technical course.

---

## Team

Project collaboratively developed by the members of **CHEB-Labs**, a group of students from **ETEC da Zona Leste (ETEC ZL)**.

![](./CONTRIBUTOR_MURAL.svg)

The contributions listed above may be updated as the project progresses.

---

## License

This project is licensed under the MIT License.

You are free to study, test, modify, and replicate this project in your own repository, provided that the original copyright notice and license are preserved.

Contributions and modifications are welcome, but the original repository remains maintained by its respective authors.

See the [LICENSE](LICENSE) file for more information.

Developed for educational purposes by CHEB-Labs.
