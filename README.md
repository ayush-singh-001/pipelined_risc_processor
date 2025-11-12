# Pipelined Processor Hazard Handling Demo

This project demonstrates pipeline hazard handling components for a simple processor in **Logisim Evolution v4.0.0**.

---

## Main Circuit Overview

![Main Circuit Overview](main.png)

The above diagram (`main.png`) shows the organization of the three hazard handling units in the main circuit.

---

## Components

- **Forwarding Unit** – Detects data hazards and generates signals to forward data between pipeline stages.
- **Hazard Detection Unit** – Detects load-use hazards and issues a stall signal to freeze pipeline stages.
- **Branch Control Unit** – Detects and resolves control hazards by generating flush and PC source signals when a branch is taken.

---

## Usage & Testing

- Open `main.circ` in Logisim Evolution v4.0.0.
- Change input values using poke tool or value pins to see how hazard handling works:
    - Try setting forwarding and stalling scenarios using example Rs/Rd values.
    - Test branch cases using the Branch Control Unit pins.

---

## Submission

- **main.circ**: The Logisim circuit design file.
- **main.png**: Screenshot of the main circuit (see above).
- This `README.md`: Project summary and instructions.

---

For any questions, see Logisim Evolution documentation or the hazard detection assignment sheet.
