# Journey of Voyager

A first-person space shooter that runs in your browser. You sit at the controls of the Voyager spacecraft and shoot down incoming meteors on a journey from Mars to deep space.

Written in C++ with [raylib](https://www.raylib.com/) and compiled to WebAssembly with [Emscripten](https://emscripten.org/).

## The Story

Voyager left Earth long ago, bound for the far end of the universe. It was never meant to come back.

The road ahead is not empty. Meteors drift across its path, and a single spacecraft cannot dodge them on its own. That is where you come in: from millions of kilometres away, you remotely pilot Voyager through space and protect it from everything coming its way.

Past the red deserts of Mars, the storms of Jupiter, the rings of Saturn and the cold blue worlds of Uranus and Neptune lies open space, where no one has gone before and the meteors never stop. Keep Voyager alive for as long as you can.

## Gameplay

* **Six levels:** Mars, Jupiter, Saturn, Uranus, Neptune and Deep Space. Meteors get faster and are worth more points the further you go. Deep Space is endless.
* **Hull health:** every meteor that reaches the cockpit damages the ship. At zero health the mission is over.
* **Repairs:** shoot a health package to recover health. Clearing a level also restores some.
* **Leaderboard:** the top 10 scores are saved in your browser.

## Controls

| Input | Action |
| --- | --- |
| Mouse | Aim the crosshair |
| Left click | Fire the twin lasers |
| `P` or `Esc` | Pause and resume |
| `Space` | Skip the intro |
| `M` | Mute and unmute |
| `Enter` | Submit your name to the leaderboard |
| **Fullscreen** button | Play in fullscreen |

In fullscreen, `Esc` leaves fullscreen and the game pauses.

A mouse and keyboard are recommended.

## Running It Locally

The game has to be served over HTTP. Opening `index.html` directly from disk will not work.

```bash
git clone https://github.com/arafay235/journey-of-voyager.git
cd journey-of-voyager
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

| File | Contents |
| --- | --- |
| `index.html` | The page that hosts and scales the game |
| `index.js` | Emscripten loader |
| `index.wasm` | The compiled game |
| `index.data` | Images, music, font and the starting leaderboard |
