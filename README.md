# Arnouba's Birthday World

A tiny 3D storybook-game in the browser built with **Three.js**, **GSAP**, and **Vite**. The player follows a cute rabbit through a magical hallway, chooses between two doors, and reaches a pink birthday party made just for her.

## Features
- Cute low-poly / soft-toy 3D visual style
- Multiple 3D scenes and models
- GSAP-driven animations
- Audio and interactive story/game logic
- Narrative and design docs (`design.md`, `scenario*.md`)
- Playwright available for browser testing

## Tech Stack
- JavaScript (ES modules), HTML, CSS
- Vite 7
- Three.js 0.180
- GSAP 3.13
- Playwright (dev dependency)

## Project Structure
~~~
borthday/
├── public/
├── src/
│   ├── audio/
│   ├── game/
│   ├── models/
│   ├── scenes/
│   ├── config.js
│   ├── main.js
│   └── style.css
├── 3D models/
├── design.md
├── scenario.md  scenario2.md  scenario3.md
└── package.json
~~~

## Getting Started

### Prerequisites
- Node.js and npm

### Run
~~~bash
npm install
npm run dev
~~~

### Build
~~~bash
npm run build
npm run preview
~~~

## Author
**Amir El Ouni (AMIROUNI)** — [GitHub](https://github.com/AMIROUNI)
