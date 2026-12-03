## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | YuvanKarthikeyan S | **Reg. No.:** | 26012350 |
|---|---|---|---|
| **Date:** |3/12/2026 | **Batch / Section:** | 19EE305-260DJ102|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

![WhatsApp Image 2025-10-21 at 14 15 27_15e77a2c](https://github.com/user-attachments/assets/8cc9c826-7ec1-4a9a-a896-f68d22568c31)
### B. KCL circuit diagram
![WhatsApp Image 2025-10-21 at 14 15 28_cb132f1a](https://github.com/user-attachments/assets/56f732da-feaf-43cd-84c7-c20a7226e81f)

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1050" height="600" alt="kvl" src="https://github.com/user-attachments/assets/4b099d43-abc5-41a9-a35a-2b2b5bfac33a" />




### B. KCL simulation

<img width="1015" height="600" alt="kcl" src="https://github.com/user-attachments/assets/a8dca9a6-90b0-4687-bdb4-c679f0a5bfe4" />




## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.67 |  27.78| 55.56|100 |
| Practical |100 |16.68 |27.80 |55.60 |100.08 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100 |1.58 |1.05 |0.53 |- |1.58 |
| Practical | 100 |1.58 |1.05 |0.53 |- |1.58 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

a.   KVL:
 
![WhatsApp Image 2025-10-21 at 14 16 50_8ba1a909](https://github.com/user-attachments/assets/e1e41038-9ada-4f73-a756-afd2d0a9c913)
![WhatsApp Image 2025-10-21 at 14 16 50_c7d0fc78](https://github.com/user-attachments/assets/2ec2c4c7-b128-4510-8efe-fc948a91cb5a)



### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

![WhatsApp Image 2025-10-21 at 14 17 44_169cd04c](https://github.com/user-attachments/assets/48c15f9e-94c6-4c87-993f-58f6e316c317)
![WhatsApp Image 2025-10-21 at 14 17 44_3fa1d2cb](https://github.com/user-attachments/assets/7fdd1b02-7270-4ff9-bde5-6b7b80a28efe)
## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
