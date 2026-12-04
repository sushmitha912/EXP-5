# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Sushmitha S| **Reg. No.:** | 26018220|
|---|---|---|---|
| **Date:** |04-12-2026 | **Batch / Section:** |26ODJ153 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1599" height="899" alt="WhatsApp Image 2026-12-04 at 10 22 28 PM" src="https://github.com/user-attachments/assets/c05d9caa-27d6-40e4-ba5b-56973d049340" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1599" height="899" alt="WhatsApp Image 2026-12-04 at 10 20 10 PM" src="https://github.com/user-attachments/assets/f4c2840e-8f60-4f18-8af6-db58b90f8e23" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1600" height="993" alt="WhatsApp Image 2026-12-04 at 8 45 18 PM" src="https://github.com/user-attachments/assets/0920d92f-c0cd-465c-871c-4e26587526f4" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1600" height="950" alt="WhatsApp Image 2026-12-04 at 8 48 00 PM" src="https://github.com/user-attachments/assets/ac537025-ed47-4308-a45d-fbafae248ebc" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 10kΩ, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 10| 6.20 |
| 2 | 12| 6.21|
| 3 | 14| 6.22 |
| 4 | 16| 6.23|
| 5 | 18| 6.24 |
| 6 | 20| 6.24 |
| 7 | 22| 6.24 |
| 8 | 24| 6.25 |

### B. Load regulation (Vin = 12 V, constant; VNL = 6.21V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |10,000 |6.21 |
| 2 |8,000 |6.21 |
| 3 |6,000 |6.21 |
| 4 |5,000 |6.21 |
| 5 |4,000 |6.21 |
| 6 |3,000 |6.20 |
| 7 |2,000 |6.20 |
| 8 |1,000 |6.00 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1599" height="728" alt="WhatsApp Image 2026-12-04 at 10 25 20 PM" src="https://github.com/user-attachments/assets/2900d971-0085-48a1-8a47-7979177c0d72" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1600" height="581" alt="WhatsApp Image 2026-12-04 at 10 25 56 PM" src="https://github.com/user-attachments/assets/e4c17970-74da-4c9c-b39f-c13a8924f840" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
