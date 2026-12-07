# 🎮 Pygame — Python Game Development

> [!abstract] What is Pygame? **Pygame** is a Python library for creating 2D games. It handles graphics, keyboard input, sound, animation and game loops.

## 1. 📦 Installation

```bash
pip install pygame
```

```python
import pygame
pygame.init()
```

`pygame.init()` initializes Pygame modules.

## 2. 🪟 Create a Game Window

```python
import pygame

pygame.init()

WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("My First Game")

pygame.quit()
```

- `set_mode()` → Creates the window.
- `set_caption()` → Sets the window title.
- `screen` → Surface where everything is drawn.

## 3. 🔄 The Game Loop

The game loop keeps the game running and updating.

```python
running = True
clock = pygame.time.Clock()

while running:

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    screen.fill((30, 30, 30))

    pygame.display.flip()
    clock.tick(60)

pygame.quit()
```

- `event.get()` → Reads events.
- `QUIT` → Detects window closing.
- `fill()` → Clears the screen with a color.
- `flip()` → Updates the display.
- `tick(60)` → Limits the game to 60 FPS.

## 4. 🎨 Colors & Shapes

Colors use RGB values: `(Red, Green, Blue)`.

```python
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
RED   = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE  = (0, 0, 255)
```

Draw basic shapes:

```python
# Rectangle
pygame.draw.rect(screen, RED, (100, 100, 150, 80))

# Circle
pygame.draw.circle(screen, BLUE, (400, 300), 40)

# Line
pygame.draw.line(screen, WHITE, (0, 0), (800, 600), 3)
```

**Rectangle:** `(x, y, width, height)`

## 5. 🖼️ Images & Sprites

Load and display an image:

```python
player_img = pygame.image.load("player.png").convert_alpha()

screen.blit(player_img, (100, 100))
```

- `image.load()` → Loads an image.
- `convert_alpha()` → Preserves transparency.
- `blit()` → Draws one surface onto another.

## 6. ⌨️ Keyboard Input

Detect keys being held down:

```python
keys = pygame.key.get_pressed()

if keys[pygame.K_LEFT]:
    print("Moving left")

if keys[pygame.K_RIGHT]:
    print("Moving right")

if keys[pygame.K_SPACE]:
    print("Jump!")
```

Detect a single key press:

```python
for event in pygame.event.get():
    if event.type == pygame.KEYDOWN:
        if event.key == pygame.K_SPACE:
            print("Space pressed")
```

**Difference:**

- `get_pressed()` → While the key is held.
- `KEYDOWN` → When the key is pressed.

## 7. 🏃 Player Movement

Use variables to control position and speed.

```python
player_x = 100
player_y = 100
speed = 5

keys = pygame.key.get_pressed()

if keys[pygame.K_LEFT]:
    player_x -= speed

if keys[pygame.K_RIGHT]:
    player_x += speed

if keys[pygame.K_UP]:
    player_y -= speed

if keys[pygame.K_DOWN]:
    player_y += speed

pygame.draw.rect(screen, GREEN, (player_x, player_y, 50, 50))
```

💡 Movement must be placed **inside the game loop**.

## 8. ⏱️ Time & FPS

Control game speed:

```python
clock = pygame.time.Clock()

while running:
    dt = clock.tick(60) / 1000

    player_x += speed * dt
```

- `tick(60)` → Limits FPS.
- `dt` → Time elapsed in seconds.
- `speed * dt` → Frame-rate-independent movement (define speed in pixels per second).

## 9. 💥 Collision Detection

Use `Rect` objects to detect collisions.

```python
player = pygame.Rect(100, 100, 50, 50)
enemy = pygame.Rect(300, 100, 50, 50)

if player.colliderect(enemy):
    print("Collision!")
```

Other useful methods:

```python
rect.collidepoint(x, y)
rect.colliderect(other_rect)
rect.move(dx, dy)
```

## 10. 🔤 Text & Fonts

Display text on the screen:

python

```
font = pygame.font.Font(None, 36)

text = font.render("Hello Pygame!", True, WHITE)

screen.blit(text, (100, 50))
```

- `Font()` → Creates a font.
- `render()` → Converts text into an image.
- `blit()` → Displays the text.

## 11. 🔊 Sound & Music

Sound effects:

```python
sound = pygame.mixer.Sound("jump.wav")
sound.play()
```

Background music:

```python
pygame.mixer.music.load("music.mp3")
pygame.mixer.music.play(-1)
```

- `Sound()` → Short sound effects.
- `music.play(-1)` → Loops music indefinitely.
- `music.stop()` → Stops music.

## 12. 🧱 Useful Pygame Functions

|Function|Purpose|
|---|---|
|`pygame.init()`|Initialize Pygame|
|`pygame.quit()`|Close Pygame|
|`pygame.display.set_mode()`|Create window|
|`pygame.display.flip()`|Update screen|
|`pygame.event.get()`|Get events|
|`pygame.key.get_pressed()`|Read keyboard|
|`pygame.draw.rect()`|Draw rectangle|
|`pygame.image.load()`|Load image|
|`pygame.Rect()`|Create rectangle|
|`pygame.time.Clock()`|Control FPS|
|`pygame.font.Font()`|Load font|
|`pygame.mixer.Sound()`|Load sound|

---

## 🚀 Complete Mini Game — Moving Player

A small example combining the most important concepts.

```python
import pygame

pygame.init()

# Window
WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("My Game")

# Colors
BLACK = (0, 0, 0)
GREEN = (0, 255, 0)

# Player
player = pygame.Rect(375, 275, 50, 50)
speed = 250

clock = pygame.time.Clock()
running = True

# Game loop
while running:

    dt = clock.tick(60) / 1000

    # Events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Movement
    keys = pygame.key.get_pressed()

    if keys[pygame.K_LEFT]:
        player.x -= speed * dt

    if keys[pygame.K_RIGHT]:
        player.x += speed * dt

    if keys[pygame.K_UP]:
        player.y -= speed * dt

    if keys[pygame.K_DOWN]:
        player.y += speed * dt

    # Drawing
    screen.fill(BLACK)
    pygame.draw.rect(screen, GREEN, player)

    pygame.display.flip()

pygame.quit()
```

## 🧠 Remember

- **Game Loop** → Keeps the game alive.
- **Events** → Detect player actions.
- **Surfaces** → Represent images and drawing areas.
- **Rect** → Handles position and collisions.
- **Clock** → Controls game timing.
- **Blit** → Draws images and text.
- **Display.flip** → Refreshes the screen.

> [!tip] The golden rule Every frame follows three steps:
> 
> **1. INPUT** → Read events and keys.
> 
> **2. UPDATE** → Move objects and calculate logic.
> 
> **3. DRAW** → Render everything on the screen.

🎮 **Pygame = Input + Logic + Graphics + Game Loop**

