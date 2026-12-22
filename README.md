# Entropy

A password strength visualizer. It estimates how many guesses a password would survive and how long that takes at three attack speeds.

![Entropy scoring a sample password](docs/screenshot.png)

## What it does

- Calculates bits of entropy from length and character pool as you type
- Lowers the score for common passwords, repeated characters and runs like `abc` or `123`
- Shows average crack time for throttled online, slow-hash offline and GPU attacks
- Runs locally, so the password never leaves the page

## Limits

The score assumes a brute-force search. A phrase made of dictionary words is easier to guess than its number suggests, so treat this as a teaching tool.

## Run it

Open `index.html` in a browser. There is nothing to install or build.
