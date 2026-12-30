# ❤️ LOVE --- Animated Heart Visualization with Python

```{=html}
<p align="center">
```
`<img src="love.gif" alt="Animated Love Heart" width="600">`{=html}
```{=html}
</p>
```
```{=html}
<h3 align="center">
```
A Mathematical Expression of Love, Visualized Through Python.
```{=html}
</h3>
```
```{=html}
<p align="center">
```
`<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">`{=html}
`<img src="https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">`{=html}
`<img src="https://img.shields.io/badge/Matplotlib-Data%20Visualization-11557C?style=for-the-badge" alt="Matplotlib">`{=html}
`<img src="https://img.shields.io/badge/Animation-GIF-FF4B6E?style=for-the-badge" alt="Animation">`{=html}
```{=html}
</p>
```

------------------------------------------------------------------------

## 🌹 About The Project

**LOVE --- Animated Heart Visualization** is a Python-based mathematical
visualization project that transforms mathematical equations into a
beautiful animated heart-shaped graph.

Using NumPy and Matplotlib, this project generates a dynamic heart curve
that changes continuously with time, creating a visual representation of
love through mathematics.

The animation features a red heart-shaped curve and a changing LOVE
counter, combining programming, mathematical concepts, and creative
visualization.

## ✨ Project Highlights

  Feature           Description
  ----------------- -----------------------------------------------
  ❤️ Heart Shape    Mathematical heart-shaped curve
  🎬 Animation      Dynamic animated visualization
  🔴 Red Curve      Red-colored graph
  ⏱️ LOVE Counter   Animated time display
  🎞️ GIF Export     Saves the animation as `love.gif`
  📐 Mathematics    Fractional powers and trigonometric functions

## 🖼️ Animation Preview

```{=html}
<p align="center">
```
`<img src="love.gif" alt="LOVE Animated Heart Graph" width="550">`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<i>`{=html}A changing mathematical curve, frame by frame.`</i>`{=html}
```{=html}
</p>
```
> **Note:** The animation preview will appear when `love.gif` is
> uploaded to the root directory of this repository.

------------------------------------------------------------------------

## 🧮 Mathematical Concept

The heart-shaped visualization is generated using a mathematical
expression involving fractional powers, square roots, and cosine
functions.

The main expression used in the animation is:

``` python
y = (x**(2/3)) + (0.9 * (3.3-x**2)**0.5) * np.cos(t*np.pi*x)
```

Where:

-   `x` represents the horizontal coordinate.
-   `y` represents the vertical coordinate.
-   `t` represents the animation parameter.
-   `np.cos()` generates the oscillating mathematical component.
-   The power `0.5` calculates the square-root component.

As the animation parameter changes, the curve is recalculated to create
the animated visualization.

------------------------------------------------------------------------

## 🛠️ Technologies & Libraries

### Python

The primary programming language used to develop the animation.

### NumPy

Used for numerical calculations and mathematical operations.

### Matplotlib

Used to create the graph, customize its appearance, and visualize the
mathematical curve.

### FuncAnimation

A Matplotlib animation utility used to update the graph over successive
frames.

------------------------------------------------------------------------

## 📋 Requirements

Before running the project, make sure you have:

-   Python 3.x
-   NumPy
-   Matplotlib
-   ImageMagick (for GIF export)

## ⚙️ Installation & Setup

### Step 1 --- Clone the Repository

``` bash
git clone YOUR_REPOSITORY_URL
```

### Step 2 --- Navigate to the Project Directory

``` bash
cd LOVE
```

### Step 3 --- Install Python Dependencies

``` bash
pip install numpy matplotlib
```

### Step 4 --- Install ImageMagick

ImageMagick is required for the GIF writer used by this project.

Download it from:

https://imagemagick.org/

### Step 5 --- Run the Project

``` bash
python main.py
```

The program will display the animation and save the generated GIF as:

``` text
love.gif
```

------------------------------------------------------------------------

## 📁 Repository Structure

``` text
LOVE/
│
├── main.py          # Main Python animation script
├── love.gif         # Generated heart animation
├── README.md        # Project documentation
└── LICENSE          # Project license (optional)
```

## 🎯 Learning Objectives

This project provides practical experience with:

-   Python programming and functions.
-   Numerical computation using NumPy.
-   Mathematical curve visualization.
-   Trigonometric functions.
-   Matplotlib plotting techniques.
-   Creating animations with `FuncAnimation`.
-   Exporting animations into GIF format.

## 🚀 Possible Future Improvements

-   Customizable heart colors.
-   Background customization.
-   Adjustable animation speed.
-   Personalized text inside the heart.
-   Interactive animation controls.
-   Additional mathematical heart patterns.

------------------------------------------------------------------------

## ❤️ The Meaning Behind The Code

```{=html}
<p align="center">
```
```{=html}
<h2>
```
LOVE IS MATHEMATICAL.
```{=html}
</h2>
```
```{=html}
<h3>
```
But its beauty is beyond calculation. ❤️
```{=html}
</h3>
```
```{=html}
</p>
```
A small Python project inspired by the beauty of mathematics and the
feeling of love.

------------------------------------------------------------------------

## 👨‍💻 Author

**Naeem Ahmed**

Computer Science Student \| Python Enthusiast

```{=html}
<p align="center">
```
`<strong>`{=html}Made with ❤️ using Python`</strong>`{=html}
```{=html}
</p>
```
