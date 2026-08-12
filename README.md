# 2048 Game

A browser-based implementation of the classic **2048 puzzle game**, built with JavaScript.

The project focuses on game logic, keyboard interaction, state management, score calculation, and DOM updates.

## 🔗 Live Demo

[Play the Game](https://aamaltseva-sqwosh.github.io/js_2048_game/)

## 🛠 Technologies

* JavaScript
* HTML5
* SCSS
* DOM API
* Git & GitHub

## 🎮 Features

* Classic 4×4 2048 game board
* Keyboard controls using arrow keys
* Tile movement in all four directions
* Automatic merging of equal tiles
* Score calculation based on merged tiles
* Random generation of new `2` or `4` tiles
* Win state when the `2048` tile is reached
* Game over detection when no moves are available
* Start and Restart functionality
* Dynamic board updates in the browser

## 🧠 Game Logic

The core game logic is implemented in the `Game` class.

It manages:

* Current board state
* Player score
* Game status
* Tile movement
* Tile merging
* New tile generation
* Win and game-over conditions

The game supports the following actions:

```js
moveLeft();
moveRight();
moveUp();
moveDown();
```

Each move checks whether the board has changed before generating a new tile.

## ⌨️ Controls

Use the keyboard arrow keys to move the tiles:

* `↑` — move up
* `↓` — move down
* `←` — move left
* `→` — move right

Combine tiles with the same value to reach **2048**.

## 🚀 Getting Started

1. Clone the repository:

```bash
git clone https://github.com/aamaltseva-sqwosh/js_2048_game.git
```

2. Go to the project directory:

```bash
cd js_2048_game
```

3. Install dependencies:

```bash
npm install
```

4. Start the project:

```bash
npm start
```

## 👩‍💻 Author

**Anna Maltseva**

Front-End Developer focused on JavaScript, React and TypeScript.

[GitHub](https://github.com/aamaltseva-sqwosh)
