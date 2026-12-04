# Neon Wave V1

A small original neon wave arcade game built with HTML, CSS, and JavaScript. No dependencies or copied art.

## Play online

[Play Neon Wave in your browser](https://raw.githack.com/berdlebrabis/vidjagame/main/index.html). If the preview shows a notice, choose **Open the page**, then click **Start game**.

## Run

Download or clone this repository, then open `index.html` in a modern browser. Keep `index.html`, `style.css`, and `script.js` together in the same folder. No server or installation required.

## Controls

- Hold **Space**, mouse button, or touch on the game area to move diagonally up.
- Release to move diagonally down.
- Press **R** or click **Restart** to start again.

Avoid the purple obstacles and top/bottom walls. Your score increases as you survive. Best score is stored locally when supported.

## Peer verification

Doel verified the restart and input fix. Restarting during a run now cancels the previous animation loop before starting a new one. Keyboard and pointer input are tracked independently so releasing one control leaves the other active if it is still held.

[Restart and input fix](https://github.com/berdlebrabis/vidjagame/commit/c12a8a14f41b8256896bc7ad7ad8702e7eae0274)
