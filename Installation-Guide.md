# Installation Guide

Tide Island Extended supports major Linux distributions with pre-compiled packages, an automated installer script, and native Nix/NixOS derivations.

---

## Table of Contents
1. [Arch Linux, CachyOS, EndeavourOS](#arch-linux-cachyos-endeavouros)
2. [From Source (Automated Installer)](#from-source-automated-installer)
3. [Nix & NixOS](#nix--nixos)
4. [Installer Command-Line Options](#installer-command-line-options)
5. [Manual CMake Build](#manual-cmake-build)
6. [Updating Tide Island](#updating-tide-island)
7. [Uninstallation](#uninstallation)

---

## Arch Linux, CachyOS, EndeavourOS

### Direct Pacman Package (Recommended)
Pre-compiled Arch Linux binary packages (`.pkg.tar.zst`) are automatically built and attached to every GitHub release. All dependencies are automatically resolved from official Arch repositories:

```bash
# 1. Download the latest release package
curl -LO https://github.com/Bimbok/Tide-island-extended/releases/latest/download/tide-island-extended-x86_64.pkg.tar.zst

# 2. Install using pacman
sudo pacman -U tide-island-extended-x86_64.pkg.tar.zst
```

### Building via makepkg
To build and install the package locally from source:
```bash
git clone https://github.com/Bimbok/Tide-island-extended.git
cd Tide-island-extended
makepkg -si
```

> [!NOTE]
> If you previously had the legacy upstream `tide-island` package installed from AUR, remove it first:
> ```bash
> sudo pacman -R tide-island
> ```

---

## From Source (Automated Installer)

The automated [`install.sh`](https://github.com/Bimbok/Tide-island-extended/blob/main/install.sh) script builds Tide Island, registers desktop and systemd service files, and automatically installs required dependencies across all major distributions.

```bash
git clone https://github.com/Bimbok/Tide-island-extended.git
cd Tide-island-extended
./install.sh
```

### Supported Distributions
* **Arch Linux, EndeavourOS, Manjaro, CachyOS** (`pacman`)
* **Debian, Ubuntu, Linux Mint, Pop!_OS** (`apt`)
* **Fedora, RHEL, Nobara** (`dnf`)
* **openSUSE Tumbleweed / Leap** (`zypper`)

### Dependency Handling
The installer checks for:
* **Core Runtime**: `quickshell` (>= v0.3.0), `qt6-base`, `qt6-declarative`, `qt6-svg`, `pipewire`, `wireplumber`, `libpipewire-0.3`, `pam`.
* **Optional Features**: `cliphist`, `wl-clipboard`, `gpu-screen-recorder`, `cava`, `hyprsunset` / `gammastep`, `matugen`, `util-linux` (`rfkill` Bluetooth unblocking), `xdg-utils` (file/folder/link opening).
* **Build Tools**: `cmake`, `ninja`, `gcc`/`clang`, `pkg-config`.

`install.sh` defaults to building with `-DSERVICE_PAM=ON` for native lockscreen PAM authentication. Quickshell is used from `/usr/bin/quickshell` if present; otherwise, `install.sh` automatically compiles and installs the verified Quickshell release compatible with Tide Island.

---

## Nix & NixOS

Tide Island Extended provides first-class support for **Nix**, **NixOS**, and **Home Manager** via Nix Flakes and native derivations.

### Quick Run with Flakes
Test Tide Island immediately without installing it globally:
```bash
nix run github:Bimbok/Tide-island-extended
```

### NixOS Module
In your `flake.nix`:
```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    tide-island = {
      url = "github:Bimbok/Tide-island-extended";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { self, nixpkgs, tide-island, ... }: {
    nixosConfigurations.yourhostname = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        tide-island.nixosModules.default
        {
          programs.tide-island.enable = true;
        }
      ];
    };
  };
}
```

### Home Manager Module
Add Tide Island to your `home.nix`:
```nix
{ inputs, ... }: {
  imports = [ inputs.tide-island.homeManagerModules.default ];

  programs.tide-island = {
    enable = true;
    systemd.enable = true; # Automatically starts with your graphical session
  };
}
```

### Building Locally with Nix
```bash
# Using Flakes
nix build github:Bimbok/Tide-island-extended

# Or locally within the repository
nix build
# (or legacy nix-build)
nix-build
```

---

## Installer Command-Line Options

The [`install.sh`](https://github.com/Bimbok/Tide-island-extended/blob/main/install.sh) script offers flexible flags for custom setups and headless packaging:

| Flag / Option | Description | Notes |
| :--- | :--- | :--- |
| `--check-deps` | Audits the system and prints a status check for all mandatory and optional dependencies. | Non-destructive; requires no `sudo`. |
| `--skip-deps` | Skips automatic package manager dependency installation. | For manual installs or custom distros. |
| `--skip-quickshell` | Uses an existing `/usr/bin/quickshell` (>= v0.3.0) and skips Quickshell compilation. | Fails if Quickshell is not found. |
| `--force-build-quickshell` | Forces building and installing the pinned Quickshell version from source. | Overrides system quickshell. |
| `--clean-build-deps` | Automatically uninstalls build-only dependencies (compilers, `-dev` headers) post-build. | Only removes packages installed by this script; protects pre-existing tools. |
| `--keep-build-deps` | Retains build-only dependencies post-build without prompting. | Keeps them tracked for future uninstall. |
| `--remove-deps` | Used with `--uninstall` to automatically remove dependencies installed by Tide Island. | Never removes pre-existing tools (like `cmake`). |
| `--no-service` | Installs Tide Island without enabling or starting `tide-island.service`. | Startup can be managed manually in compositor. |
| `--uninstall` | Completely removes Tide Island binaries, libraries, caches, and build files. | User config is strictly preserved. |
| `--dry-run` | Simulates actions and prints commands without making any changes to the system. | Safe for testing. |
| `--force` | Allows overriding package manager conflicts and overwrites existing files. | Use when replacing manual or AUR packages. |
| `-y`, `--yes` | Automatically confirms all interactive prompts (unattended mode). | Ideal for automated scripts and headless runs. |
| `-h`, `--help` | Displays command-line usage and option references. | Exits immediately. |

---

## Manual CMake Build

For packagers and contributors who prefer direct CMake commands:

```bash
git clone https://github.com/Bimbok/Tide-island-extended.git
cd Tide-island-extended

# Configure build
cmake -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr

# Build binaries & backend libraries
cmake --build build --parallel

# Run test suite
ctest --test-dir build --output-on-failure

# Install (requires root)
sudo cmake --install build
```

---

## Updating Tide Island

To update your installation:
```bash
cd Tide-island-extended
git pull
./install.sh
```
Or download the latest release `.pkg.tar.zst` if using Arch Linux.

---

## Uninstallation

To cleanly remove Tide Island Extended from your system:
```bash
cd Tide-island-extended
./install.sh --uninstall
```
To remove installed build/runtime dependencies at the same time:
```bash
./install.sh --uninstall --remove-deps
```
> [!TIP]
> Your personal configuration in `~/.config/tide-island/` is never deleted during uninstallation.
