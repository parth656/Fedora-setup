# Fedora setup

`fedora-setup.sh` is a generator. It asks for your GitHub user name, full name and email, then creates a new folder `~/<repo name>` (default `fedora-setup`) containing:

- `setup.sh`: a setup script for a Fedora 43 laptop used for AI and web development
- `README.md`, an MIT `LICENSE`, `CONTRIBUTING.md` and `.gitignore`

It runs `git init` and makes one commit there, then prints the commands to push the folder to GitHub. It does not push anything itself.

```bash
bash fedora-setup.sh
```

## What the generated `setup.sh` does

- `sudo dnf update`, then build tools, `zsh`, `btop`, `htop`, `tmux`, `ripgrep`, `bat` and similar command-line tools
- VS Code, RPM Fusion, FFmpeg and codecs
- Flatpak apps: VLC, GNOME Extensions, Discord, Obsidian, Bottles (and Notion Enhancer, which may fail)
- Oh My Zsh and Miniconda, then a conda environment `ai` with Python AI libraries, Whisper and Streamlit
- Node.js, npm and Next.js
- Docker from Docker's own Fedora repository, and adds your user to the `docker` group
- creates `~/Projects/` with a few folders
- sets `vm.swappiness=10` in `/etc/sysctl.conf`, only if it is not already there

## Read this before running it

- The generated script uses `sudo` and changes system settings. Read it first. It does not touch SELinux or the firewall and does not delete files.
- Two installs are not pinned: Oh My Zsh's installer is fetched from its `master` branch with `curl`, and Miniconda is the "latest" build.
- Membership of the `docker` group is effectively root access on the machine.
- The script and its text name Fedora 43. It has not been tested on other releases.

## Related

The Unsloth Colab notebook that used to be in `studio/` now lives in the `my-unsloth` repository, with credit to Unsloth.
