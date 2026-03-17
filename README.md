# dotfiles

Personal dotfiles managed with [chezmoi](https://www.chezmoi.io/).

## Install

```sh
chezmoi init --apply sitch
```

## Usage

```sh
# Add a dotfile
chezmoi add ~/.config/some/config

# Edit a managed file
chezmoi edit ~/.config/some/config

# Preview changes
chezmoi diff

# Apply changes
chezmoi apply

# Pull and apply latest from remote
chezmoi update
```
