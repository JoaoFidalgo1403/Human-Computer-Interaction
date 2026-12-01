# Human-Computer Interaction: Selection in Dense Interfaces

Project for the **Human-Computer Interaction (IPM)** course at Instituto Superior Técnico, 2022/2023.

Our entry for **Bakeoff #2**, a competition between groups to design the fastest and most accurate way to pick one item out of a dense grid of 80 targets. Built with **p5.js**.

<p align="center">
  <img src="docs/interface.png" alt="The interface during a trial" width="900">
</p>
<p align="center"><em>The interface during a trial: the item to select ("Sweet Potato") is shown at the bottom.</em></p>

## Course Objectives

- Learn the principles and rules for designing interactive devices, systems and services
- Identify users, their tasks and their contexts of use
- Understand the limits of different technologies and interaction devices
- Follow an iterative, incremental design process
- Evaluate interfaces at different stages of development, using the right techniques for each context
- Balance the competing constraints of building interactive systems

## The Challenge

80 grocery items (fruit, vegetables, milks, yoghurts, juices, …) are shown as fixed-size circular targets, 2 cm wide, in an 8×10 grid. In each of 12 trials, the name of one item appears at the bottom of the screen and the user has to click it as fast as possible.

Each participant does the test twice, and designs are ranked by **average time per target**, with a penalty when accuracy drops below 95%. The grid size, target size and number of trials are fixed by the course. What each group controls is **how the targets are arranged and presented**.

## Our Design

- **Alphabetical layout:** items are sorted by name and laid out down pairs of columns, so the user can predict roughly where an item will be before looking for it.
- **Colour by first letter:** every starting letter has its own colour, so the eye can jump straight to the right block of the grid instead of reading labels one by one.
- **Large initial letter:** each target shows its first letter in bold above the full name, which makes the alphabetical order easy to follow at a glance.
- **Readable labels:** text is white or black depending on the background colour, and the darkest colours get a white outline so they stand out against the black background.

## Running

Open `index.html` in a browser, enter a student number and your screen's diagonal size in inches, and start the test. The app goes full screen and uses the screen size to keep the targets at exactly 2 cm on any display.

Because it loads `legendas.csv`, some browsers need the folder to be served rather than opened as a file:

```bash
python3 -m http.server
# then open http://localhost:8000
```

## Repository Structure

```
index.html     # Page setup and libraries
sketch.js      # Test logic: trials, layout, timing and results
target.js      # How each target is drawn (colours, letters, labels)
support.js     # Start screen (provided by the course)
ppi.js         # Converts screen size to pixels per cm (provided by the course)
legendas.csv   # The 80 item names
style.css      # Start screen styling
```
