There is an Osero game implemented using the libraries of the othero project. Although the size of the game board is currently 4x4, it will be extended.



# Game specification

- Dark and light disks are represented by 'x' and 'o', respectively.
- The row and column number begin from 0.


# Prerequisite

- Python(3 or higher) installed.
- One of your friends to play together.

# How to play

Decide which of you put a disk first, that is, put a dark disk. The other will put a light disk. Note that when the size of the board is 4x4, the dark player can always win.

Enter the following command to start the game.

```shell
git clone -b develop https://github.com/othero/othero.git
cd othero
python othero/game/p2p.py
```

Then, the prompt and a game board will appear. Type the position you want for a disk to put on by the form of `(row, col)` before pressing Enter.

For example, to put a disk in the first row and the second column, type as follows:

```shell
DARK> (0, 1)
```

