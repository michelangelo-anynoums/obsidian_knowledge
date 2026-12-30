![[header-electromagnetic-waves.png|697]]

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

![[low-high-frequency-formula-period.png|415]]

### 📐 Wavelength Formula

$$\lambda = \frac{c}{f}$$

Where:

- `λ` = Wavelength (m).
- `c` = Speed of light (≈ 3 × 10⁸ m/s).
- `f` = Frequency (Hz).

![[period-frequency-formula.png|362]]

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

![[electromagnetic-spectrum-diagram.png|528]]

![[electromagnetic-radiation-spectrum.png|526]]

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

![[frequency-low-high.png|472]]

---

## 📏 3. Wavelength (λ)

**Wavelength** is the physical distance between two identical points on a wave.

**Example:** Crest → Crest.

- Unit: Metres (`m`).
- Higher frequency → Shorter wavelength.
- Lower frequency → Longer wavelength.

$$λ=cf$$

![[wave-wavelength-amplitude.png|377]]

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

![[dipole-antenna-recieving-animation.gif|463]]

> [!abstract] 🎥 How Does an Antenna Work? [Watch explanation – YouTube](https://youtu.be/ZaXm6wau-jc)

> [!abstract] 📡 Different Types of Antennas ![Watch explanation – YouTube](https://www.youtube.com/watch?v=cGloedjeltI)

![[electromagnetical-wave-propagation-from-wire.png]]

![[monopole-antenna-diagram.png|570]]

![[monopole-antenna-image.png|558]]

---

## 🔧 6. Types of Antennas

### ① Dipole Antenna

![[monopole-antenna-image.png|325]]

A simple antenna consisting of **two conductive arms**.

- **Shape:** Two straight arms.
- **Feature:** Common half-wave design.
- **Use:** Radio and TV communication.

💡 **Easy idea:** Two metal arms working together.

### ② Monopole Antenna

![[monopole-antenna-diagram.png|437]]

An antenna with **one conductive element** above a ground plane.

- **Shape:** One vertical rod.
- **Feature:** Often a quarter-wave design.
- **Use:** Car radios and wireless devices.

💡 **Easy idea:** Like half a dipole, with the ground plane acting as the other half.

### ③ Loop Antenna

![[loop-antenna-type.png|370]]

An antenna made from a conductor forming a **closed loop**.

- **Shape:** Circular, square or rectangular.
- **Feature:** Compact design.
- **Use:** AM radio, RFID and direction finding.

💡 **Easy idea:** A wire bent into a closed shape.

### ④ Yagi-Uda Antenna

![[Yagi-uda-antenna-type.png|361]]

An antenna with several conductive elements mounted along a support.

- **Shape:** Multiple metal rods on a boom.
- **Feature:** Highly directional.
- **Use:** Television and amateur radio.

💡 **Easy idea:** Concentrates radio reception and transmission in a particular direction.

### ⑤ Parabolic / Dish Antenna

![[dish-antenna-type.png|370]]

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

![[heinrich-hertz.png|222]]

**Heinrich Hertz** was a German physicist who experimentally demonstrated the existence of electromagnetic waves.

- In the 1880s, he generated and detected electromagnetic waves.
- Confirmed Maxwell's electromagnetic theory.
- The unit of frequency, **Hertz (Hz)**, was named after him.

### Important Formula

```
1 Hz = 1 cycle per second
```

![[electromagnetic-coil.gif|313]]

![[herzt-radio-transmission-experiment.png|252]]

> [!abstract] 🎥 Further Learning
> 
> - ![Video 1 – Heinrich Hertz](https://youtu.be/FWCN_uI5ygY)
> - ![Video 2 – Heinrich Hertz](https://youtu.be/9gDFll6Ge7g)

**Key idea:** Hertz demonstrated that electromagnetic waves can travel through space.

---

## 🧑‍🔬 9. James Clerk Maxwell (1831–1879)

![[maxwell-clark-equations.png|194]]

**James Clerk Maxwell** was a Scottish physicist who unified electricity, magnetism and light into the theory of **electromagnetism**.

![[maxwells-equations.png|545]]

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

