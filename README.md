# Evolutionary Game Theory - Prisoner's Dilemma Simulator

An interactive web-based simulator for exploring evolutionary dynamics in the spatial Prisoner's Dilemma. Watch cooperation and defection evolve on a 50×50 grid as strategies compete through simple imitation rules.

![Evolutionary Game Theory](https://img.shields.io/badge/Game_Theory-Evolutionary-00d4ff)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-ff006e)
![Pure JavaScript](https://img.shields.io/badge/Built_With-Vanilla_JS-00d4ff)

## 🎮 Live Demo

Visit the simulator: [GitHub Pages URL will be here]

## 🌟 Features

### Interactive Simulation
- **50×50 Grid**: 2,500 agents playing the Prisoner's Dilemma with their neighbors
- **Real-Time Evolution**: Watch strategies evolve as agents imitate their most successful neighbors
- **Manual Intervention**: Click any cell to toggle between Cooperator and Defector
- **Adjustable Speed**: Control evolution speed from 1 to 20 generations per second

### Visual Analytics
- **Live Statistics**: Track generation count, cooperator %, and defector %
- **Progress Bar**: Visual representation of population distribution
- **Color-Coded Grid**: Blue for cooperators, pink for defectors
- **Smooth Animations**: Responsive UI with modern design

### Educational Content
- **Comprehensive Tutorial**: Learn about evolutionary game theory, Nash equilibrium, and ESS
- **6 Guided Experiments**: Invasion tests, fortress tests, pattern dynamics, and more
- **Payoff Matrix Explanation**: Understand the incentive structure
- **Real-World Applications**: Connect theory to climate change, arms races, and social cooperation

## 🧬 How It Works

### The Prisoner's Dilemma

Each cell plays the Prisoner's Dilemma with its 8 neighbors using this payoff matrix:

|                | Opponent Cooperates | Opponent Defects |
|----------------|---------------------|------------------|
| **Cooperate**  | 3 points each       | 0 (you), 5 (them)|
| **Defect**     | 5 (you), 0 (them)   | 1 point each     |

### Evolution Algorithm

Each generation follows these steps:

1. **Score Calculation**: Each cell plays with its 8 neighbors and accumulates points
2. **Imitation**: Create a NEW grid where each cell copies the strategy of whoever scored highest (self or neighbors)
3. **Update**: Replace the old grid with the new grid

**Critical Detail**: The algorithm creates a new grid each generation rather than mutating in place. This ensures all cells update simultaneously based on the same generation's state.

### Spatial Dynamics

- **Grid Topology**: 50×50 torus (wraps around at edges)
- **Neighborhood**: Moore neighborhood (8 adjacent cells)
- **Initial Conditions**: Random 50/50 distribution of strategies
- **Boundary Effects**: Spatial structure creates clustering and local competition

## 🚀 Getting Started

### Running Locally

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/winterterm20project.git
   cd winterterm20project
   ```

2. **Open in browser**:
   ```bash
   # Simply open index.html in your web browser
   # No build process or dependencies required!

   # On macOS:
   open index.html

   # On Linux:
   xdg-open index.html

   # On Windows:
   start index.html
   ```

3. **Or use a local server** (recommended for best performance):
   ```bash
   # Python 3
   python -m http.server 8000

   # Python 2
   python -m SimpleHTTPServer 8000

   # Node.js (with npx)
   npx http-server
   ```

   Then visit `http://localhost:8000` in your browser.

### Deploying to GitHub Pages

1. **Enable GitHub Pages**:
   - Go to your repository settings
   - Navigate to "Pages" section
   - Select source: "Deploy from a branch"
   - Choose branch: `main` (or your default branch)
   - Folder: `/root`
   - Click "Save"

2. **Wait for deployment**:
   - GitHub will automatically build and deploy your site
   - Visit `https://yourusername.github.io/winterterm20project/`

3. **Update README**:
   - Replace the demo link above with your actual GitHub Pages URL

## 📚 File Structure

```
winterterm20project/
├── index.html                      # Landing page
├── evolutionary-game-theory.html   # Main simulator
├── tutorial.html                   # Educational content
└── README.md                       # Documentation
```

All files are standalone HTML with embedded CSS and JavaScript. No build process or external dependencies required!

## 🎓 Educational Applications

This simulator is perfect for:

### Teaching
- **Game Theory Courses**: Visualize Nash equilibrium and evolutionary stability
- **Economics**: Demonstrate market competition and cooperation problems
- **Biology**: Illustrate evolution of altruism and spatial dynamics
- **Computer Science**: Show emergent behavior from simple rules

### Research
- **Parameter Exploration**: Experiment with different payoff matrices
- **Pattern Analysis**: Study spatial dynamics and clustering
- **Initial Conditions**: Test sensitivity to starting configurations
- **Equilibrium Discovery**: Find stable and unstable patterns

### Learning Objectives
Students will understand:
- The tension between individual and collective rationality
- How spatial structure affects evolutionary outcomes
- The concept of evolutionarily stable strategies (ESS)
- Why cooperation is fragile in social dilemmas
- Applications to real-world problems (climate change, arms races, etc.)

## 🔬 Suggested Experiments

1. **Invasion Test**: Can cooperators invade a defector population?
2. **Fortress Test**: Can cooperators defend against defector invasion?
3. **Stripe Patterns**: How do vertical/horizontal boundaries evolve?
4. **Random Chaos**: What emerges from random initial conditions?
5. **Checkerboard**: Test maximally unstable configurations
6. **Isolated Islands**: Can separated cooperator clusters survive?

See the tutorial page for detailed instructions on each experiment.

## 🎨 Design Philosophy

- **No Framework Bloat**: Pure HTML/CSS/JavaScript for simplicity and performance
- **Distinctive Design**: Unique fonts (Orbitron + Outfit) and color scheme
- **Dark Theme**: Easy on the eyes for extended simulation sessions
- **Responsive**: Works on desktop, tablet, and mobile devices
- **Accessible**: Clear labels, good contrast, keyboard-navigable controls

## 🛠️ Technical Details

### Technologies
- **HTML5 Canvas**: Grid rendering
- **Vanilla JavaScript**: Simulation logic
- **CSS3**: Animations and styling
- **Google Fonts**: Orbitron (headings) + Outfit (body text)

### Performance
- **Grid Size**: 50×50 (2,500 cells)
- **Rendering**: Optimized Canvas drawing
- **Speed Range**: 1-20 generations per second
- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge)

### Algorithm Complexity
- **Time per generation**: O(n²) where n = 50 (grid size)
- **Space complexity**: O(n²) for grid storage
- **Scalable**: Can easily adjust grid size by changing `GRID_SIZE` constant

## 📖 Further Reading

- **Robert Axelrod**: "The Evolution of Cooperation" (1984)
- **Martin Nowak**: "Evolutionary Dynamics" (2006)
- **Karl Sigmund**: "The Calculus of Selfishness" (2010)
- **Herbert Gintis**: "Game Theory Evolving" (2009)

## 🤝 Contributing

Contributions welcome! Some ideas:
- Add different payoff matrices
- Implement other game types (Hawk-Dove, Stag Hunt, etc.)
- Add mutation/noise to the evolution
- Implement different update rules (e.g., probabilistic imitation)
- Add data export for analysis
- Create visualization of score distributions

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

Inspired by the pioneering work of:
- John Maynard Smith (Evolutionary Game Theory)
- Robert Axelrod (Evolution of Cooperation)
- Martin Nowak (Spatial Games)

---

**Built with curiosity about cooperation and competition in complex systems** 🧬
