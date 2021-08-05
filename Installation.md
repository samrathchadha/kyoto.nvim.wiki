## Installation is NOT supported on windows.

### Pre-requisites
- Neovim v0.5 or above 
- A [nerd-font](https://github.com/ryanoasis/nerd-fonts) for your terminal
- Python 3.9 and the pynvim package installed via pip(optional)

## Installation
* Backup neovim folders(only if you have them)
```
mv ~/.config/nvim ~/.config/nvim.bak
mv ~/.local/share/nvim ~/.local/share/nvim.bak
```
* Install packer.nvim
```
git clone https://github.com/wbthomason/packer.nvim\
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim
```
* Clone the repository
```
git clone https://github.com/samrath2007/kyoto.nvim ~/.config/nvim
```
* Create config files
```
mkdir ~/.config/nvim/lua/kyotorc
touch ~/.config/nvim/lua/kyotorc/init.lua
```
* Install dependencies:
    * First open up neovim with the command below
        `nvim -c "lua require(\"pluginList\")"`
    * Then once neovim is open(press enter to dismiss errors if any) run:
        `:PackerInstall`

* Done!