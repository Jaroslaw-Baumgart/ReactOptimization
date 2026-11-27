
# React Optimization Playground

A small React and TypeScript project built to experiment with animations, state updates, and rendering performance.

The application generates falling triangles with randomized properties. A control panel allows the user to adjust the spawn rate, pause or resume triangle generation, and clear the screen.

The project serves as a learning playground rather than a finished application.

## Features

- Generate triangles with random colors, sizes, rotations, and falling speeds.
- Adjust the spawn interval between 10 and 1000 ms.
- Pause and resume triangle generation.
- Clear all triangles.
- Display the current number of triangles.
- Automatically remove triangles after they leave the viewport.

## Tech Stack

- React 19
- TypeScript
- Vite
- CSS

## Implementation

The application separates triangle generation, animation, and UI controls into individual components and custom hooks.

- `useTriangleGenerator` manages triangle creation and the spawn interval.
- `useTriangleAnimation` updates triangle positions using `requestAnimationFrame`.
- `FallingTriangles` connects the animation logic with React state and renders the triangles.
- `ControlPanel` manages user interactions.
- `triangleUtils` contains helper functions for generating randomized triangle properties.

The animation currently updates triangle positions through React state on each animation frame. This makes the project useful for exploring rendering overhead and testing alternative approaches.

## Screenshot

![Falling Triangles](screenshots/main.jpg)

## Running Locally

Clone the repository and install the dependencies:

```bash
git clone https://github.com/Jaroslaw-Baumgart/ReactOptimization.git
cd ReactOptimization
npm install
npm run dev
```

Open the local URL displayed by Vite.

## Project Status

This is an experimental learning project. The current implementation works, but it has not been benchmarked or systematically optimized.

Possible future improvements include:

- Measure rendering performance with React DevTools Profiler.
- Compare React state updates with `useRef` and direct DOM updates.
- Investigate unnecessary component renders.
- Improve animation timing and frame-rate consistency.
- Add tests for custom hooks and utility functions.

Further development is not currently scheduled.
