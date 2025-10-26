# 🌌 Radial Burst Visualization — Custom D3.js Design

This project presents a **custom radial burst visualization** created using **D3.js (v7)**.  
It transforms multidimensional data into a visually striking starburst pattern — designed as a **museum exhibit visualization** that combines artistic and analytical storytelling.

The goal is to create a **visually engaging and data-rich piece** that communicates relationships and magnitudes through color, direction, and distance.

![Radial Burst Visualization](favicon.png)

---

## 🎨 Overview

The **Radial Burst Visualization** transforms dataset attributes into a set of radiating lines (or “rays”) extending from a central point.  
Each line encodes multiple data attributes using:

- **Angle** → categorical grouping or identity  
- **Length** → quantitative measure (e.g., magnitude, size, or count)  
- **Color** → attribute intensity or category  

This visualization style blends **data art** and **information design**, encouraging museum visitors to explore complex data through form and color.

---

## 🧠 Design Concept

Each data point is represented as a line extending outward from the center.  
The visualization encodes three dimensions of information:

| Visual Element | Data Attribute | Description |
|----------------|----------------|--------------|
| **Angle** | Categorical variable | Determines the direction of each line |
| **Length** | Quantitative variable | Indicates numerical magnitude |
| **Color** | Attribute or category | Represents grouping or value intensity |

This creates a symmetric, radial visual that feels both scientific and artistic — resembling an explosion, a starburst, or a sunburst of data.

---

## 🧩 Custom Visualization Type

**Category:** *Novel Visualization*

This design does not replicate any standard chart type (e.g., bar, line, scatterplot).  
It combines geometric symmetry and visual abstraction to communicate data intuitively — falling under the **“Novel”** category of custom visualization design.

---

## ⚙️ Implementation Details

### Built With
- **D3.js v7** — Data visualization library for drawing and animating SVG elements  
- **JavaScript (ES6)** — Logic and data binding  
- **HTML / CSS** — Layout and styling  

### Core Steps
1. Load and parse the dataset.  
2. Map data attributes to angular, radial, and color dimensions.  
3. Generate SVG lines radiating from the center using polar coordinates.  
4. Apply D3 transitions for animation and smooth updates.  
5. Add interactivity (hover, filter, or rotation if desired).  

Example snippet:
```js
const lines = svg.selectAll("line")
  .data(data)
  .enter()
  .append("line")
  .attr("x1", 0)
  .attr("y1", 0)
  .attr("x2", d => Math.cos(d.angle) * d.length)
  .attr("y2", d => Math.sin(d.angle) * d.length)
  .attr("stroke", d => colorScale(d.value))
  .attr("stroke-width", 1.2)
  .attr("opacity", 0.9);
```

---

## 🖼️ Design Rationale

The **Radial Burst Visualization** is intended for **museum audiences** — blending aesthetics and information.  
The design prioritizes:
- **Symmetry** and **color harmony** for visual appeal  
- **Dense data representation** without clutter  
- **Motion and variation** for engagement  

This visualization encourages viewers to interpret patterns such as density, symmetry, and variation through the lens of art and science.

---

## 🖋️ Author Notes

- Developed as part of a creative D3.js exploration into **nontraditional data visualization**.  
- Combines **polar coordinate systems**, **color theory**, and **transition design**.  
- Designed for **museum and public display** contexts.

---

