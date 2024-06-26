Backup existing config if required.

```sh
# Remove config folder if exists.
rm -rf ~/.config/nvim

# Link nvim config
ln -s ~/dotfiles/nvim ~/.config/nvim
```

## Install nerd fonts to make sure status line icons work

On MacOS

* Install nerd fonts

```sh
bash $DOTFILES/macos/install_nerd_fonts.sh
```

* Select the nerd font such as "Fira Code Nerd Font" in your terminal (e.g. iterm2)
