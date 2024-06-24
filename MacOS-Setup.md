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

## Mos

Install Mos to improve scrolling experience when using external mouse.
https://mos.caldis.me/