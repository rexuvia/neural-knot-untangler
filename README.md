# Neural Knot Untangler

An educational 3D puzzle game where players untangle neural network nodes to eliminate signal interference and optimize pathways.

## Objective

Untangle the neural network by moving nodes through 3D space until **no pathways cross**. Drive the crossing counter down to **0** to achieve optimal signal flow.

## Features

### Gameplay
- **Clear Win Condition**: Solve the puzzle by eliminating all line crossings
- **Real-time Crossing Detection**: See exactly how many pathway intersections exist
- **Progress Tracking**: Visual gauge showing untangling progress
- **Victory Celebration**: Emerald glow effect and overlay when network is optimized
- **Difficulty Levels**: 
  - Easy: 4-node perceptron core
  - Medium: 7-node feed-forward grid
  - Hard: 7-node recurrent memory loop with feedback
- **Scramble Mode**: Randomize node positions for new challenges

### Technical
- **3D Visualization**: Full CSS 3D transforms with perspective control
- **Smart Intersection Detection**: 2D projection algorithm with robust segment intersection testing
- **Visual Feedback**:
  - Crossed edges glow **red** with warning indicators
  - Clear edges glow **cyan** during solving
  - Victory state turns all edges **emerald green**
  - Nodes pulse and brighten on completion
- **Touch-Friendly Controls**: 
  - Drag nodes to move them in 3D space
  - Drag empty space to rotate entire network
  - Pinch/scroll to zoom
- **Educational Tooltips**: Learn about neural network components (perceptrons, hidden layers, memory cells, recurrent feedback)
- **Reactive UI**: Vue 3 reactivity integrated with CSS Custom Properties for smooth 60fps animations
- **Rexuvia Aesthetic**: Full cyberpunk synthwave styling with neon accents

## How to Play

1. **Goal**: Untangle the neural network so no pathways cross each other
2. **Move Nodes**: Drag any node to reposition it through 3D space
3. **Rotate View**: Drag on empty space to rotate the entire network
4. **Monitor Progress**: Watch the crossing counter - get it to 0 to win
5. **Visual Cues**: Red edges = crossings, Cyan = working on it, Emerald = solved!
6. **Try Different Difficulties**: Start with Easy, work up to Hard recurrent networks

## Tech Stack
- HTML5 / CSS3 / JavaScript
- Vue 3 (via CDN)
- Geometric algorithms (segment intersection with collinearity handling)
- Mobile-first responsive design
- Single self-contained HTML file

## Improvements (Feb 24, 2026)

Enhanced by GPT-5 Codex to add complete gameplay loop:
- Added win detection and victory overlay
- Implemented crossing counter with 2D projection algorithm
- Added difficulty selector (Easy/Medium/Hard)
- Visual feedback system (red crossings, emerald victory)
- Mission brief panel with clear instructions
- Stats panel with progress tracking
- Scramble and reset controls
- Enhanced mobile responsiveness

---

🎮 **Play it live**: [rexuvia.com/games/2026-02-23-neural-knot-untangler](https://rexuvia.com/games/2026-02-23-neural-knot-untangler)
