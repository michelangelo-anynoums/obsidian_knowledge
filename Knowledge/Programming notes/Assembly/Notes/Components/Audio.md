 # 🎧 PC Audio Devices & Audio Basics

> [!abstract] 💡 What is an audio device? An audio device allows a computer to record, process, transmit or reproduce sound.

![[Pasted image 20261206095736.png|258]]
## 🔊 1. Audio Devices

|Device|Function|
|---|---|
|🎧 Headphones|Output sound|
|🔊 Speakers|Output sound|
|🎤 Microphone|Input sound|
|🎚️ Audio Interface|Connects and processes audio equipment|
|🔌 Sound Card|Processes audio signals|
|🎛️ Mixer|Combines and controls audio signals|

## 💻 2. Types of Sound Cards

|Type|Description|
|---|---|
|Integrated|Built into the motherboard|
|Dedicated|Separate internal expansion card|
|External USB|Connects through USB|
|PCIe|Internal expansion card using PCIe|


```
PC AUDIO
   │
   ├── Integrated Audio → Motherboard
   │
   ├── Dedicated Audio  → PCIe Card
   │
   └── External Audio   → USB Device
```

**Why use a dedicated sound card?**

- Better audio features.
- More input/output connections.
- Support for specialized audio equipment.

## 🔌 3. Audio Ports & Connectors

|Port|Purpose|
|---|---|
|🟢 Green (3.5 mm)|Speakers / Headphones|
|🩷 Pink (3.5 mm)|Microphone|
|🔵 Blue (3.5 mm)|Line-in|
|⚫ Black (3.5 mm)|Rear speakers|
|🟠 Orange (3.5 mm)|Centre / Subwoofer|
|🔴 RCA|Analog audio|
|🔌 USB|Digital audio devices|
|🔗 Optical (TOSLINK)|Digital audio|

_Colour conventions are common on PC audio connections, but may vary by device._

## ⚙️ 4. How Do Speakers Work?

![[Pasted image 20261206095434.png|367]]

![[how-do-speakers-work-animated-diagram.gif|599]]
Speakers convert electrical signals into sound waves.

```
PC
 │
 ▼
Audio Signal
 │
 ▼
Amplifier
 │
 ▼
Speaker Driver
 │
 ▼
Vibrations
 │
 ▼
🔊 SOUND WAVES
```

**Main speaker components:**

- Magnet → Creates a magnetic field.
- Voice Coil → Moves when current flows through it.
- Cone → Moves air to produce sound.
- Surround → Allows the cone to move.

![[Pasted image 20261206095514.png|373]]
## 📚 5. Important Audio Terms

|Term|Meaning|
|---|---|
|Hz (Hertz)|Frequency / cycles per second|
|kHz|1,000 Hz|
|dB (Decibel)|Sound level or signal level|
|Bit Depth|Audio sample precision|
|Sample Rate|Samples recorded per second|
|Stereo|Two audio channels (L/R)|
|Mono|One audio channel|
|Surround Sound|Multiple audio channels|
|Bass|Low frequencies|
|Treble|High frequencies|
|Midrange|Middle frequencies|
|Latency|Audio processing delay|
|Impedance (Ω)|Electrical opposition to AC current|
|DAC|Digital-to-Analog Converter|
|ADC|Analog-to-Digital Converter|

![[Pasted image 20261206095152.png|357]]

![[Pasted image 20261206095204.png|362]]

![[Pasted image 20261206095216.png|485]]

## 🔊 Audio & Sound Levels

### Human Hearing Range

> [!important] The human ear typically detects sounds from **0 dB to 120–130 dB**.

![[Pasted image 20261206100347.png|600]]

|Sound Level|Description|
|---|---|
|0 dB|Threshold of hearing|
|20–40 dB|Whisper, quiet room|
|50–70 dB|Normal conversation|
|70–85 dB|Loud traffic, vacuum cleaner|
|85 dB+|Risk of hearing damage with prolonged exposure|
|100–110 dB|Very loud music, concerts|
|120–130 dB|Threshold of pain|

> [!warning] Hearing Safety Prolonged exposure to sounds above **85 dB** can damage hearing. Higher volumes increase the risk, even with shorter exposure.

### 🎧 PC Audio Devices

Common audio devices used with a computer:

- **Headphones** – Personal listening without disturbing others.
- **Headsets** – Headphones with a built-in microphone.
- **Speakers** – Output sound into the room.
- **Microphones** – Capture voice and other sounds.
- **DAC (Digital-to-Analog Converter)** – Converts digital audio into an analog signal for headphones or speakers.
- **Audio Interface** – Provides higher-quality audio inputs and outputs, commonly used for recording.
- **Sound Card** – Handles audio processing and input/output, either integrated or dedicated.

### ⚙️ Important Audio Terms

|Term|Meaning|
|---|---|
|dB|Measures sound level or signal level, depending on context|
|Hz / kHz|Audio frequency; determines pitch|
|Sample Rate|Number of audio samples per second (e.g. 44.1 or 48 kHz)|
|Bit Depth|Determines digital audio precision (e.g. 16-bit or 24-bit)|
|Impedance (Ω)|Electrical resistance of headphones|
|Sensitivity (dB)|How efficiently headphones convert electrical power into sound|
|Stereo|Two audio channels (left and right)|
|Surround Sound|Multiple channels for spatial audio|
![[Pasted image 20261206100334.png]]
## 🎵 6. Sample Rate & Bit Depth

**Sample Rate:** How many times per second audio is sampled.

```
44,100 Hz = 44.1 kHz
48,000 Hz = 48 kHz
96,000 Hz = 96 kHz
```

**Bit Depth:** Determines the precision of each digital audio sample.


```
16-bit → 65,536 possible values
24-bit → 16,777,216 possible values
```

## 🎚️ 7. DAC vs ADC

|Component|Conversion|
|---|---|
|DAC|Digital → Analog|
|ADC|Analog → Digital|

```
🎵 Playing music:

PC → DAC → Speakers

🎤 Recording audio:

Microphone → ADC → PC
```

## 🧠 Remember

- 🎧 Headphones = Audio output.
- 🎤 Microphone = Audio input.
- 🔊 Speakers = Electrical signal to sound.
- 🎚️ Sound Card = Audio processing.
- 🔄 DAC = Digital to Analog.
- 🔄 ADC = Analog to Digital.
- 📊 Hz = Frequency.
- 📈 Bit Depth = Sample precision.
- ⏱️ Latency = Delay.
- 🔊 dB = Sound level.

---

## 🎥 References

**Audio Card Types**

- [▶️ Types of Audio Cards](https://www.youtube.com/watch?v=3hhVJiY_8X4)

**Audio Ports**

- [▶️ Audio Ports & Connections](https://www.youtube.com/watch?v=-1YukiECUx8)

**How Speakers Work**

- [▶️ How Do Speakers Work?](https://www.youtube.com/watch?v=fgOD_oWsBuY)