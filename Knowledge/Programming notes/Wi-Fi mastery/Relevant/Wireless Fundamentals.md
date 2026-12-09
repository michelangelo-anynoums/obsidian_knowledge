![[Pasted image 20260721130032.png|697]]

# 📡 Wireless Fundamentals — Day 8: RF Fundamentals

> [!important] 🔗 Related Notes
> 
> - [[Wave Basics]]
> - [[Modulation]]

---

## 🌊 1. Radio Waves

**Radio waves** are electromagnetic waves used to transmit information wirelessly.

- Travel through air and space.
- Carry energy and information.
- Used in Wi-Fi, Bluetooth, mobile networks and radio.

**Examples:**

`Wi-Fi` · `Bluetooth` · `AM/FM` · `4G/5G` · `Satellite`

### 📐 Wavelength Formula

$$\lambda = \frac{c}{f}$$

Where:

- `λ` = Wavelength (m).
- `c` = Speed of light (≈ 3 × 10⁸ m/s).
- `f` = Frequency (Hz).

### 📡 Antenna Length

For common resonant antenna designs:

| Antenna               | Approximate length |
| --------------------- | ------------------ |
| Half-wave dipole      | $$L≈λ/2$$          |
| Quarter-wave monopole | $$L≈λ/4$$          |

💡 **Remember:**

```
HIGHER FREQUENCY → SHORTER WAVELENGTH
LOWER FREQUENCY  → LONGER WAVELENGTH
```

![[Pasted image 20260720135916.png|528]]

![[Pasted image 20261209135426.png|526]]

---

## ⏱️ 2. Frequency (f)

**Frequency** is the number of complete wave cycles per second.

- Unit: Hertz (`Hz`).
- Higher frequency → Faster repetition.
- Lower frequency → Slower repetition.

**Example: Wi-Fi**

```
2.4 GHz = 2.4 billion cycles/second
5 GHz   = 5 billion cycles/second
```

![[Pasted image 20260720140249.png|472]]

---

## 📏 3. Wavelength (λ)

**Wavelength** is the physical distance between two identical points on a wave.

**Example:** Crest → Crest.

- Unit: Metres (`m`).
- Higher frequency → Shorter wavelength.
- Lower frequency → Longer wavelength.

$$λ=cf$$

![[Pasted image 20260720140341.png|377]]

> [!tip] 🧠 Easy to Remember **Frequency = How fast?**
> 
> **Wavelength = How long?**

---

## 📻 4. RF Spectrum

The **Radio Frequency (RF) spectrum** is the range of electromagnetic frequencies used for radio communication.

Different frequency bands support different technologies.

**Examples:**

- 📻 AM/FM radio.
- 📺 Television.
- 📶 Wi-Fi.
- 📱 Cellular networks.
- 🛰️ Satellite communication.

### ⚡ AC vs DC

|AC|DC|
|---|---|
|Alternating Current|Direct Current|
|Changes direction periodically|Flows in one direction|
|Power grids and homes|Batteries and electronics|

> [!info] Important Distinction AC and DC describe electrical current, not RF frequency bands.
> 
> RF signals are typically alternating electromagnetic signals.

**Key idea:**

```
FREQUENCY → How fast a wave repeats
WAVELENGTH → Physical size of the wave
```

---

## 📡 5. Antennas

An **antenna** is a device that converts electrical signals into electromagnetic waves and vice versa.

- 📤 **Transmitting:** Electrical signal → Radio waves.
- 📥 **Receiving:** Radio waves → Electrical signal.

**Without antennas:** Wireless communication would not work.

![[cf44513a84e8701588025fa5e49e32c8.gif|463]]

> [!abstract] 🎥 How Does an Antenna Work? [Watch explanation – YouTube](https://youtu.be/ZaXm6wau-jc)

> [!abstract] 📡 Different Types of Antennas [Watch explanation – YouTube](https://www.youtube.com/watch?v=cGloedjeltI)

![[Pasted image 20260721125548.png]]

![[Pasted image 20260721125927.png|570]]

![[Pasted image 20260721125954.png|558]]

---

## 🔧 6. Types of Antennas

### ① Dipole Antenna

![[Pasted image 20260721125954.png|325]]

A simple antenna consisting of **two conductive arms**.

- **Shape:** Two straight arms.
- **Feature:** Common half-wave design.
- **Use:** Radio and TV communication.

💡 **Easy idea:** Two metal arms working together.

### ② Monopole Antenna

![[Pasted image 20260721125927.png|437]]

An antenna with **one conductive element** above a ground plane.

- **Shape:** One vertical rod.
- **Feature:** Often a quarter-wave design.
- **Use:** Car radios and wireless devices.

💡 **Easy idea:** Like half a dipole, with the ground plane acting as the other half.

### ③ Loop Antenna

![[Pasted image 20260913061116.png|370]]

An antenna made from a conductor forming a **closed loop**.

- **Shape:** Circular, square or rectangular.
- **Feature:** Compact design.
- **Use:** AM radio, RFID and direction finding.

💡 **Easy idea:** A wire bent into a closed shape.

### ④ Yagi-Uda Antenna

![[Pasted image 20260721130807.png|361]]

An antenna with several conductive elements mounted along a support.

- **Shape:** Multiple metal rods on a boom.
- **Feature:** Highly directional.
- **Use:** Television and amateur radio.

💡 **Easy idea:** Concentrates radio reception and transmission in a particular direction.

### ⑤ Parabolic / Dish Antenna

![[Pasted image 20260913061353.png|370]]

Uses a curved reflector to focus radio waves towards a small antenna called the **feed**.

- **Shape:** Bowl-shaped reflector.
- **Feature:** Highly directional.
- **Use:** Satellite TV, radar and satellite communication.

💡 **Easy idea:** Like a magnifying glass, but for radio waves.

---

## 📊 7. Antenna Comparison

|Type|Shape|Main Feature|Example|
|---|---|---|---|
|Dipole|Two arms|Simple design|TV / Radio|
|Monopole|One rod|Compact|Car radio|
|Loop|Closed loop|Compact|AM radio|
|Yagi-Uda|Multiple rods|Directional|Rooftop TV|
|Parabolic|Curved dish|Highly directional|Satellite TV|

> [!tip] 🧠 Remember
> 
> - **Dipole** = Two arms.
> - **Monopole** = One rod.
> - **Loop** = Closed conductor.
> - **Yagi** = Multiple elements.
> - **Dish** = Curved reflector.

---

## 👨‍🔬 8. Heinrich Hertz (1857–1894)

![[Pasted image 20260720140647.png|222]]

**Heinrich Hertz** was a German physicist who experimentally demonstrated the existence of electromagnetic waves.

- In the 1880s, he generated and detected electromagnetic waves.
- Confirmed Maxwell's electromagnetic theory.
- The unit of frequency, **Hertz (Hz)**, was named after him.

### Important Formula

```
1 Hz = 1 cycle per second
```

![[300px-Electromagnetic_induction_-_solenoid_to_loop_-_animation 1.gif|313]]

![[Pasted image 20260720141739.png|252]]

> [!abstract] 🎥 Further Learning
> 
> - [Video 1 – Heinrich Hertz](https://youtu.be/FWCN_uI5ygY)
> - [Video 2 – Heinrich Hertz](https://youtu.be/9gDFll6Ge7g)

**Key idea:** Hertz demonstrated that electromagnetic waves can travel through space.

---

## 🧑‍🔬 9. James Clerk Maxwell (1831–1879)

![[Pasted image 20260721130336.png|194]]

**James Clerk Maxwell** was a Scottish physicist who unified electricity, magnetism and light into the theory of **electromagnetism**.

### Main Achievement: Maxwell's Equations

Four fundamental equations describing how electric and magnetic fields behave and interact.

- ⚡ Electric fields.
- 🧲 Magnetic fields.
- 🌊 Electromagnetic waves.
- 💡 Light as electromagnetic radiation.

**Key idea:** Maxwell theoretically predicted electromagnetic waves. Hertz later demonstrated them experimentally.

---

> [!abstract] 🧠 10. Key Takeaways
> 
> - 📡 **Radio waves** = Electromagnetic waves used for wireless communication.
> - ⏱️ **Frequency** = Number of cycles per second.
> - 📏 **Wavelength** = Distance between identical points on a wave.
> - 📐 **Wavelength formula** = ( \lambda = c/f ).
> - 📻 **RF spectrum** = Frequencies used for radio communication.
> - 📡 **Antenna** = Sends and receives radio waves.
> - 🔧 **Antenna types** = Dipole, Monopole, Loop, Yagi and Dish.
> - 👨‍🔬 **Hertz** = Experimentally demonstrated electromagnetic waves.
> - 🧑‍🔬 **Maxwell** = Developed the theory of electromagnetism.

**The big idea:** Wireless communication uses electromagnetic waves, and antennas allow electronic devices to transmit and receive them.

---

