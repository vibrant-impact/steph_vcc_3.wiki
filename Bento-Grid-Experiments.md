# Bento Grid Experiments

The "Bento Grid" is a layout pattern inspired by the Japanese bento box. It uses a series of rectangular compartments of varying sizes to organize content into a cohesive dashboard.

## 🏗 Technical Implementation
In this lab, the Bento Grid is achieved using **CSS Grid**. 

### Class Naming Convention
Following the lab's naming standards, we use:
* `.bentoGridContainer`: The parent element defining the grid template areas.
* `.bentoGridItem`: The individual cells.
* `.featuredLargeItem`: A modifier class for items spanning multiple rows or columns.

### Example Structure
```css

.bentoGridContainer {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: minmax(100px, auto);
  gap: 1rem;
}

.featuredLargeItem {
  grid-column: span 2;
  grid-row: span 2;
}