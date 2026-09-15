Endings are earned at the end of the game, which there are only 3 currently in game.

### Ending 1: Good Ending
This is earned after beating the game by earning $10.000 (or **check_Win()** returning True), which is the default win amount, which can be modified with [[Commands]]

### Ending 2: Bad Ending
This ending is earned after running out of money (or when check **money <= 0 runs** True)

### Ending 3: You Cheated Ending
This ending is by beating the game (**check_Win()** returning True) after modifying the game with a [command](Commands) that **invalidates your run**