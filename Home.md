# Ur5ChessBot

## Welcome
Welcome to the new and improved Ur5ChessBot Wiki. The original wiki by Jo Martin Slåtten for the Western University Of applied Science (HVL) you can find at [Jo Martin's original wiki page](https://github.com/jomartinsl/chess_with_ur5_robotarm/wiki).
You can also find [the old README](https://github.com/jomartinsl/chess_with_ur5_robotarm/blob/main/README.md) and [the old project](https://github.com/jomartinsl/chess_with_ur5_robotarm/tree/main) at [Jo Martin's webpage](https://github.com/jomartinsl).

This project performed by Martin Repvik Olsbø and Jobjørn Røkenes Myren for HVL is dedicated to further improve on the Ur5 chess playing program.
Our main goal for the project is to develop a graphical user interface (GUI) for the robot, to display settings and controls for the user.
We also have some sub goals to fix the remaining functionalities for the robot (en passent, piece capturing, castling, and pawn promotion), design some kind of safe grip to soften and steady the grip on each piece, and maybe create some kind of captured piece basket or board and layouts to store pieces that might need to be reused for pawn promotions.

This page will act as a documentation of our work where we are going to write down the process. If you wish to know more about how to use it, use the local [README](https://github.com/marols27/Ur5ChessBot/blob/main/README.md) page.


## Gripper

For the gripper design we planned some back and forth. We had ideas of some fork or hook like gripper claws, that would hook on to the socket of the chess piece, or som other edges on the different pieces. We also thought up some kind of part rubber part PLA grip, that would have the rubber (soft) part pointing towards the piece, and the PLA part as a supporting and socket for the rubber. This way we could make the contact sides of the gripper long and consistent, which made it into some kind of universal grip for all the pieces. This in turn made it so that we did not have to make different grip poses for each unique piece on the chess board.
We made the grip out of solid plastics PLA and rubber, but for the part of rubber it might also be even better to use some kind of sponge like material to grip the pieces with. This would make the grip able to pick up any piece shapes and in any rotation.
