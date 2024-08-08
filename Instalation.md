# # Instalation

Follow these steps to install my Neovim setup:

1. Clone Repository!

  It's very Easy!
  First check if you have created the __"nvim"__ folder within `~/.config/` next:

  Execute the command in your terminal for the clone repository:   
  ```
    git clone https://github.com/JorgeSlime/SlimeVim-LSP.git && mv ./SlimeVim-LSP/* ~/.config/nvim/ && cd ~/.config/nvim/ && nvim init.lua
  ```
   __And Ready!!__


Don't forget check the requeriments.

## Requirements ⚡️ 

- Neovim >= **0.9.5** 
- Git >= **2.19.0** (for partial clones support)
- a [Nerd Font](https://www.nerdfonts.com/) **_(optional)_**
- GCC >=**13.2.1** (for compile your programs in C++ 17 onwars)
- Nodejs >= **0.7.2**


## Basic Configurations

Dado que estamos tranajando con el gestor de paquetes Lazy podemos revisar el la ruta `~config/nvim/lua/plugged/`  en esa ruta se puede modificar todos y cada uno de los plugins o añadir mas a gusto 