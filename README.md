# 🌍 Earth Game (Sputnik Game)

[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Vite](https://img.shields.io/badge/Vite-7.1.7-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Matter.js](https://img.shields.io/badge/Matter.js-0.17.1-EE4035?logo=javascript&logoColor=white)](https://brm.io/matter-js/)

A physics-based orbital merging game inspired by the popular Suika Game (Watermelon Game), but with a celestial twist!

**🚀 [Play Live Demo](https://earth-game-mu.vercel.app/)**

---

## 🛰️ Game Overview

In **Earth Game**, you launch various celestial bodies into orbit around a central gravity source. When two celestial bodies of the same type collide, they merge into a larger, more massive planet. The goal is to manage the orbital space and create the largest planets possible without overloading the system.

### Key Mechanics
- **Central Gravity**: A powerful gravitational pull at the center of the screen dictates the movement of all orbital bodies.
- **Drag & Shoot**: Intuitive controls to aim and launch planets into the orbital field.
- **Physics-Driven**: Powered by `matter-js` for realistic collisions and orbital dynamics.
- **Evolution Chain**: Planets evolve through 5 stages of growth.

---

## 🛠️ Tech Stack

- **Core**: Vanilla JavaScript (ESM)
- **Physics Engine**: [Matter.js](https://brm.io/matter-js/)
- **Bundler**: [Vite](https://vitejs.dev/)
- **Styling**: CSS3

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (Latest LTS recommended)
- [pnpm](https://pnpm.io/) (Recommended) or npm/yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/seungpyo/Earth-game.git
   cd Earth-game
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Start the development server:
   ```bash
   pnpm dev
   ```

4. Build for production:
   ```bash
   pnpm build
   ```

---

## 🎮 How to Play

1. **Aim**: Click and drag on the current planet to set the launch direction and power.
2. **Launch**: Release the mouse button to shoot the planet into orbit.
3. **Merge**: Match identical planets to evolve them into the next stage.
4. **Strategize**: Use the central gravity to your advantage to loop planets around for perfect collisions.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 👨‍💻 Author

**seungpyo**
- Website: [https://earth-game-mu.vercel.app/](https://earth-game-mu.vercel.app/)
