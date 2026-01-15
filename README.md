# Line-Based-4D-Printing
A web-based tool for the inverse design and forward prediction of line-based 4D-printed thermoplastics. This project implements the crystallinity-driven linear constitutive model proposed in the associated research paper for automatic shape optimization.

This tool is designed to demonstrate the **Mechanics-Guided Inverse Design Framework** proposed in the study.

## 🛠 Key Features

1.  **Forward Design:**
    Simulate the thermal shrinkage and bending deformation of line segments based on experimentally calibrated linear fitting data. Users can assemble segments with varying printing speeds (crystallinity levels) to preview the deformed shape.

2.  **Inverse Design:**
    Integrated optimization module. By inputting target geometric parameters (Length & Curvature), the algorithm automatically calculates the optimal sequence of printing parameters to match the prescribed shape.


## 🚀 Quick Start

This tool is implemented in pure HTML/JavaScript and requires **no installation**.

1.  Clone or download this repository.
2.  Open the `index.html` file directly in any modern web browser (e.g., Chrome, Edge, Safari, Firefox).
