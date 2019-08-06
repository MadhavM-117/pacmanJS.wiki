# Vision for the Pacman game

Pacman should move around eating ghosts and cherries and making sure he's not eaten by the ghosts.  
Avoid bombs at all costs.  
**First release:** Get the game going.  
**Second release:** Include multiple levels.  
**Bonus feature in the future:** Portals that let you teleport to other areas of the room!  

## What is needed?

For the Pacman game, there will be the following objects to instantiate:
- Pacman - Should change direction on keystroke, keep moving
- Ghosts - Should move towards pacman in the shortest path possible
- Path - Introduces the notion of a directed graph on screen
- Graph - Makes sense only if the screen is split into cells. Each cell should be a 1 (Wall) or a 0 (Ground)
- Goodies - Like cherries, that increase score
- Destructies - Like bombs, that kill

## The menu

Will also need a menu (Add more options if needed): 
- Start game
- Exit

## Stuff to learn ASAP

- To represent game objects
- To draw and animate said sprites over keyframes
- To manage multiple screens
- To detect collision of objects
