# C++ for Robotics — Learning in Public

Learning C++ with a robotics lens, following [learncpp.com](https://www.learncpp.com/) chapter by chapter.
Every concept gets a small exercise, and every few chapters gets a mini-project that applies it to something robotics-relevant (not just textbook examples).

I come from a MATLAB/Python robotics background (ROS2, motion planning, Isaac Lab)
and I'm building solid C++ fundamentals since it's the language most robotics stacks
(ROS2 core, real-time control, embedded) actually run on.

## Progress

| # | Topic (learncpp chapters) | Status | Mini-project |
|---|---|---|---|
| 01 | Fundamentals — variables, types, control flow | 🔲 | — |
| 02 | Functions & scope | 🔲 | — |
| 03 | Arrays, strings, pointers | 🔲 | — |
| 04 | OOP — classes, inheritance | 🔲 | `Robot` class: pose, velocity, `update()` |
| 05 | Memory — pointers, references, smart pointers | 🔲 | Custom linked-list based path buffer |
| 06 | STL — vectors, maps, queues | 🔲 | Simple A* pathfinder using `priority_queue` |
| 07 | Templates & generic programming | 🔲 | Generic sensor-data container |
| 08 | Concurrency — threads, mutexes | 🔲 | Simulated publisher/subscriber (mimics ROS2 node loop) |
| 09 | Capstone | 🔲 | Minimal ROS2 C++ node (publisher + subscriber) |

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

Each folder has its own README with what I learned and why it matters for robotics.

## Why this repo exists

I'm a Robotics Software & Research Engineer (MSc EE, University of Stuttgart / Fraunhofer IPA)
working mainly in ROS2, MoveIt2, and Isaac Lab. This repo tracks me building
production-relevant C++ skills on top of that background.
