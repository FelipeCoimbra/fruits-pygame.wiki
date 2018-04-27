# fruits-pygame
Worms-like game developed for the first bimester project of the ITA's object oriented programming course CES-22.

## Dependencies
This project depends on:
- [python3.6](python.org)
- [pygame](pygame.org)
- [numpy](pypi.org/project/numpy/)
- [nuitka](nuitka.net) (for compiling the executable)

## Make actions
- `make run`: Executes the python script of the game.
- `make mypy`: Runs the mypy static type checker into the codebase.
- `make install`: Install the `fruits` packages. Normally not necessary.

## How-to run the game
To run the game, simply use `make run` into the root of the repository, this will execute the
`fruits-game.py` script with the appropriate flags configured.

## Commands
- Use the arrow keys to move the selected fruit.
- Use `X` to enter launching mode.
- Use `ESC` to exit launching mode.
- Use `Q` to switch teams.
- Use `TAB` to switch fruits.
- Use `W` to go to the main menu.
