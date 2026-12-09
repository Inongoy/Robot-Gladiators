# Robot Gladiators

A small browser game from my early learning days. You name a robot and fight three enemy robots in turn. Everything happens through browser pop-ups (prompt, confirm and alert boxes).

Play it here: https://inongoy.github.io/Robot-Gladiators/

## Why I built it

It was an early JavaScript exercise, first committed in August 2022. I used it to learn loops, functions, objects and arrays.

## How the game works

- You enter a name for your robot. You start with 100 health, 10 attack and 10 money.
- Each round you either FIGHT or SKIP. Skipping costs 10 money (it cannot go below 0).
- Damage is random. Yours is between your attack minus 3 and your attack. Enemy damage works the same way.
- Enemies start with 40 to 60 health. Winning a fight gives you 20 money.
- After each fight you can visit the shop. REFILL gives 20 health for 7 money. UPGRADE gives 6 attack for 7 money. LEAVE exits the shop.
- The enemies are Roborto, Amy Android and Robo Trumble. If you beat all three, your score is your money. If your health hits 0, the game ends.
- At the end you can choose to play again.

## Built with

HTML and JavaScript. There is no CSS and no libraries. My old README listed CSS, saving progress and picking starting stats, but none of those are in the code.

## Getting started

Use the link above, or run it locally. There is nothing to install.

```bash
git clone https://github.com/Inongoy/Robot-Gladiators.git
cd Robot-Gladiators
```

Then open `index.html` in a browser. The game starts as soon as the page loads, and game logs also show up in the browser console.

## Project structure

```
index.html          loads the script
assets/js/game.js   all of the game logic
```

## Known issues and next steps

- The game uses `window.prompt` for everything, so it is not very friendly. A real page with buttons would be better.
- The shop only accepts REFILL, UPGRADE or LEAVE in capitals or all lowercase. Anything else shows an error and asks again.
- Progress is not saved.
- Reloading the page restarts the game and asks for a name again.
