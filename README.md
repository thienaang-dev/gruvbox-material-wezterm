# Gruvbox Material for WezTerm terminal emulator

## Introduction

This is a port of
[sainnhe's Gruvbox Material](https://github.com/sainnhe/gruvbox-material) theme
for the WezTerm terminal emulator.

## Installation

1. Clone the repo into WezTerm config directory

   ```shell
   git clone https://github.com/thienaang-dev/gruvbox-material-wezterm $HOME/.config/wezterm/colors
   ```

1. Change your WezTerm theme

   ```lua
   -- use this if you use `wezterm.config_builder()`
   config.color_scheme_dirs = { "~/.config/wezterm/colors" }
   config.color_scheme = "Gruvbox Material Dark (Soft)"

   -- use this if you don't
   return {
     [... your config]
     color_scheme_dirs = { "~/.config/wezterm/colors" }
     color_scheme = "Gruvbox Material Dark (Soft)"
   }
   ```

### Scheme options

Possible options for `color_scheme` are:

- Gruvbox Material Dark (Hard)
- Gruvbox Material Dark (Medium)
- Gruvbox Material Dark (Soft)
- Gruvbox Material Light (Hard)
- Gruvbox Material Light (Medium)
- Gruvbox Material Light (Soft)
