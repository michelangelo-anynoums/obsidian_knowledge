# 🎮 GPU — Graphics Processing Unit

> [!abstract] 💡 What is a GPU? A **GPU** is a processor designed for **parallel processing**. It renders graphics, processes images and accelerates AI computations.

> [!resource] Related Resources & Notes
> **Internal:** 
> * 🔗 [[GPU Brands & Models Overview|GPU Brands & Models Overview]]
> 
> **Videos:**
> * 📺 [How GPUs Actually Work (YouTube)](https://www.youtube.com/watch?v=h9Z4oGN89MU)
> * ⚖️ [CPU vs GPU Architecture Breakdown (YouTube)](https://www.youtube.com/watch?v=Axd50ew4pco)

![[gpu-integrated-vs-dedicated.png|532]]

## 1. 🧩 GPU Types

|Type|Description|Usage|
|---|---|---|
|**iGPU**|Integrated into CPU / SoC; shares system RAM|Everyday tasks|
|**dGPU**|Separate graphics processor with dedicated VRAM|Gaming, AI, 3D|

## 2. ⚙️ CPU vs GPU

|CPU|GPU|
|---|---|
|Few powerful cores|Thousands of smaller processing units|
|Sequential processing|Parallel processing|
|Low latency|High throughput|
|General-purpose tasks|Graphics, AI, simulations|

**Example:**

- 🧠 CPU → Runs game logic and prepares instructions.
- 🎮 GPU → Processes thousands of graphical calculations simultaneously.

```
CPU = Executes complex tasks
GPU = Executes many calculations in parallel
```

## 3. 💾 GPU Memory (VRAM)

**VRAM (Video RAM)** is high-speed memory used by a dedicated GPU to store data required for processing.

**Stores:**

- 🖼️ Textures and images
- 📐 3D models and geometry
- 🎞️ Frame buffers
- 🤖 AI models and tensors

**Example:**

```
Game → Loads textures → VRAM → GPU renders scene
```

### VRAM vs GRAM

|Term|Meaning|
|---|---|
|**VRAM**|Video memory used by GPUs|
|**GRAM**|General term for graphics memory, common in displays and embedded systems|

> [!tip] Note VRAM is the common term for dedicated GPU memory in modern PCs.

## 4. 🔩 Important GPU Components

|Component|Function|
|---|---|
|**CUDA / Shader Cores**|Perform parallel calculations|
|**RT Cores**|Accelerate ray tracing (NVIDIA)|
|**Tensor Cores**|Accelerate AI computations (NVIDIA)|
|**Memory Bandwidth**|Speed of data transfer to/from VRAM|
|**PCIe**|Connects GPU to motherboard|
|**Cooling**|Controls GPU temperature|
|**TDP**|Indicates thermal design power|

### Performance Terms

|Term|Meaning|
|---|---|
|**Resolution**|Number of pixels rendered|
|**FPS**|Frames per second|
|**VRAM Capacity**|Available GPU memory|
|**Memory Bandwidth**|How fast GPU memory transfers data|

## 5. 🔄 How a GPU Works

Example: Launching a 3D game 🎮

```
1. CPU       → Processes game logic
2. RAM       → Stores game data
3. PCIe      → Transfers data to GPU
4. VRAM      → Stores textures and models
5. GPU Cores → Calculate graphics
6. Framebuffer → Stores rendered image
7. Monitor   → Displays the image
```

> [!quote] 💡 Remember **CPU coordinates → GPU computes → VRAM stores → Monitor displays.**

![[cpu-cores-vs-gpu-cores.png]]

---

## 6. ✨ NVIDIA RTX Technology

> [!abstract] **RTX** is NVIDIA's graphics technology for real-time ray tracing and AI-accelerated graphics.

| Technology       | Function                                              |
| ---------------- | ----------------------------------------------------- |
| **Ray Tracing**  | Simulates realistic light, shadows and reflections    |
| **DLSS**         | AI upscaling to improve performance and image quality |
| **RT Cores**     | Accelerate ray-tracing calculations                   |
| **Tensor Cores** | Accelerate AI operations                              |

```
RTX = Ray Tracing + AI Acceleration
```

---

## 7. 🖥️ Graphics APIs

> [!abstract] A **Graphics API** allows software to communicate with the GPU through standardized commands.

> [!important] **GPU APIs:**  [Explained!](https://www.youtube.com/watch?v=NQ7dDktUYoI)

```
Application → Graphics API → Driver → GPU
```

### Main Graphics APIs

|API|Platform|Characteristics|
|---|---|---|
|**OpenGL**|Cross-platform|Older, easier to use|
|**Vulkan**|Cross-platform|Modern, low-level, high control|
|**DirectX 12**|Windows / Xbox|Modern Microsoft graphics API|

### Key Differences

- **OpenGL** → Simpler development, more driver-managed operations.
- **Vulkan** → Explicit resource management and greater control.
- **DirectX 12** → Low-level control, widely used in Windows gaming.

### 🎯 Quick Rule

```
Learning / Simple projects → OpenGL
Cross-platform / Performance → Vulkan
Windows / Xbox games → DirectX 12
```

---

## 🧠 Quick Summary

|Concept|Remember|
|---|---|
|GPU|Parallel processing|
|iGPU|Integrated graphics|
|dGPU|Dedicated graphics|
|VRAM|GPU memory|
|CUDA / Shader Cores|Parallel calculations|
|RT Cores|Ray tracing|
|Tensor Cores|AI acceleration|
|PCIe|GPU connection|
|FPS|Frames per second|
|API|Software-to-GPU communication|

> [!important] **CPU = General processing**
**GPU = Parallel processing**
**VRAM = GPU working memory**

---
