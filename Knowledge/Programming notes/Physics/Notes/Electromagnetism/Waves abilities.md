# 📡 Electromagnetic Waves

> [!abstract] Different frequencies → different abilities.
Electromagnetic waves carry energy through space. Their frequency determines how they behave and what they can do.

## 🌈 1. The Electromagnetic Spectrum

|Wave|Frequency|Main Ability|
|---|---|---|
|📻 Radio|Very low|Communication|
|📡 Microwaves|Low–medium|Radar, heating|
|🔴 Infrared|Medium|Heat detection|
|🌈 Visible|Medium–high|Human vision|
|☀️ Ultraviolet|High|Fluorescence, sterilisation|
|🩻 X-rays|Very high|Medical imaging|
|☢️ Gamma rays|Extremely high|Cancer treatment, nuclear processes|

## ⚡ 2. Frequency = Energy

Higher frequency means higher photon energy.

```python
c = 3e8       # Speed of light (m/s)
h = 6.626e-34 # Planck constant (J·s)

frequency = 5e14

wavelength = c / frequency
energy = h * frequency

print(wavelength)  # Wavelength (m)
print(energy)      # Photon energy (J)
```

### 🧠 Remember

```
Frequency ↑  → Energy ↑
Wavelength ↓ → Energy ↑
Frequency ↓  → Wavelength ↑
```

## 🔬 3. What Can Different Frequencies Do?

- 📻 **Radio:** Transmit information over long distances.
- 📡 **Microwaves:** Transfer energy and support wireless communication.
- 🔴 **Infrared:** Detect temperature and thermal radiation.
- 🌈 **Visible:** Allow us to see objects.
- ☀️ **Ultraviolet:** Trigger chemical reactions and damage skin cells.
- 🩻 **X-rays:** Pass through soft tissue, helping reveal bones.
- ☢️ **Gamma:** Carry enough energy to damage or destroy cells.

## 💻 4. Frequency Calculator

```python
c = 300_000_000  # m/s

def get_wavelength(frequency):
    return c / frequency

print(get_wavelength(1e6))   # Radio
print(get_wavelength(1e9))   # Microwave
print(get_wavelength(1e14))  # Infrared range
```

Formula:

$${c = f \times \lambda}$$

Where:

- `c` = Speed of light
- `f` = Frequency (Hz)
- `λ` = Wavelength (m)

## ⚠️ 5. Ionising vs Non-Ionising

|Type|Waves|Effect|
|---|---|---|
|🟢 Non-ionising|Radio → most UV|Generally insufficient photon energy to ionise atoms|
|🔴 Ionising|High-energy UV, X-rays, Gamma|Can remove electrons from atoms|

**Key idea:** Higher frequency means greater energy per photon, but actual biological effects also depend on exposure and intensity.

---

### 🎯 The Big Picture

text

```
LOW FREQUENCY
      ↓
Long wavelength
Lower photon energy
      ↓
Radio → Microwave → Infrared
      ↓
Visible → UV → X-ray → Gamma
      ↓
Higher photon energy
Short wavelength
HIGH FREQUENCY
```

💡 **One sentence to remember:**

The frequency of an electromagnetic wave determines its photon energy and helps explain its abilities and applications.

---

# 📡 Radio Waves — Frequencies & Abilities

Radio waves are used to transmit information wirelessly.

Different frequencies offer different advantages in terms of:

- 📶 Range
- 🚀 Speed
- 🧱 Wall penetration
- 📡 Interference
- 📊 Data capacity

## 1. Wi-Fi Frequency Bands

|Band|Frequency|Range|Speed|Best for|
|---|---|---|---|---|
|2.4 GHz|2.4–2.5 GHz|🟢 Long|Moderate|Distance, IoT|
|5 GHz|5.15–5.85 GHz|🟡 Medium|Fast|Streaming, gaming|
|6 GHz|5.925–7.125 GHz*|🔴 Shorter|Very fast|High-performance Wi-Fi|

_Available channels and frequencies depend on your country._

## 2. Why Are They Different?

### 🟢 2.4 GHz — Coverage

- Travels farther.
- Generally penetrates walls better.
- More interference (Bluetooth, neighbouring Wi-Fi).
- Usually less available bandwidth.

```python
frequency = 2.4e9
wavelength = 3e8 / frequency

print(wavelength)  # 0.125 m
```

**Best:** Smart devices, sensors, distant rooms.

### 🟡 5 GHz — Performance

- Higher potential data rates.
- More available channels.
- Less crowded in many environments.
- Shorter range than 2.4 GHz.

```python
frequency = 5e9
wavelength = 3e8 / frequency

print(wavelength)  # 0.06 m
```

**Best:** Gaming, streaming, computers.

### 🔴 6 GHz — Modern Wi-Fi

- More available spectrum.
- Wider channels (up to 320 MHz with Wi-Fi 7).
- Less interference from older Wi-Fi devices.
- Shorter practical coverage in many environments.

```python
frequency = 6e9
wavelength = 3e8 / frequency

print(wavelength)  # 0.05 m
```

**Best:** High-speed transfers, VR, low-latency applications.

## 3. 📐 Frequency vs Wavelength

The higher the frequency, the shorter the wavelength.

$$\lambda=\frac{c}{f}$$

|Frequency|Wavelength|
|---|---|
|2.4 GHz|12.5 cm|
|5 GHz|6 cm|
|6 GHz|5 cm|

This affects propagation and how signals interact with obstacles.

## 4. 🧠 Python — Compare Frequencies

```python
c = 300_000_000  # Speed of light

bands = {
    "2.4 GHz": 2.4e9,
    "5 GHz":   5e9,
    "6 GHz":   6e9
}

for name, frequency in bands.items():
    wavelength = c / frequency

    print(f"{name}: {wavelength:.3f} metres")
```

## 5. 📶 Wi-Fi Generations

|Standard|Technology|Frequency|
|---|---|---|
|Wi-Fi 4|802.11n|2.4 / 5 GHz|
|Wi-Fi 5|802.11ac|5 GHz|
|Wi-Fi 6|802.11ax|2.4 / 5 GHz|
|Wi-Fi 6E|802.11ax|6 GHz|
|Wi-Fi 7|802.11be|2.4 / 5 / 6 GHz|

## 6. ⚡ Important Concepts

- **Bandwidth:** How much frequency spectrum is available.
- **Channel:** A portion of the frequency band used for communication.
- **Interference:** Other signals disturbing wireless communication.
- **Attenuation:** Signal strength decreasing over distance.
- **Latency:** Time required for data to travel.
- **MIMO:** Multiple antennas transmitting and receiving data.
- **Beamforming:** Directing radio energy towards a receiver.

---

## 🎯 Remember

```
2.4 GHz = RANGE
5 GHz   = BALANCE
6 GHz   = CAPACITY
```

> [!important] 💡 Higher frequency does NOT automatically mean higher internet speed. Channel width, signal quality, hardware and interference also matter.

