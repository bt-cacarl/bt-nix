# bt-nix — Business NixOS Configurations

> Production-grade NixOS flake configurations for business laptop deployments at Behemoth Technologies.

## 📖 About This Repository

**bt-nix** is the official NixOS configuration repository for **Behemoth Technologies** laptop deployments. It provides a standardized, reproducible, and secure baseline configuration that can be cloned and adapted across all company devices.

Built on Nix flakes, these configurations ensure every business laptop runs a consistent, auditable, and easily recoverable system — from full-disk encryption to application deployment.

## 🏢 Purpose

This repository is designed for:
- **New device onboarding** — Clone, adapt, and deploy a fully-configured NixOS system
- **Consistency** — Every BT laptop runs the same software stack and configuration
- **Reproducibility** — System state can be fully restored from the flake
- **Security** — Full-disk encryption, VPN integration, and access control by default

## 🖥️ Host Machines

| Host | Description |
|------|-------------|
| **BT-MP1CSYF7** | Business laptop (current production deployment) |

## 📁 Repository Structure

```
bt-nix/
├── BT-MP1CSYF7/              # Production laptop configuration
│   ├── flake.nix             # Flake entry point
│   ├── configuration.nix     # Full system configuration
│   ├── hardware-configuration.nix  # Auto-generated hardware profile
│   └── flake.lock            # Locked dependency versions
├── template/                 # Reusable template for new deployments
│   ├── flake.nix
│   ├── configuration.nix
│   └── hardware-configuration.nix
├── README.md                 # This file
└── LICENSE                   # MIT License
```

## 🛠️ Technology Stack

| Component | Stack |
|-----------|-------|
| OS | NixOS 25.05 |
| Package Manager | Nix flakes |
| Editor | nixvim |
| Browser | Zen Browser (via MarceColl/zen-browser-flake) |
| App Packaging | NixFlatpak |
| Networking | NetworkManager + VPN support |
| Encryption | LUKS full-disk encryption |
| Bootloader | systemd-boot + UEFI |

## 🚀 Quick Deploy (New Machine)

See the step-by-step instructions below for a full deployment walkthrough.

### 1. Base Install
```bash
# Base NixOS install with no GUI
# Use nmtui to connect to WiFi
```

### 2. Prepare System
```bash
# Get your machine's serial number
nix-shell -p dmidecode
sudo dmidecode -s system-serial-number

# Edit /etc/nixos/configuration.nix:
#   - Set networking.hostname to BT-<serial>
#   - Enable flakes: nix.settings.experimental-features = [ "nix-command" "flakes" ]
#   - Add packages: vim, wget, git, curl, pciutils

# Rebuild and reboot
sudo nixos-rebuild switch
```

### 3. Deploy bt-nix
```bash
git clone https://github.com/behemothtechnologies/bt-nix
cd bt-nix

# Create host directory from template
cp -r template BT-<your-serial-number>

# Copy your hardware config
cp /etc/nixos/hardware-configuration.nix BT-<your-serial-number>/

# Edit configuration.nix:
#   - Change hostname from 'template' to 'BT-<your-serial>'
#   - Update username and display name
#   - Add LUKS encryption line if applicable

# Edit flake.nix:
#   - Change flake reference from 'template' to 'BT-<your-serial>'

# Final rebuild
sudo nixos-rebuild switch --flake .#BT-<your-serial-number>
```

## 🔒 Security Features

- **Full-disk encryption** (LUKS) — configurable during NixOS install
- **VPN integration** — ProtonVPN / ExpressVPN support
- **Password manager** — Bitwarden
- **Firewall** — configurable via NixOS firewall module
- **SSH** — configurable, key-based access recommended

## 📦 Included Software

| Category | Applications |
|----------|-------------|
| Browser | Zen Browser, Microsoft Edge |
| Editor | nixvim, VS Code |
| Productivity | OnlyOffice, GitKraken |
| Security | Bitwarden, ProtonVPN, ExpressVPN |
| Utilities | btop, htop, git, curl, wget, direnv |
| Communication | Ferdium |
| Media | VLC |
| Development | Node.js via nixvim, Python 3.12 |

## 📝 Deployment Notes

- Hostnames follow the convention `BT-<system-serial-number>`
- All configurations require flakes to be enabled
- LUKS encryption lines must be manually copied from the base install config
- SSH key access will be required in a future release
- A fully automated deployment script is planned

## 📜 License

This project is licensed under the [MIT License](LICENSE).

## 🤝 Contributing

This is a private business configuration repository. For internal BT team members, feel free to submit PRs. For external contributors, please open an issue for any questions or suggestions.

## 🔮 Roadmap

- [ ] SSH key-based repository access
- [ ] Automated deployment script
- [ ] Multi-host support template expansion
- [ ] Configuration validation tests
