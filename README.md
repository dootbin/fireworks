# Fireworks

A mesmerizing HTML5 Canvas fireworks animation that creates realistic firework displays with particle effects, smoke trails, and interactive mouse controls.

## Features

- **Realistic Firework Physics**: Fireworks launch from the ground and explode with particle-based animations
- **Particle Trail Effects**: Both ascending fireworks and explosion particles leave visual trails
- **Smoke Effects**: Realistic smoke puffs appear at explosion points using image-based rendering
- **Interactive Controls**: Click and drag to launch fireworks at specific target locations
- **Auto-Launch Mode**: Automatic firework launches when not interacting
- **Dynamic Colors**: HSL-based color cycling creates a variety of vibrant firework colors
- **Full-Screen Canvas**: Automatically adapts to browser viewport size
- **Pulsating Targets**: Visual target indicators show where fireworks will explode

## Tech Stack

- **HTML5 Canvas**: Core rendering technology
- **Vanilla JavaScript**: No external dependencies
- **CSS3**: Minimal styling for full-screen display

## Demo

Simply open `fireworks.html` in any modern web browser to see the animation in action.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/fireworks.git
   cd fireworks
   ```

2. Open `fireworks.html` in your web browser, or serve it using a local web server:
   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Node.js
   npx serve .
   ```

3. Navigate to `http://localhost:8000/fireworks.html`

## Usage

- **Automatic Mode**: Just watch! Fireworks launch automatically every 80 animation frames
- **Interactive Mode**: Click and hold anywhere on the canvas to launch fireworks toward your cursor position
- **Mouse Movement**: While holding the mouse button, move to change the target location

## Project Structure

```
fireworks/
├── fireworks.html      # Main HTML entry point
├── css/
│   └── fireworks.css   # Canvas and body styling
├── js/
│   └── fireworks.js    # Core animation logic and particle systems
├── smokeImages/
│   └── smoke.png       # Smoke particle texture
├── .gitignore
└── README.md
```

## How It Works

The animation uses three main particle systems:

1. **Firework**: The ascending projectile that travels from launch point to target
2. **ExplosionParticle**: 80 particles created when a firework reaches its target, with gravity and friction effects
3. **SmokePuff**: Semi-transparent smoke images rendered at explosion points

The `heartBeat()` function runs via `requestAnimationFrame` for smooth 60fps animation, using composite operations to create trail effects.

## Browser Support

Works in all modern browsers that support HTML5 Canvas:
- Chrome
- Firefox
- Safari
- Edge

## License

This project is open source and available for personal and educational use.
