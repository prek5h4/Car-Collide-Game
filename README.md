# Car-Collide Game

This repository contains the **Verilog implementation of the Rival Car module** for a VGA-based racing game.
It corresponds to **Part 3 of Lab Assignment 8** for **COL215: Digital Logic & System Design**, Department of Computer Science & Engineering, IIT Delhi.

The project implements pseudo-random rival car spawning using an LFSR, sprite rendering through ROM, collision detection logic, VGA timing control, and complete validation on the **Basys3 FPGA board**.

---

## Repository Structure

```
vga-rival-car
┣ VGA_driver.v
┣ Horiz_counter.v
┣ Vert_counter.v
┣ Display_sprite-2.v
┣ bg_motion.v
┣ rival_car_fsm.v
┣ car_fsm-2.v
┣ random.v
┣ debouncer.v
┣ tb_8.v
┣ tb_rival.v
┣ basys3-4.xdc
┣ Lab_Report_8_3.pdf
┗ rom/
    ┣ rival_car_rom.v
    ┣ main_car_rom.v
    ┗ bg_rom.v
```

---

## Assignment Objective

The objective of Lab 8 (Part 3) was to design and integrate a **Rival Car subsystem** into an existing VGA racing game. The system requirements included:

* Designing an **8-bit pseudo-random number generator (LFSR)** for spawn position generation
* Implementing a **single-port ROM (`rival_car_rom`)** to store the rival car sprite
* Generating:

  * `rival_x` within the range **44 to 104 pixels**
  * `rival_y` fixed near the top of the screen
* Creating a **frame-synchronized movement mechanism** for smooth downward motion
* Implementing **collision detection** between the main car and rival car
* Enabling automatic **respawn** after collision or when the rival car exits the screen
* Performing full **simulation and FPGA hardware validation**

---

## Key Features

### 1. VGA Display Pipeline

The VGA pipeline includes:

* Horizontal pixel counter
* Vertical line counter
* HS (Horizontal Sync) and VS (Vertical Sync) signal generation
* Pixel enable logic
* Sprite compositing
* Final 12-bit RGB output generation

---

### 2. Pseudo-Random Generator (LFSR)

* 8-bit maximal-length LFSR

* Feedback polynomial:

  ```
  new_bit = q[7] ^ q[5] ^ q[4] ^ q[3]
  ```

* Produces randomized horizontal spawn positions

* Initial seed derived from Kerberos IDs

---

### 3. Rival Car FSM

The finite state machine manages:

* Car spawning
* Vertical movement
* Collision handling
* Respawn logic
* Synchronization with main car position signals

---

### 4. Collision Detection

Collision is implemented using bounding box overlap logic.
Waveform simulations confirm correct detection and respawn behavior.

---

### 5. Testbenches

Two testbenches are included:

| File         | Purpose                               |
| ------------ | ------------------------------------- |
| `tb_8.v`     | Simulates collision and respawn logic |
| `tb_rival.v` | Verifies LFSR-based random spawning   |

---

## Running the Testbenches

Using **Icarus Verilog**:

### Testbench 1 – Collision Simulation

```sh
iverilog -o tb_8 tb_8.v VGA_driver.v Display_sprite-2.v rival_car_fsm.v random.v ...
vvp tb_8
```

---

### Testbench 2 – Random Spawn Verification

```sh
iverilog -o tb_rival tb_rival.v random.v rival_car_fsm.v
vvp tb_rival
```

> Include ROM and counter modules during compilation depending on your simulation configuration.

---

## FPGA Deployment (Basys3)

1. Open **Vivado** and create a new project
2. Add:

   * All Verilog source files
   * `basys3-4.xdc` constraint file
3. Run:

   * Synthesis
   * Implementation
   * Bitstream generation
4. Program the board using Vivado Hardware Manager

---

### VGA Pin Mapping

* `vgaRGB[11:0]` → Pins G19 to J18
* `HS` → P19
* `VS` → R19
* `clk` → W5

---

## Simulation & Hardware Results

The lab report includes:

* Collision detection waveforms
* LFSR random output waveforms
* Respawn timing validation
* VGA output images confirming correct sprite rendering

All observed behavior aligns with the specified design requirements.

---

## Conclusion

The Rival Car subsystem was successfully integrated into the VGA racing game. The final implementation demonstrates:

* Reliable pseudo-random spawning
* Smooth frame-based movement
* Accurate collision detection
* Correct VGA rendering
* Successful FPGA deployment on Basys3

The system meets all functional and hardware verification objectives for Lab 8 Part 3.
