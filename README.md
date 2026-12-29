# ROBOHANOI
it is the 3D Visualizer for tower of an hanoi
# 🤖 RoboHanoi – Intelligent Robotic Object Transfer Simulator

**RoboHanoi** is an interactive robotic simulation project based on the classic Tower of Hanoi problem. It demonstrates how recursion, iteration, stacks, and algorithmic problem-solving can be implemented using C programming and integrated with modern web technologies.

The project simulates a robotic arm that transfers objects between three platforms while following the Tower of Hanoi rules. Users can explore automatic recursive solutions, iterative solutions, and manual object transfers through an interactive 3D simulation.

## ✨ Key Features

### 1. Interactive 3D Robotic Arm Simulation
- Realistic virtual robotic arm with a magnetic pickup mechanism.
- Animated object pickup, lifting, movement and placement.
- Three platforms: Source (A), Auxiliary (B) and Destination (C).
- Visual representation of object transfers.
- Smooth robotic movement with adjustable animation speed.

### 2. Recursive Algorithm
- Implements the recursive Tower of Hanoi algorithm using C.
- Demonstrates function calls and recursive execution.
- Visualizes the recursion tree.
- Displays the active recursive call stack.
- Highlights current, waiting, completed and pending recursive calls.

### 3. Iterative Algorithm
- Implements an iterative solution without recursive function calls.
- Demonstrates cyclic movement between platform pairs.
- Compares iterative and recursive approaches.
- Produces the same optimal sequence of transfers.

### 4. Manual Mode
- Allows users to control object transfers manually.
- Select a source and destination platform.
- Validates every transfer before execution.
- Prevents larger objects from being placed on smaller objects.
- Displays error messages for invalid moves.

### 5. Algorithm Comparison
- Compares recursive and iterative solutions.
- Executes both algorithms on separate boards.
- Displays the minimum number of transfers.
- Demonstrates how different approaches solve the same problem.

### 6. Dynamic Object Configuration
- Supports 1 to 8 objects.
- Allows users to increase or decrease the number of objects.
- Automatically calculates the minimum transfers required.
- Resets the simulation when configurations change.

### 7. Playback Controls
- Run and pause automatic simulation.
- Execute individual transfers using Step.
- Resume paused simulations.
- Reset and replay the complete solution.
- Adjustable playback speed with 4× and 8× options.

### 8. Algorithm Visualization
- Interactive recursion tree.
- Live call-stack visualization.
- Platform stack representation.
- Current move instructions.
- Real-time transfer counter and minimum move calculation.

### 9. Offline Web Application
- Works directly in modern web browsers.
- No internet connection required after opening the application.
- No backend server or database required.
- Includes WebAssembly for executing the C algorithm in the browser.
- Provides a 2D canvas fallback when WebGL is unavailable.

### 10. Automated Testing
- Built-in C testing system.
- Verifies recursive and iterative algorithms.
- Checks legal object transfers.
- Validates minimum transfer counts.
- Tests stack order and recursive call relationships.
- Includes manual move validation tests.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| C (C11) | Core algorithms and simulation logic |
| HTML5 | Web application structure |
| CSS3 | Interface styling and responsive design |
| JavaScript (ES6) | User interaction and simulation control |
| Three.js | 3D robotic arm and object visualization |
| WebAssembly (WASM) | Executes C code inside the browser |
| SVG | Recursion tree and interface graphics |
| Canvas API | 2D visualization fallback |
| Python 3 | Optional WebAssembly build automation |
| Zig Compiler | Compiling C code into WebAssembly |
| GCC | Compiling and running the standalone C application |

## 🧠 Data Structures and Algorithms

This project demonstrates important Data Structures and Algorithms concepts:

- **Stack:** Manages objects placed on the three platforms.
- **Arrays:** Stores object positions and platform information.
- **Recursion:** Solves the Tower of Hanoi problem through repeated function calls.
- **Iteration:** Solves the problem using repeated legal transfers.
- **Binary Tree:** Represents recursive function calls.
- **Greedy Approach:** Selects legal object movements in the iterative solution.
- **Algorithm Analysis:** Compares time and space complexity of recursive and iterative approaches.

## ⚙️ Mathematical Logic

The minimum number of transfers required to solve the Tower of Hanoi problem is:

**T(n) = 2T(n−1) + 1**

The final formula is:

**T(n) = 2ⁿ − 1**

| Number of Objects | Minimum Transfers |
|---|---:|
| 1 | 1 |
| 2 | 3 |
| 3 | 7 |
| 4 | 15 |
| 5 | 31 |
| 6 | 63 |
| 7 | 127 |
| 8 | 255 |

## 📊 Algorithm Complexity

| Complexity | Recursive | Iterative |
|---|---|---|
| Time Complexity | O(2ⁿ) | O(2ⁿ) |
| Auxiliary Space | O(n) | O(1) |
| Transfer Count | 2ⁿ − 1 | 2ⁿ − 1 |

## 🚀 How to Run the Project

### Run the Web Application

1. Clone or download the repository.
2. Extract the project files.
3. Open `RoboHanoi.html` in Chrome, Edge or Firefox.
4. Select the number of objects.
5. Choose Recursive, Iterative or Manual mode.
6. Start exploring the robotic simulation.

**No server, compiler or internet connection is required to run the supplied HTML application.**

### Run the C Console Application

Compile using GCC:

```bash
gcc -std=c11 -Wall -Wextra robohanoi.c -o robo.exe
```

Run:

```bash
.\robo.exe
```

Run automated tests:

```bash
.\robo.exe --test
```

## 🎯 Project Objectives

- To understand recursion and iteration through practical implementation.
- To demonstrate stack operations and binary tree concepts.
- To visualize the Tower of Hanoi algorithm using robotic simulation.
- To compare recursive and iterative problem-solving techniques.
- To integrate C programming with modern web technologies.
- To make Data Structures and Algorithms concepts interactive and understandable.

## 🔮 Future Enhancements

- Integration with physical robotic hardware.
- Voice-controlled object transfers.
- Additional robotic movement patterns.
- Advanced algorithm visualization.
- Customizable robotic arm designs.
- More interactive educational challenges.

## ⚠️ Disclaimer

RoboHanoi is an educational software simulation. The robotic arm is virtual and does not control physical hardware or certify real-world robotic movements.

## 👩‍💻 Developer

Developed as an MCA Data Structures and Algorithms mini project to demonstrate the practical application of recursion, iteration, stacks, algorithm analysis and robotic simulation.

**RoboHanoi – Where Algorithms Meet Robotics!** 🤖

⭐ If you find this project interesting, don't forget to star the repository!
