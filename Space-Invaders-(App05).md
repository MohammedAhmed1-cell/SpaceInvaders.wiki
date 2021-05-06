Welcome to the SpaceInvaders wiki!

# Introduction

Hi, I have made a cult classic of game called space invaders, in where you have defeat the enemy ships and get the highest score. However if you get to 100 damage, then the game will be over. 

# Extra features

1. Kill 5 or more enemies every time, they will increase in speed.
2. A message box will appear and say how many enemies you have destroyed after you have taken 100 damage.

# Use Case Diagram
![](https://github.com/MohammedAhmed1-cell/SpaceInvaders/blob/master/SpaceInvaders/images/Use%20case%20diagram.png)

| Case | Specification | 
|:---:|-----|
| Player | With the ship you move left and right with the left and right arrow keys and the space key to shoot. |
| Shoot enemy | When you shoot an enemy ship it disappears and another enemy ship spawns. |
| Shoot 5 or more enemies | When you shoot 5 enemy ships every time, the speed of the enemies spawn faster. |
| Enemy hits player | When the enemy hits the player you gain 5 damage. |
| Enemy goes past player | When an enemy goes past the player you gain 10 damage. |
| 100 damage = death | When you hit 100 damage you lose and it will show a message showing that you have died and shows how many enemy ships you have killed. |

# Class Diagram
![](https://github.com/MohammedAhmed1-cell/SpaceInvaders/blob/master/SpaceInvaders/images/Class%20Diagram%201.png)
![](https://github.com/MohammedAhmed1-cell/SpaceInvaders/blob/master/SpaceInvaders/images/Class%20Diagram%202.png)


# Screenshots
# Behind the scenes
![](https://github.com/MohammedAhmed1-cell/SpaceInvaders/blob/master/SpaceInvaders/images/BTS.png)

# Start
![](https://github.com/MohammedAhmed1-cell/SpaceInvaders/blob/master/SpaceInvaders/images/Start.png)

# Middle
![](https://github.com/MohammedAhmed1-cell/SpaceInvaders/blob/master/SpaceInvaders/images/Middle.png)

# End
![](https://github.com/MohammedAhmed1-cell/SpaceInvaders/blob/master/SpaceInvaders/images/End.png)


# Blackbox testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 1 | Directions | Left arrow key | Move to the left | Player moves left |
| 2 | Directions | Right arrow key | Move to the right | Player moves right |
| 3 | Shooting | Space key | Ship shoots bullet | Player shoots bullets |
| 4 | Enemies | Kill > 5 enemies | Enemies spawn faster | After you kill 5 or more enemy ships, the enemies move faster making it more difficult |
| 5 | Game over | When the damage gets to 100 | Game is over | when you get to 100 damage a message box appears how many ships you have destroyed and saying press OK to restart | 
| 6 | Enemies | | | | When you get hit by an enemy, the damage is 5 and when the enemies get past you the damage is 10 |

# Evaluation

1. I could tweak the difficulty.
2. I have used less code.
3. A limitation is that I could code the directions for the up and right key (Possibility).