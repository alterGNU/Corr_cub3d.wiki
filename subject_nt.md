# 42 Subject: Cub3d

- **Using ray-casting, make a dynamic view inside a maze, where you will have to find your way**

## Instructions
- ✅ Pass Norminette
- ✅ Pass Funcheck and Valgrind (No segfault, bus error, double free ...etc...)
- ✅ Compil with `cc -Wall -Wextra -Werror` flags
- ✅ Copy Libft into a folder and add the libft's Makefile to cub3d Makefile rules.
- ✅ Valid Makefile
    - $(NAME) --> `cub3D`
    - all
    - clean
    - fclean
    - re
    - bonus
- ✅ Bonus part
    - Own Makefile rules.
    - Add all various headers, libraries and functions not allowed in the main/mandatory part.
    - files should be name with `_bonus.{c/h}` suffixes.

## Mandatory Part
- **Compilation**
    - `cc -Wall -Wextra -Werror *.c -I */*.h -o cub3d -lm && ./cub3d *.cub` : `.cub` extension pass as arg.

- **Features**
    - ✅ Display different wall textures that vary depending on which side the wall is facing (N/E/S/W).
    - ✅ Different Floor and Ceiling Colors
- **Windows**
    - ✅ ⬅️  Move camera left
    - ✅ ➡️  Move camera right
    - ✅ [ESCAPE] : Close window and quit program.

## External functions:
- open
- close
- read
- write
- printf
- malloc
- free
- perror
- strerror
- exit
- gettimeofday
