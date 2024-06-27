## Install `dotfiles`

### Enable github access

Generate ssh key
```
ssh-keygen -t ed25519 -C "you@gmail.com"
```

Add ssh key to your github account (https://github.com/settings/keys)
```
cat ~/.ssh/id_ed25519.pub
```

### Clone `dotfiles` repo

```
git clone git@github.com:punitsoni/dotfiles.git
```

## Setup minimal vim config

Quick and sane vim config that works everywhere without any plugins.

```
ln -s ~/dotfiles/vim/minimal_vimrc_no_plugins ~/.vimrc
```

## Setup `zsh`

Create `.zshrc` file in your home directory with following content.

```sh
# ---------------------------------- Setup ---------------------------------- #

# If not running in interactive mode; just return.
[ ! "echo $- | grep -q 'i'" ] && return

# Path to the configs directory.
export DOTFILES=$HOME/dotfiles

# Source global bash configuration.
source $DOTFILES/sh/main.sh

# ------------ Add custom ad-hoc configuration below this line. ------------- #

```

Restart your terminal.

## Setup `homebrew`

Install `homebrew` as per instructions at https://brew.sh/

## Setup `tmux`

Install tmux

```
brew install tmux
```

Setup config
```
ln -s $DOTFILES/tmux/tmux.conf ~/.tmux.conf && ln -s $DOTFILES/tmux/tmux.conf.local ~/.tmux.conf.local
```

### Troubleshooting

If you see a problem using `clear` command related to terminfo. Please install
the tmux terminfo database.

```
tic -x $DOTFILES/resources/tmux.terminfo
```

### Fix behavior of Home/End keys on external keyboards
```
bash macos/fix_home_end_keys.sh
```

### Install Mos to improve scrolling experience when using external mouse.
https://mos.caldis.me/

### Setup Yabai tiling WM

* See yabai wiki for instructions

Auto-enable starting scripting add-on

```
bash macos/enable_sudo_for_yabai.sh
```
