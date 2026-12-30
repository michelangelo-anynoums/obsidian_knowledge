# 🖥️ PC Buses

> [!abstract] 💡 What is a bus? A **bus** is a communication pathway that connects computer components and allows them to exchange data.

## 🔌 1. Main Types of Buses

|Bus|Purpose|Example|
|---|---|---|
|📦 Data Bus|Transfers data|CPU ↔ RAM|
|📍 Address Bus|Identifies memory locations|RAM address|
|⚙️ Control Bus|Sends control signals|Read / Write|

## 🔄 2. How They Work

Example: CPU reads data from RAM.
```
1. Address Bus  → Where?
2. Control Bus  → READ!
3. Data Bus     → Here is the data!
```

## 📊 3. Bus Width

The bus width determines how much data can travel at once.

```python
bus_width = 32  # bits

data_per_transfer = bus_width // 8

print(data_per_transfer, "bytes")
# 4 bytes
```

- 8 bits = 1 byte
- 32 bits = 4 bytes
- 64 bits = 8 bytes

## ⚡ 4. Bus Speed

Bus speed affects how quickly data can be transferred.

```python
frequency = 100_000_000  # 100 MHz
width = 64               # bits

bandwidth = frequency * width / 8

print(bandwidth / 1_000_000_000, "GB/s")
# 0.8 GB/s
```

_Theoretical bandwidth, assuming one transfer per clock cycle._

## 🧩 5. Examples of PC Buses

- **PCIe** → Graphics cards, SSDs and expansion cards.
- **USB** → Keyboards, mice and external devices.
- **SATA** → Storage devices.
- **Memory Bus** → CPU and RAM communication.

## 🧠 Remember

- 📦 Data = What?
- 📍 Address = Where?
- ⚙️ Control = How?
- ⚡ Speed = How fast?
- 📏 Width = How much at once?

---

## 🎥 References

- ![▶️ PC Buses – Video 1](https://www.youtube.com/watch?v=GZKqwWHaJ5c)
- ![▶️ PC Buses – Video 2](https://www.youtube.com/watch?v=VvEikwvyN8k&t=216s)