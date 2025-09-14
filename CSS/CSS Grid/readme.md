🟢 CSS Flexbox (Flexible Box Layout)
🔧 What is it?
Flexbox is used to arrange items in a single row or column, and control how they grow, shrink, or align, even if their sizes are unknown or dynamic.

📦 Imagine:
You have a row of boxes (divs) and you want them to:
✅ Space themselves evenly
✅ Stay in one line or wrap if screen is small
✅ Center themselves easily

🔥 When to Use Flexbox:
✅ Align items in a row or column
✅ Create navbar, buttons in a row, cards layout
✅ You care about 1D layout (either row OR column)

🟣 CSS Grid (Grid Layout)
🔧 What is it?
CSS Grid is used for two-dimensional layouts, meaning you can control rows and columns at the same time.

📦 Imagine:
You want to create a table-like structure or a complex page layout with both rows and columns, like:
| Header       |
| Sidebar | Main Content |
| Footer       |

🔥 When to Use Grid:
✅ You need rows and columns control
✅ Create page layouts, image galleries, dashboards
✅ You care about 2D layout

| Feature     | Flexbox (1D)                       | Grid (2D)                              |
| ----------- | ---------------------------------- | -------------------------------------- |
| Layout Type | Row or Column only                 | Rows & Columns both                    |
| Best For    | Navbars, Buttons, simple alignment | Full page layout, complex grids        |
| Control     | Space & alignment in one direction | Precise grid placement both directions |

💡 Conclusion:
✔ Use Flexbox for simpler, one-direction layouts
✔ Use Grid for more structured, complex, multi-directional layouts


🟣 Grid Row & Column, Start & End
In CSS Grid, your layout is divided into rows (horizontal lines) and columns (vertical lines).
Start and End basically tell where an item should begin and end within that grid.

📐 Imagine this Grid:
Grid Lines:

| 1 |   | 2 |   | 3 |   | 4 |
-------------------------------
|   |   |   |   |   |   |   |
-------------------------------
|   |   |   |   |   |   |   |
-------------------------------

Columns lines are numbered 1, 2, 3, 4...

Similarly, Row lines are numbered top to bottom:
Row Lines:

---- 1 ----
---- 2 ----
---- 3 ----

🔧 grid-column-start, grid-column-end
These control where the item starts and ends horizontally (left to right).
🔧 grid-row-start, grid-row-end
These control where the item starts and ends vertically (top to bottom).