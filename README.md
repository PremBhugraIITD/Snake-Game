# 🐍 Retro Snake Game

A classic Snake game implementation in C++ using the Raylib graphics library, featuring smooth gameplay, retro aesthetics, and sound effects.

![Game Preview](https://img.shields.io/badge/Language-C%2B%2B-blue.svg)
![Framework](https://img.shields.io/badge/Framework-Raylib-red.svg)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey.svg)

## 📖 Description

This is a modern implementation of the classic Snake game with a retro green aesthetic. Control the snake to eat food, grow longer, and achieve the highest score while avoiding collisions with walls and your own body. The game features smooth animations, sound effects, and a clean, minimalist design.

## ✨ Features

- **Classic Gameplay**: Traditional snake mechanics with modern polish
- **Retro Aesthetics**: Green color scheme reminiscent of classic Nokia phones
- **Sound Effects**: 
  - Food eating sound
  - Collision sound effects
- **Smooth Movement**: Frame-independent movement at 60 FPS
- **Pause/Resume**: Game starts paused and can be controlled with arrow keys
- **Score Tracking**: Real-time score display based on snake length
- **Smart Food Placement**: Food never spawns inside the snake's body
- **Collision Detection**: Detects wall collisions and self-collisions
- **Auto-Reset**: Game automatically resets after collision

## 🎮 How to Play

### Controls
- **Arrow Keys**: Control snake direction
  - ⬆️ **UP** - Move up
  - ⬇️ **DOWN** - Move down
  - ⬅️ **LEFT** - Move left
  - ➡️ **RIGHT** - Move right
- **ESC** or **Close Window** - Exit game

### Rules
1. The snake starts with 3 segments moving to the right
2. Press any arrow key to start/unpause the game
3. Eat the food (🍎) to grow longer and increase your score
4. Avoid hitting the walls or your own body
5. The game resets upon collision - press any arrow key to restart

### Scoring
- Initial Score: 0 (3-segment snake)
- Each food eaten: +1 point (snake grows by 1 segment)
- Formula: `Score = Snake Length - 3`

## 🛠️ Technical Specifications

### Built With
- **Language**: C++ (STL)
- **Graphics Library**: [Raylib](https://www.raylib.com/)
- **Audio**: Raylib Audio Module
- **Data Structures**: 
  - `std::deque` for snake body management
  - `std::pair` for 2D coordinates

### Game Parameters
| Parameter | Value | Description |
|-----------|-------|-------------|
| Grid Size | 25 × 25 cells | Gameplay area |
| Cell Size | 30 pixels | Individual cell dimension |
| Window Size | 900 × 900 pixels | Including margins |
| Margin | 75 pixels | Border offset |
| FPS | 60 | Rendering frame rate |
| Update Interval | 0.2 seconds | Snake movement speed (5 moves/sec) |

### Color Palette
- **Background**: RGB(173, 204, 96) - Light Green
- **Snake & Borders**: RGB(43, 51, 24) - Dark Green
- **Theme**: Retro monochrome green aesthetic

## 📁 Project Structure

```
Snake Game/
│
├── main.cpp              # Main game source code
├── Food.png              # Food sprite texture
├── Food.mp3              # Eating sound effect
├── Collision.mp3         # Game over sound effect
├── main.exe              # Compiled executable
├── README.ms             # This file
│
└── .vscode/              # VS Code configuration
    ├── tasks.json        # Build tasks
    ├── launch.json       # Debug configurations
    └── settings.json     # Editor settings
```

## 🏗️ Architecture

### Classes

#### **Food Class**
- Manages food position and rendering
- Generates random positions avoiding snake body
- Loads and optimizes PNG texture for rendering
- Handles resource cleanup

#### **Snake Class**
- Maintains snake body as a deque of coordinates
- Handles movement and growth logic
- Renders rounded rectangle segments
- Manages direction changes with 180° prevention

#### **Game Class**
- Main game controller orchestrating all components
- Handles collision detection (walls, self, food)
- Manages audio playback
- Controls game state (pause/resume/reset)
- Implements game over logic

### Key Algorithms

**Movement System**:
```
1. Add new head at: current_head + direction_vector
2. If food eaten: Keep tail (growth)
3. Else: Remove tail (movement)
```

**Collision Detection**:
- **Walls**: Check if head coordinates are outside [0, cellCount-1]
- **Self**: Check if head position exists in body deque
- **Food**: Compare head coordinates with food coordinates

## 🚀 Building and Running

### Prerequisites
- **Raylib**: Installed at `C:/raylib/raylib`
- **MinGW-w64**: Development kit at `C:/raylib/w64devkit/bin/`
- **Make**: mingw32-make.exe

### Build Options

#### Option 1: VS Code Tasks
1. Open project in VS Code
2. Press `Ctrl+Shift+B` to build
3. Select "build debug" or "build release"

#### Option 2: Command Line (Debug)
```bash
C:/raylib/w64devkit/bin/mingw32-make.exe RAYLIB_PATH=C:/raylib/raylib PROJECT_NAME=main OBJS=*.cpp BUILD_MODE=DEBUG
```

#### Option 3: Command Line (Release)
```bash
C:/raylib/w64devkit/bin/mingw32-make.exe RAYLIB_PATH=C:/raylib/raylib PROJECT_NAME=main OBJS=*.cpp
```

### Running the Game
```bash
./main.exe
```

Or press `F5` in VS Code for debug mode.

## 🐛 Debugging

The project includes VS Code debug configurations:
- **Debug Mode**: Full debugging with GDB
- **Run Mode**: Optimized release execution

Breakpoints and step-through debugging are fully supported.

## 🎯 Game Mechanics Deep Dive

### Smart Input Handling
- **Input Buffer Prevention**: `allow` flag prevents multiple direction changes per frame
- **180° Turn Prevention**: Can't reverse direction instantly (e.g., can't go left while moving right)
- **Unpause on Input**: Any arrow key starts/resumes the game

### Memory Optimization
- Images loaded to CPU → Converted to GPU textures → CPU memory freed
- Sounds loaded once, played multiple times
- Proper cleanup in destructors prevents memory leaks

### Timing System
- **Frame-Independent**: Uses time-based updates (0.2s intervals)
- **Consistent Speed**: Runs at same speed on all systems
- **60 FPS Rendering**: Smooth visual experience

## 📝 Code Highlights

### Helper Functions
- `pairInDeque()`: Efficiently checks coordinate existence in snake body
- `eventTriggered()`: Time-based event system for consistent gameplay
- `generateRandomPosition()`: Smart food placement algorithm

### Cultural Touch
Variable names use Hindi/Urdu words:
- `naag` - Snake (नाग)
- `bhojan` - Food (भोजन)
- `khel` - Game (खेल)

## 🔧 Customization

Want to modify the game? Here are some easy tweaks:

```cpp
// Change snake speed (line 23)
eventTriggered(0.2)  // 0.1 = faster, 0.3 = slower

// Change grid size (line 6)
int cellCount = 25;  // Try 20 or 30

// Change colors (lines 9-10)
Color color1 = {173, 204, 96, 255};  // Background
Color color2 = {43, 51, 24, 255};    // Snake
```

## 🐞 Known Issues

None currently reported. Game is stable and fully functional.

## 🤝 Contributing

This is a personal learning project, but suggestions and improvements are welcome!

## 📜 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

**Prem Bhugra**  
IIT Delhi

## 🙏 Acknowledgments

- [Raylib](https://www.raylib.com/) - Amazing graphics library
- Classic Nokia Snake - Original inspiration
- Retro gaming community

## 📚 Learning Resources

If you're learning from this project, check out:
- [Raylib Cheatsheet](https://www.raylib.com/cheatsheet/cheatsheet.html)
- [C++ STL Documentation](https://en.cppreference.com/)
- Game development fundamentals

---

**Enjoy the game! 🐍🎮**

*Press any arrow key to start your journey...*
