# ⚡ PSU — Power Supply Unit

## 1. What is a PSU?

> [!important] The **Power Supply Unit (PSU)** converts electricity from the wall (AC) into regulated DC power used by computer components.

```
     Wall Outlet (AC)
            |
            v
       +---------+
       |   PSU   |
       +---------+
            |
       DC Power
            |
     +------+------+
     |      |      |
    CPU    GPU   Motherboard
```

Main responsibilities:

- Convert AC to DC.
- Provide stable voltage.
- Protect components against electrical faults.
- Supply enough power to every component.

---

## 2. 🔌 Important PSU Connectors

|Connector|Purpose|
|---|---|
|24-pin ATX|Motherboard|
|4+4-pin EPS|CPU power|
|6+2-pin PCIe|Graphics card|
|12V-2x6|Modern high-power GPUs|
|SATA Power|SSDs, HDDs, accessories|
|Molex 4-pin|Older peripherals|

> [!warning] 💡 Important: CPU EPS and GPU PCIe connectors may look similar, but they are NOT interchangeable.

---

## 3. ⚡ How Many Watts Do You Need?

The PSU must provide enough power for all components, especially the CPU and GPU.

### Basic calculation

```bash
CPU Power (W)
+ GPU Power (W)
+ Motherboard (W)
+ RAM (W)
+ Storage (W)
+ Fans / Cooling (W)
-----------------------
= Estimated System Power
```

Then add approximately 25–30% headroom.

### Example: Gaming PC

|Component|Estimated Power|
|---|---|
|CPU|120 W|
|GPU|300 W|
|Motherboard|50 W|
|RAM|15 W|
|SSD|10 W|
|Fans / Cooling|25 W|
|**Total**|**520 W**|

*Add 30% headroom:*

$$520×1.30=676W$$

**Recommended starting point: 750W PSU.**

> [!warning] This is an estimate, not a substitute for checking the GPU manufacturer's PSU recommendation and power requirements.

---

## 4. 🧮 Quick Wattage Calculator

```python
components = {
    "CPU": 120,
    "GPU": 300,
    "Motherboard": 50,
    "RAM": 15,
    "Storage": 10,
    "Cooling": 25
}

total = sum(components.values())
recommended = total * 1.30

print(f"System power: {total}W")
print(f"Recommended PSU: {recommended:.0f}W")
```

Output:

```text
System power: 520W
Recommended PSU: 676W
```

Choose the next suitable standard PSU capacity: 750W.

---

## 5. 🏅 80 PLUS Efficiency Ratings

80 PLUS measures PSU energy efficiency under specified test conditions.

|Certification|Efficiency level|
|---|---|
|80 PLUS|Standard|
|Bronze|Entry-level|
|Silver|Higher|
|Gold|Higher|
|Platinum|Very high|
|Titanium|Highest 80 PLUS tier|

**Remember:** 80 PLUS does not guarantee overall build quality, electrical protection or reliability.

---

## 6. 🧠 Important PSU Specifications

|Specification|What it means|
|---|---|
|Wattage|Maximum rated output|
|+12V rail|Main power for CPU and GPU|
|Efficiency|How efficiently AC becomes DC|
|Modular|Removable cables|
|Protections|Prevent electrical damage|
|ATX standard|PSU compatibility and requirements|

### Modular PSU types

- Non-modular → All cables attached.
- Semi-modular → Essential cables attached.
- Fully modular → All cables removable.

### Important protections

- OVP → Over Voltage Protection.
- UVP → Under Voltage Protection.
- OCP → Over Current Protection.
- OPP → Over Power Protection.
- SCP → Short Circuit Protection.
- OTP → Over Temperature Protection.

---

## 7. 🔥 Important Buying Considerations

Before buying a PSU, check:

1. **Wattage:** Enough for the entire build, including transient GPU power spikes.
2. **Quality:** Choose a reputable model with independent reviews.
3. **Connectors:** Make sure it has the required GPU and CPU connectors.
4. **ATX version:** Check compatibility with modern hardware.
5. **Efficiency:** Gold is a common balance between efficiency and cost.
6. **Warranty:** A longer manufacturer warranty can be a useful quality indicator.

> [!danger] ⚠️ Never reuse modular PSU cables from a different PSU model unless the manufacturer explicitly confirms compatibility. PSU-side pinouts are not universally standardized.

---

## 8. 🧠 Quick Takeaways

- PSU converts AC into DC.
- CPU and GPU are usually the biggest power consumers.
- Add 25–30% headroom as an initial estimate.
- Check GPU transient power requirements.
- 80 PLUS measures efficiency, not overall quality.
- A quality 750W PSU is not necessarily better than a quality 650W PSU if the build only needs 500W.
- Never mix incompatible modular PSU cables.

**Golden rule:** Choose a quality PSU with sufficient capacity, not simply the highest wattage.

---

## 📚 Useful Resources

- [80 PLUS Certification](https://www.clearesult.com/80plus/)
- [Intel ATX Power Supply Design Guide](https://www.intel.com/content/www/us/en/content-details/336521/atx-version-3-0-multi-rail-desktop-platform-power-supply-design-guide.html)
- [Seasonic PSU Calculator](https://seasonic.com/wattage-calculator/)
- [PCPartPicker — Build Compatibility](https://pcpartpicker.com/)

