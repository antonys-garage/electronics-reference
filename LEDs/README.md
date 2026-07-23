# 3528 SMD LED Resistor Selection Guide (5V Supply)

A practical guide for selecting the correct resistor for **3528 SMD LEDs** powered from a **5V DC supply**.

---

## Table of Contents

- Overview
- Typical LED Specifications
- Resistor Calculation
- Recommended Resistor Values
- LED Color Comparison
- Resistor Recommendations
- Through-Hole vs SMD Resistors
- SMD Resistor Package Sizes
- Wiring Diagram
- Frequently Asked Questions
- Final Recommendation

---

# Overview

A **3528 SMD LED** must always be connected with a **series resistor** when powered from a **5V supply**.

The resistor limits the current through the LED and protects it from permanent damage.

---

# Typical White 3528 LED Specifications

| Parameter | Typical Value |
|-----------|---------------|
| LED Package | 3528 SMD |
| Forward Voltage (Vf) | 3.0V – 3.2V |
| Maximum Current | 20mA |
| Supply Voltage | 5V DC |

---

# Resistor Calculation

Use Ohm's Law:

```
R = (Vs - Vf) / I
```

Where

- **Vs** = Supply Voltage
- **Vf** = LED Forward Voltage
- **I** = LED Current

### Example

Supply Voltage

```
5V
```

Forward Voltage

```
3.2V
```

Desired Current

```
20mA = 0.02A
```

Calculation

```
R = (5 - 3.2) / 0.02

R = 90Ω
```

Nearest Standard Value

```
100Ω
```

---

# Recommended Resistor Values

| Resistor | Approx. Current | Brightness | Recommendation |
|----------|----------------:|-----------|----------------|
| 100Ω | 18–20mA | ⭐⭐⭐⭐⭐ | Maximum brightness |
| 150Ω | 12–14mA | ⭐⭐⭐⭐☆ | **Recommended** |
| 220Ω | 8–10mA | ⭐⭐⭐☆☆ | Lower brightness & lower power |

---

# LED Color Comparison (Using 150Ω)

| LED Color | Typical Forward Voltage | Approx. Current | Suitable |
|-----------|-----------------------:|----------------:|:--------:|
| 🔴 Red | 1.8–2.2V | 18–21mA | ✅ |
| 🟡 Yellow | 2.0–2.2V | 18–20mA | ✅ |
| 🟢 Green (Standard) | 2.0–2.4V | 17–20mA | ✅ |
| 🟢 Green (Pure/InGaN) | 3.0–3.2V | 12–14mA | ✅ |
| 🔵 Blue | 3.0–3.2V | 12–14mA | ✅ |
| ⚪ White | 3.0–3.2V | 12–14mA | ✅ |

---

# Which Resistor Should You Use?

## 100Ω

✔ Maximum brightness

✔ Close to LED rated current

✔ Best when brightness is the priority

---

## 150Ω ⭐ Recommended

✔ Excellent brightness

✔ Lower temperature

✔ Better LED lifetime

✔ Lower power consumption

✔ Safe for every standard 3528 LED color

---

## 220Ω

✔ Lower brightness

✔ Lower power consumption

✔ Longer LED life

✔ Ideal for indicator LEDs

---

# Power Rating

For a **150Ω resistor**

Approximate Current

```
12mA
```

Power Dissipation

```
≈22mW
```

Your resistor

```
0805

1/8 Watt (125mW)

5% Tolerance
```

is well within the safe operating range.

---

# Can I Use a Normal (Through-Hole) Resistor?

Yes.

A normal through-hole resistor works exactly the same as an SMD resistor.

Advantages

- Easy to solder
- Great for breadboards
- Ideal for prototyping
- Electrically identical to SMD resistors

Recommended

```
¼ Watt
```

---

# SMD Resistor Package Sizes

| Package | Size (mm) | Typical Power |
|----------|----------:|--------------:|
| 0603 | 1.6 × 0.8 | 0.1W |
| 0805 | 2.0 × 1.25 | 0.125W |
| 1206 | 3.2 × 1.6 | 0.25W |
| 2512 | 6.3 × 3.2 | 1W |

For a 3528 LED

**0805** is the ideal package.

2512 resistors are much larger than required.

---

# Wiring Diagram

```
+5V
 │
 │
[150Ω]
 │
 │
|>| 3528 LED
 │
 │
GND
```

---

# Frequently Asked Questions

## Can I use a 150Ω resistor?

**Yes.**

Recommended for:

- Red
- Yellow
- Green
- Blue
- White

3528 LEDs powered from 5V.

---

## Can I use a 220Ω resistor?

Yes.

The LED will be slightly dimmer but consume less power and have a longer lifespan.

---

## Can I use one resistor for multiple LEDs?

No.

Each LED should have **its own series resistor** when connected in parallel.

---

## Is 0805 1/8W enough?

Yes.

A 150Ω resistor dissipates only about **22mW**, which is far below the **125mW** rating of an 0805 1/8W resistor.

---

# Final Recommendation

For a **5V-powered 3528 SMD LED**, the best all-purpose resistor is:

| Component | Recommendation |
|-----------|----------------|
| Resistor Value | **150Ω** |
| Package | **0805** |
| Power Rating | **1/8W** |
| Tolerance | **5%** |
| Supply Voltage | **5V DC** |

## Why 150Ω?

- Safe for all standard LED colors
- Good brightness
- Lower heat
- Longer LED lifespan
- Easy to standardize across projects

---

## Summary

| LED Color | Recommended Resistor |
|-----------|---------------------|
| 🔴 Red | 150Ω |
| 🟡 Yellow | 150Ω |
| 🟢 Green | 150Ω |
| 🔵 Blue | 150Ω |
| ⚪ White | 150Ω |

> **Recommended Universal Choice:**  
> **150Ω (0805, 1/8W, 5%)** is an excellent resistor value for standard **3528 SMD LEDs** powered from a **5V supply**.
