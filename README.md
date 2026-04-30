# nixos-config

Personal NixOS system configuration for a developer workstation.

## Structure

| File | Purpose |
|------|---------|
| `configuration.nix` | Entry point — imports all modules |
| `boot.nix` | GRUB 2 bootloader with EFI and OS Prober |
| `environment.nix` | System packages and shell aliases |
| `fonts.nix` | Hack, Fira Mono, and Ubuntu fonts |
| `hardware.nix` | PulseAudio with 32-bit support |
| `i18n.nix` | Locale (en_US.UTF-8), Russian keyboard layout, Europe/Moscow timezone |
| `networking.nix` | Hostname, NetworkManager |
| `nix.nix` | Automatic garbage collection (daily, removes generations older than 7 days) |
| `nixpkgs.nix` | Allows unfree packages (e.g. Oracle JDK) |
| `programs.nix` | Java, Zsh with autosuggestions and syntax highlighting |
| `services.nix` | X11, KDE Plasma 5, SDDM, SSH (key-based only), Nvidia drivers |
| `sound.nix` | Sound system |
| `users.nix` | User `misha` (wheel, networkmanager) |

`hardware-configuration.nix` is machine-specific and excluded from version control.

## Usage

Rebuild and switch to the new configuration:

```bash
sudo nixos-rebuild switch
```

Or test without making it the default boot entry:

```bash
sudo nixos-rebuild test
```

## License

MIT
