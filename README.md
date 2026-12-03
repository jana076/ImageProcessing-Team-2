# Image Processing with Matrices (C++)

**Program:** Fuzetek Autumn Training 2026 — C++ Data Structures Module  
**Group:** Team 2 (Group 2) — Project 3  

---

## Project Overview
This project implements seven core image-processing operations in C++ using 3D `std::vector` matrices (`[height][width][channels]`) and PPM (P3) image files:
1. `convertToGrayscale` — Luminance-weighted RGB to single-channel grayscale conversion.
2. `flipHorizontal` — Left-to-right horizontal mirroring.
3. `flipVertical` — Top-to-bottom vertical mirroring.
4. `adjustBrightness` — Channel offset adjustment with `[0, 255]` clamping.
5. `adjustContrast` — Contrast scaling around midpoint `128` with `[0, 255]` clamping.
6. `applyBlur` — `3x3` box blur averaging filter over interior pixels.
7. `rotate90` — 90-degree clockwise rotation with transposed dimensions.

---

## Team Members & Task Distribution

| Role | Name | Assigned Tasks | Branch |
| :--- | :--- | :--- | :--- |
| **Team Leader** | Jana Mohamed Mahmoud | `applyBlur`, Integration, Code Review & Final Testing | `feature/jana-blur` |
| **Member** | Mohamed Yasser Mohamed | `rotate90` & Edge Cases Verification | `feature/mohamed-rotate` |
| **Member** | Renad Radwan Tony | `convertToGrayscale` & `adjustBrightness` | `feature/renad-grayscale-brightness` |
| **Member** | Rawda Ahmed Mohamed | `flipHorizontal` & `flipVertical` | `feature/rawda-flips` |
| **Member** | Tia George Michel | `adjustContrast` & Expected Output Verification | `feature/tia-contrast` |

---

## Build & Run
Compile without warnings using C++17:
```bash
g++ -std=c++17 -Wall -Wextra image_processing.cpp -o img && ./img
