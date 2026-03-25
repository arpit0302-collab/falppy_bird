# Flappy Bird Game

## Project Description

This project is a Flappy Bird game developed using Python and Pygame. The player controls a bird that must pass through moving pipes without colliding. The game includes a username input screen, score tracking, collision detection, and restart functionality.

---

## Features

* Username input before game start
* Bird jump mechanics using keyboard
* Random pipe generation
* Collision detection
* Real-time score tracking
* Game over screen
* Restart functionality

---

## Technologies Used

* Python 3.x
* Pygame Library

---

## File Structure

```
flappy-bird/
│
├── flappybird.py
├── README.md
└── docs/
    ├── FlappyBird_SDLC.docx
    ├── FlappyBird_TestCases.xlsx
    └── FlappyBird_Presentation.pptx
```

---

## How to Run the Project

### Step 1: Install Pygame

```
pip install pygame
```

For Mac:

```
pip3 install pygame
```

### Step 2: Run the Game

```
python flappybird.py
```

For Mac:

```
python3 flappybird.py
```

---

## Game Controls

* SPACE → Bird Jump
* ENTER → Start Game
* SPACE → Restart after Game Over

---

## Game Flow

1. Enter username
2. Press ENTER to start
3. Press SPACE to jump
4. Avoid pipes
5. Score increases when pipes are crossed
6. Collision leads to Game Over
7. Press SPACE to restart

---

## Testing

The game was tested using manual testing. Functional testing was performed for:

* Username input validation
* Bird movement
* Pipe generation
* Collision detection
* Score increment

All test cases passed successfully.

---

## Future Enhancements

* Sound effects
* Difficulty levels
* High score storage
* Better graphics


---
