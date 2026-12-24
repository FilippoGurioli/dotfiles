# Dotfiles

## Usage

Clone this repo into your home directory:

```bash
cd ~
git clone git@github.com:FilippoGurioli/dotfiles.git
```

Use `stow` command to create the link for a specific tool:

```sh
stow niri
```

If you know what you are doing, you can also use the `--adopt`
option in order to override your pre-existing config files.

```sh
stow --adopt niri
```
