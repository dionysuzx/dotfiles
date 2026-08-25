# dotfiles
Hello there! I believe that small choices in daily tools compound into big gains over time. These are tools that I love. Here is my [flake.nix](./flake.nix) and [macOS setup](mac-setup.md).

### Editors & Terminal
- **neovim** - text manipulation (see [here](https://github.com/dionysuzx/astronvim) for astronvim config)
- **claude, codex** - local ai
- **ghostty** - terminal / multiplexer / code editor
- **fish** - shell
- **jetbrains mono** - font

### Package Managers & Utils
- ~~**nix** - primary package manager~~
- **homebrew** - ~~secondary~~ primary package manager on macOS (reasoning: determinate nix went paid/weird, unsure how to do a clean setup)

### Keyboard
- **apple magic keyboard** - keyboard
- **karabiner elements** - keyboard configurator
- **Rectangle app**

### Other must haves
- **amphetamine** - keeps computer awake
- **vimium** - move around the browser
- **tailscale** - easy wireguard vpn
- **lima vm** - vm isolation

### GNU/Linux things
- see [./justfile](./justfile)

### Lima VM
```
limactl create --name=ubuntu ./lima.yaml
infocmp -x xterm-ghostty | limactl shell ubuntu tic -x -
curl -fsSL https://install.determinate.systems/nix | sh -s -- install
sudo apt update && sudo apt install -y fish
```
