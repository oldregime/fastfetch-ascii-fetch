# Fastfetch ASCII & Animation Fetch Collection

A collection of custom, premium ASCII art logos and real-time terminal animations designed to accompany `fastfetch` system information.

---

## 🚀 Custom Commands

Once installed, you can toggle between different `fastfetch` themes or run real-time animations using these commands:

| Command | Type | Description |
|---|---|---|
| `sfw` | Toggle | Switches the fastfetch logo to the SFW Anime Girl (Gold) |
| `nsfw` | Toggle | Switches the fastfetch logo to the NSFW Braille Art |
| `solar` | Toggle | Switches the fastfetch logo to the Keplerian Orbit Diagram |
| `saturn` | Toggle | Switches the fastfetch logo to the Golden Saturn Diagram |
| `dna` | Animation | Plays an animated, colorized double helix DNA rotation (2.5s) |
| `3body` | Animation | Plays a real-time chaotic 3-body gravitational orbit simulation (4s) |
| `ascii` | Help | Displays the list of available commands and descriptions |

---

## 🛠️ Installation

### 1. Copy Files to Config Directories

Copy the fastfetch configuration files and logo text files to your fastfetch config directory:
```bash
mkdir -p ~/.config/fastfetch
cp fastfetch/* ~/.config/fastfetch/
```

### 2. Install Executable Animation Scripts

Copy the animated scripts to a folder in your system `PATH` (e.g., `~/.local/bin`):
```bash
mkdir -p ~/.local/bin
cp bin/* ~/.local/bin/
chmod +x ~/.local/bin/*
```

### 3. Add Shell Functions to `.zshrc`

Add the following helper functions to your `~/.zshrc` file to enable the `sfw`, `nsfw`, `solar`, `saturn`, and `ascii` commands:

```zsh
nsfw() {
  cp "$HOME/.config/fastfetch/nsfw_logo.txt" "$HOME/.config/fastfetch/active_logo.txt"
  exec zsh
}

sfw() {
  cp "$HOME/.config/fastfetch/sfw_logo.txt" "$HOME/.config/fastfetch/active_logo.txt"
  exec zsh
}

solar() {
  cp "$HOME/.config/fastfetch/solar_logo.txt" "$HOME/.config/fastfetch/active_logo.txt"
  exec zsh
}

saturn() {
  cp "$HOME/.config/fastfetch/saturn_logo.txt" "$HOME/.config/fastfetch/active_logo.txt"
  exec zsh
}

ascii() {
  echo -e "\033[1;36m┌────────────────────────────────────────────────────────┐\033[0m"
  echo -e "\033[1;36m│\033[0m   \033[1;35mCustom Terminal Fetch Designs & Commands\033[0m             \033[1;36m│\033[0m"
  echo -e "\033[1;36m├────────────────────────────────────────────────────────┤\033[0m"
  echo -e "\033[1;36m│\033[0m  \033[1;33msfw\033[0m      - Switch fastfetch logo to SFW Anime Girl (Gold)  \033[1;36m│\033[0m"
  echo -e "\033[1;36m│\033[0m  \033[1;33mnsfw\033[0m     - Switch fastfetch logo to NSFW Braille Art      \033[1;36m│\033[0m"
  echo -e "\033[1;36m│\033[0m  \033[1;33msolar\033[0m    - Switch fastfetch logo to Keplerian Orbit       \033[1;36m│\033[0m"
  echo -e "\033[1;36m│\033[0m  \033[1;33msaturn\033[0m   - Switch fastfetch logo to Golden Saturn         \033[1;36m│\033[0m"
  echo -e "\033[1;36m│\033[0m  \033[1;33mdna\033[0m      - Play animated 2.5s colorized ASCII DNA helix   \033[1;36m│\033[0m"
  echo -e "\033[1;36m│\033[0m  \033[1;33m3body\033[0m    - Play animated 3-Body gravity chaotic orbits   \033[1;36m│\033[0m"
  echo -e "\033[1;36m│\033[0m  \033[1;33mascii\033[0m    - Display this custom helper menu                \033[1;36m│\033[0m"
  echo -e "\033[1;36m└────────────────────────────────────────────────────────┘\033[0m"
}

# Run fastfetch automatically on shell startup
fastfetch
```

Remember to reload your shell:
```bash
source ~/.zshrc
```
