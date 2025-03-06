# **Pygame Snake Game**

---

### **1. Importing Libraries**
```python
import pygame
import time
import random
```
- `pygame`: The Pygame library for creating 2D games.
- `time`: Used for adding delays (not used in this code).
- `random`: Used for generating random positions for the food.

---

### **2. Initializing Pygame**
```python
pygame.init()
```
- Initializes all the Pygame modules required to run the game.

---

### **3. Defining Colors**
```python
white = (255, 255, 255)
black = (0, 0, 0)
red = (213, 50, 80)
green = (0, 255, 0)
blue = (50, 153, 213)
```
- Colors are defined using **RGB (Red, Green, Blue)** values.
- Used later for background, snake, food, and text.

---

### **4. Screen and Game Settings**
```python
width = 600
height = 400
```
- Defines the **game window size**.

```python
block_size = 10
```
- Defines the **size of the snake and food**.

```python
speed = 15
```
- Controls the **snake’s speed** (higher value = faster snake).

---

### **5. Setting Up the Display**
```python
screen = pygame.display.set_mode((width, height))
pygame.display.set_caption("Snake Game")
```
- Creates a **window** of size `(600, 400)`.
- Sets the **title** of the game window.

---

### **6. Clock for Game Speed Control**
```python
clock = pygame.time.Clock()
```
- Used to **control the speed** of the game loop.

---

### **7. Font for Displaying Messages**
```python
font = pygame.font.SysFont("bahnschrift", 25)
```
- Loads the **"bahnschrift"** font with a size of **25 pixels**.
- Used to display messages in the game.

---

### **8. Function: Displaying Messages**
```python
def message(msg, color, x, y):
    text = font.render(msg, True, color)
    screen.blit(text, [x, y])
```
- `msg`: The text to display.
- `color`: The color of the text.
- `(x, y)`: The position on the screen.
- `font.render()`: Creates the text image.
- `screen.blit()`: Draws the text on the screen.

## def means define functions.## 
---

### **9. Function: Drawing the Snake**
```python
def draw_snake(snake_list):
    for segment in snake_list:
        pygame.draw.rect(screen, blue, [segment[0], segment[1], block_size, block_size])
```
- Iterates through the list `snake_list`, which contains the snake's body segments.
- Draws each segment as a **rectangle (square) of size `block_size × block_size`**.

---

### **10. Main Game Loop**
```python
def gameLoop():
```
- The function **controls the entire game loop**.

```python
    game_over = False
    game_close = False
```
- `game_over`: Ends the game completely.
- `game_close`: Triggers the **"You Lost"** message but allows restarting.

---

### **11. Initial Position and Movement Variables**
```python
    x = width / 2
    y = height / 2
```
- Snake starts at the center of the screen.

```python
    x_change = 0
    y_change = 0
```
- Controls the **movement direction**.

---

### **12. Food Position (Randomized)**
```python
    food_x = round(random.randrange(0, width - block_size) / 10.0) * 10.0
    food_y = round(random.randrange(0, height - block_size) / 10.0) * 10.0
```
- Generates **random `x, y` coordinates** for food.
- Ensures the food aligns with the **grid (multiples of 10)**.

---

### **13. While Loop (Game Running)**
```python
    while not game_over:
```
- Runs **until the player quits**.

---

### **14. Handling Game Over State**
```python
        while game_close:
            screen.fill(black)
            message("You Lost! Press Q-Quit or C-Play Again", red, width / 6, height / 3)
            pygame.display.update()
```
- Displays the **game over message**.

```python
            for event in pygame.event.get():
                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_q:
                        game_over = True
                        game_close = False
                    if event.key == pygame.K_c:
                        gameLoop()
                        return
```
- If **"Q"** is pressed → **Quit the game**.
- If **"C"** is pressed → **Restart the game**.

---

### **15. Handling Keyboard Input (Movement)**
```python
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                game_over = True
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_LEFT and x_change == 0:
                    x_change = -block_size
                    y_change = 0
                elif event.key == pygame.K_RIGHT and x_change == 0:
                    x_change = block_size
                    y_change = 0
                elif event.key == pygame.K_UP and y_change == 0:
                    y_change = -block_size
                    x_change = 0
                elif event.key == pygame.K_DOWN and y_change == 0:
                    y_change = block_size
                    x_change = 0
```
- Listens for **arrow key presses**.
- Prevents **moving in the opposite direction immediately** (avoids instant death).

---

### **16. Checking If Snake Hits the Wall**
```python
        if x >= width or x < 0 or y >= height or y < 0:
            game_close = True
```
- If the snake moves **out of bounds**, the game ends.

---

### **17. Updating Snake Position**
```python
        x += x_change
        y += y_change
```
- Moves the snake **according to the last pressed key**.

---

### **18. Drawing Food**
```python
        screen.fill(black)
        pygame.draw.rect(screen, green, [food_x, food_y, block_size, block_size])
```
- Clears the screen and draws the **food (green square)**.

---

### **19. Managing Snake Growth**
```python
        snake_head = [x, y]
        snake.append(snake_head)
        if len(snake) > snake_length:
            del snake[0]
```
- Adds a **new head position**.
- Deletes the **oldest segment** to maintain length.

---

### **20. Checking If Snake Hits Itself**
```python
        for segment in snake[:-1]:
            if segment == snake_head:
                game_close = True
```
- If the **head touches any part of the body**, the game ends.

---

### **21. Drawing the Snake**
```python
        draw_snake(snake)
```
- Calls the function to **draw each segment**.

---

### **22. Checking If Snake Eats Food**
```python
        if x == food_x and y == food_y:
            food_x = round(random.randrange(0, width - block_size) / 10.0) * 10.0
            food_y = round(random.randrange(0, height - block_size) / 10.0) * 10.0
            snake_length += 1
```
- If the **head touches food**, the snake:
  - **Grows in size**.
  - **New food appears randomly**.

---

### **23. Controlling Speed**
```python
        clock.tick(speed)
```
- Controls the **frame rate**.

---

### **24. Quitting Pygame**
```python
    pygame.quit()
    quit()
```
- Exits the game properly.

---

### **25. Running the Game**
```python
gameLoop()
```
- Starts the **game loop**.

---

## **Summary**
- **Snake moves continuously** based on keyboard input.
- **Game over if snake hits a wall or itself**.
- **Snake grows when it eats food**.
- **Player can restart the game**.
