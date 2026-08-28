# C++ for Robotics — Learning in Public

Learning C++ with a robotics lens, using two resources together:
- **[learncpp.com](https://www.learncpp.com/)** — for solid, in-depth C++ fundamentals
- **[The Construct — C++ for Robotics](https://www.theconstruct.ai/robotigniteacademy_learnros/ros-courses-library/cpp-for-robotics/)** — for applying those fundamentals directly to robot code (arrays for laser scans, robot classes, trajectory functions, etc.)

Every concept gets a small exercise, and every few chapters gets a mini-project that applies it to something robotics-relevant — not just textbook examples.

## Progress

| # | Topic | learncpp.com | The Construct | Status | Mini-project |
|---|---|---|---|---|---|
| 01 | Fundamentals — variables, types, control flow | Ch. 1–4 | Robot movement via conditional flowchart | 🟡 | — |
| 02 | Functions & scope | Ch. 5–6 | Trajectory function for robot path | 🔲 | — |
| 03 | Arrays, strings, pointers | Ch. 7, 9 | Laser beam array analysis with pointers | 🔲 | — |
| 04 | OOP — classes, inheritance | Ch. 14 | `rosbot_class.cpp` — RosBot navigation class | 🔲 | `Robot` class: pose, velocity, `update()` |
| 05 | Memory — pointers, references, smart pointers | Ch. 9, 22 | — | 🔲 | Custom linked-list based path buffer |
| 06 | STL — vectors, maps, queues | Ch. 16, 20 | — | 🔲 | Simple A* pathfinder using `priority_queue` |
| 07 | Templates & generic programming | Ch. 8, 26 | — | 🔲 | Generic sensor-data container |
| 08 | Concurrency — threads, mutexes | Ch. 27 | — | 🔲 | Simulated publisher/subscriber (mimics ROS2 node loop) |
| 09 | Capstone | — | — | 🔲 | Minimal ROS2 C++ node (publisher + subscriber) |

(Status: 🔲 not started · 🟡 in progress · ✅ done)

## Structure

```
cpp-for-robotics/
├── 01_fundamentals/
├── 02_functions/
├── 03_pointers_strings/
├── 04_oop_robot_class/
├── 05_memory_management/
├── 06_stl_pathfinding/
├── 07_templates/
├── 08_concurrency/
├── 09_capstone_ros2_node/
└── notes/           # short write-ups on what each chapter's concept
                      # actually maps to in real robotics code
```

Each folder has its own README with what I learned and why it matters for robotics, and notes which resource(s) the exercises came from.

## Why this repo exists

I'm a Robotics Software & Research Engineer (MSc EE, University of Stuttgart / Fraunhofer IPA) working mainly in ROS2, MoveIt2, and Isaac Lab. This repo tracks me building production-relevant C++ skills on top of that background.