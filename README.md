# 🌊 Hyprland Setup

A clean and organized Hyprland configuration repository for a beautiful and functional Wayland desktop experience.

## 📁 Directory Structure

```
.hyprland.setup/
├── config/              # Configuration files for various applications
│   ├── hypr/           # Hyprland window manager configuration
│   ├── waybar/         # Waybar status bar configuration
│   ├── wofi/           # Wofi application launcher configuration
│   ├── kitty/          # Kitty terminal emulator configuration
│   └── mako/           # Mako notification daemon configuration
├── scripts/            # Custom scripts for automation and utilities
├── wallpapers/         # Collection of wallpapers
├── themes/             # Color schemes and theme files
└── fonts/              # Custom fonts
```

## 🚀 Quick Start

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/.hyprland.setup.git ~/.hyprland.setup
   ```

2. Create symbolic links to your config directory:

   ```bash
   ln -sf ~/.hyprland.setup/config/hypr ~/.config/hypr
   ln -sf ~/.hyprland.setup/config/waybar ~/.config/waybar
   ln -sf ~/.hyprland.setup/config/wofi ~/.config/wofi
   ln -sf ~/.hyprland.setup/config/kitty ~/.config/kitty
   ln -sf ~/.hyprland.setup/config/mako ~/.config/mako
   ```

3. Make scripts executable:
   ```bash
   chmod +x ~/.hyprland.setup/scripts/*
   ```

## 📝 Configuration Files

### Hyprland (`config/hypr/`)

Main configuration for the Hyprland compositor. Include your keybindings, monitor setup, window rules, and startup applications here.

### Waybar (`config/waybar/`)

Status bar configuration including modules for workspaces, system tray, clock, network, battery, and more.

### Wofi (`config/wofi/`)

Application launcher styling and configuration.

### Kitty (`config/kitty/`)

Terminal emulator theme and settings.

### Mako (`config/mako/`)

Notification daemon appearance and behavior.

## 🎨 Customization

- **Wallpapers**: Add your wallpapers to the `wallpapers/` directory
- **Themes**: Store color schemes and theme files in `themes/`
- **Scripts**: Add custom automation scripts to `scripts/`
- **Fonts**: Place custom fonts in `fonts/` and update your font cache

## 🛠️ Useful Scripts

Scripts in the `scripts/` directory can include:

- Screenshot utilities
- Wallpaper switchers
- Volume/brightness controls
- Custom menu scripts
- System information displays

## 📦 Dependencies

Make sure you have the following installed:

- [Hyprland](https://hyprland.org/)
- [Waybar](https://github.com/Alexays/Waybar)
- [Wofi](https://hg.sr.ht/~scoopta/wofi)
- [Kitty](https://sw.kovidgoyal.net/kitty/)
- [Mako](https://github.com/emersion/mako)

## 🤝 Contributing

Feel free to fork this repository and customize it to your needs. Pull requests for improvements are welcome!

## 📄 License

This configuration is free to use and modify.

## ⭐ Acknowledgments

Thanks to the Hyprland community and all the developers of the amazing tools that make this setup possible.

---

**Enjoy your Hyprland setup!** 🎉
