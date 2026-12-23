# .dotfiles

Personal dotfiles for Linux and Windows, focused on a fast terminal workflow, secure DNS, and consistent development setup across machines.

## 📋 Overview

This repository contains my personal environment setup for Linux and Windows.  
It includes Oh My Zsh with Spaceship Prompt and a custom theme, DNSCrypt-Proxy configuration, port-specific DNS routing, and Windows PowerShell automation for daily development tasks.

## Compatibility & Notes

- Linux scripts target Arch Linux (pacman) with systemd and iptables.
- Run setup scripts as a regular user; they use sudo when needed.
- The master installer [install.sh](install.sh) runs every script under (setup-scripts/) including root-only or WIP scripts like [setup-scripts/setup-port-cloudflare-dns.sh](setup-scripts/setup-port-cloudflare-dns.sh), [setup-scripts/asdf-setup.sh](setup-scripts/asdf-setup.sh), and [setup-scripts/dev-environment-setup.sh](setup-scripts/dev-environment-setup.sh).
- The Zsh prompt uses Spaceship by default; install it or switch to the custom theme in [zsh/.zshrc](zsh/.zshrc).
- The Zsh config loads an optional env file from [credentials](credentials/) which is git-ignored.
- The DNSCrypt setup script [setup-scripts/setup-dnscrypt-proxy.sh](setup-scripts/setup-dnscrypt-proxy.sh) disables systemd-resolved, rewrites /etc/resolv.conf, and makes it immutable.

## 🚀 Quick Start

Use the manual steps to run only what you need. The master installer [install.sh](install.sh) runs every script under (setup-scripts/) and can stop if a script requires sudo or is still WIP.

### Manual Steps (recommended)

1. **Clone the repository:**

   ```bash
   git clone https://github.com/MF-Rozi/.dotfiles.git ~/dotfiles
   cd ~/dotfiles
   ```

2. **Run the Zsh setup script:**

   ```bash
   chmod +x setup-scripts/setup-zsh.sh
   ./setup-scripts/setup-zsh.sh
   ```

3. **Run the DNSCrypt-Proxy setup script (non-root):**

   ```bash
   chmod +x setup-scripts/setup-dnscrypt-proxy.sh
   ./setup-scripts/setup-dnscrypt-proxy.sh
   ```

4. **Run the port-specific Cloudflare DNS setup (optional, requires sudo):**

   ```bash
   chmod +x setup-scripts/setup-port-cloudflare-dns.sh
   sudo ./setup-scripts/setup-port-cloudflare-dns.sh
   ```

5. **Windows PowerShell profile (Windows only):**
   ```powershell
   cd ~/dotfiles/windows
   .\install-profile.ps1
   ```

### Master Install (runs every script)

```bash
git clone https://github.com/MF-Rozi/.dotfiles.git ~/dotfiles && cd ~/dotfiles && chmod +x ./install.sh && ./install.sh
```

> Note: This will attempt to run the port-specific DNS script (sudo) and any WIP scripts. You can comment out lines in [install.sh](install.sh) to skip specific scripts if needed.

## 📁 Repository Structure

```
dotfiles/
├── README.md                              # This file
├── install.sh                             # Master installation script
├── zsh/
│   └── .zshrc                            # Main zsh configuration with Oh My Zsh setup
├── oh-my-zsh/
│   └── custom/
│       └── themes/
│           ├── mf-rozi.zsh-theme         # Custom theme with git info, RAM usage, and timing
├── dnscrypt-proxy/                        # DNSCrypt-Proxy configuration files
│   ├── dnscrypt-proxy.toml               # Main configuration
│   ├── allowed-ips.txt                   # IP whitelist
│   ├── allowed-names.txt                 # Domain whitelist
│   ├── blocked-ips.txt                   # IP blocklist
│   ├── blocked-names.txt                 # Domain blocklist
│   ├── captive-portals.txt               # Captive portal exceptions
│   ├── cloaking-rules.txt                # DNS cloaking rules
│   └── forwarding-rules.txt              # DNS forwarding rules
├── setup-scripts/                         # Automated setup scripts (one-time setup)
│   ├── setup-zsh.sh                       # Zsh and Oh My Zsh installation
│   ├── setup-dnscrypt-proxy.sh            # DNSCrypt-Proxy setup for Arch Linux
│   ├── setup-port-cloudflare-dns.sh       # Route specific ports to Cloudflare DNS
│   ├── setup-plasma-sidebar.sh            # KDE Plasma 6 customizable sidebar setup
│   ├── setup-plasma-sidebar.js            # Plasma 6 JS layout definition
│   ├── setup-nitro-permissions.sh         # Nitro hardware control permissions
│   ├── asdf-setup.sh                      # ASDF version manager setup
│   └── dev-environment-setup.sh           # Development environment setup
├── useful-scripts/                        # Runnable day-to-day scripts
│   ├── toggle-battery-limit.sh            # Toggle Acer battery health limit (80%/100%)
│   ├── toggle-fan-turbo.sh                # Toggle Nitro fan turbo mode
│   ├── toggle-sshd.sh                     # Toggle SSH daemon
│   ├── minecraft-chat-bridge-discord-webhook.py        # Minecraft chat -> Discord bridge
│   ├── minecraft-chat-bridge-discord-webhook-SHC.py    # Minecraft chat -> Discord bridge (SHC)
│   └── utils/                             # Helpers, monitors and daemons
│       ├── get-nitro-status.sh            # Nitro hardware status JSON for plasmoids
│       ├── nitro-key-daemon.py            # NitroSense hotkey background daemon
│       ├── sniff-nitro-key.py             # NitroSense hotkey diagnostic sniffer
│       ├── toggle-plasma-sidebar.sh       # Sidebar hotkey toggle helper
│       ├── toggle-sidebar-drawer.sh       # Sidebar drawer toggle helper
│       └── teamviewer-minimized.sh        # Teamviewer runner helper
├── shortcuts/
│   └── shortcuts.md                      # Quick reference commands and shortcuts
└── windows/
    ├── Setup-Windows-winget.txt          # Windows application list (winget)
    ├── install-profile.ps1               # PowerShell profile installation script
    └── profile.ps1                       # PowerShell profile configuration
```

## 🎨 Features

### Oh My Zsh Integration

- **Fully configured Oh My Zsh setup** with optimized settings
- **Spaceship Prompt** as the default theme featuring:
  - Username display (configurable)
  - Current directory with git integration
  - Git repository status with branch information
  - Custom RAM usage section on the right prompt
  - Time display on the right prompt
  - Clean and customizable prompt layout
- **Custom mf-rozi theme**(alternative) featuring:
  - Git repository status with clean/dirty indicators
  - Real-time RAM usage monitoring
  - Command execution timing
  - Colorful and informative prompt layout
- **Essential plugins** pre-configured:
  - `git` - Git aliases and functions
  - `zsh-autosuggestions` - Fish-like autosuggestions
  - `zsh-syntax-highlighting` - Command syntax highlighting

### Shell Enhancements

- **Beautiful prompts** with useful system information
- **Performance monitoring** with built-in RAM usage and timing
- **Git integration** with visual status indicators
- **Spaceship Prompt customization** with custom sections
- **Optimized for productivity** with sensible defaults

### Network & Security

- **DNSCrypt-Proxy** configuration for secure and private DNS
  - Custom blocklists and allowlists
  - DNS cloaking and forwarding rules
  - Systemd integration for Arch Linux
- **Port-specific DNS routing** for applications like Minecraft
  - Route traffic from specific ports to Cloudflare DNS (1.1.1.1)
  - Iptables-based packet marking and routing with fwmark offset
  - Persistent rules across reboots with automatic systemd service setup
  - Validation for ports (1-65535)
  - Dry-run mode to preview changes without applying
  - Safe reset with backup and confirmation prompts
  - Idempotent setup (no duplicate rules on repeated runs)
  - Comprehensive rule display with iptables line numbers
  - Automatic log file generation with timestamps
  - Support for custom DNS servers via environment variables

  ### KDE Plasma 6 Sidebar & Hotkeys

- **Declarative vertical left sidebar** built with native Plasma 6 D-Bus scripting
- **Auto-hiding** on left screen edge hover to maximize desktop workspace
- **Bundled widgets:**
  - Application launcher (`Kickoff`)
  - Expanding panel spacer (`panelspacer`)
  - **Nitro Hardware Controls** (`org.mfrozi.nitrocontrol`):
    - Real-time CPU & GPU Fan Speed RPM sensor indicators
    - ⚡ 1-click **Turbo Fan Toggle** (switches fans between AUTO and TURBO max speed)
    - 🛡️ 1-click **Battery Health Limit Toggle** (switches charge limit between 80% and 100%)
    - Interactive hardware control cards with detailed system temperatures and battery capacity
  - Real-time system resource monitors (CPU, RAM, Network)
  - Session power actions (Lock, Suspend, Restart, Shut Down)
- **Global shortcut triggers:**
  - `Meta + Alt + S` (keyboard toggle)
  - Dedicated **Acer NitroSense** hardware key (`Launch (1)` / `XF86Launch1`)
- **Toggle helper:** [useful-scripts/utils/toggle-plasma-sidebar.sh](useful-scripts/utils/toggle-plasma-sidebar.sh) (switches between autohide and pinned open)
- **Setup script:** [setup-scripts/setup-plasma-sidebar.sh](setup-scripts/setup-plasma-sidebar.sh) (creates and configures the sidebar live idempotently)

### Development Tools

- **ASDF version manager** setup script
- **Development environment** automated configuration
- **PATH management** for various development tools

### Windows Support

- **Automated Windows setup** using winget and PowerShell
  - Browser installation (Zen Browser, Chrome)
  - Development tools (VS Code, Git)
  - Utilities (PowerToys, WhatsApp)
  - Acer-specific software (Care Center, Nitro Sense)
  - User-level apps (Spotify with Spicetify)
- **PowerShell Profile** with Oh-My-Posh integration
  - Automated installation script ([install-profile.ps1](windows/install-profile.ps1))
  - Custom profile configuration ([profile.ps1](windows/profile.ps1))
  - **Graceful Oh-My-Posh theme loading** with fallback to built-in default
    - Checks for theme file existence before loading
    - Falls back to default theme if custom theme not found
    - Clear warning messages for missing components
    - Prevents profile load failures from missing theme files
  - **PSReadLine enhancements** pre-configured:
    - History-based prediction with ListView style
    - Incremental history save (up to 10240 entries)
    - Tab completion with menu selection
    - UTF-8 console output encoding
  - **mcconsole** - Smart Minecraft Server SSH Function
    - **Intelligent SSH/PuTTY selection:**
      - Prefers native OpenSSH with key-based authentication
      - Falls back to PuTTY `plink` if SSH is unavailable
      - Pageant key agent support (avoids password prompts entirely)
    - **Smart tab completion for server parameter:**
      - Pre-configured server list: `mc.mfrozi.xyz`, `localhost`
      - Type partial server name and press Tab to autocomplete
      - Context-aware completion with proper PowerShell integration
      - Easy to add more servers (edit ArgumentCompleter block)
    - **Configurable parameters:**
      - `-Server` (default: `mc.mfrozi.xyz`)
      - `-User` (default: `mfrozi`)
      - `-ScreenSession` (default: `mcserver`)
    - **Advanced security features:**
      - Uses SecureString for password input (never plaintext)
      - Automatic BSTR (Binary String) memory zeroing after use
      - Immediate garbage collection to clear sensitive data
      - Prevents password exposure in process memory dumps
      - Force removal of password variables from session
    - **Comprehensive error handling:**
      - Exit code validation with clear error messages
      - Graceful fallbacks if SSH/plink not found
      - Helpful installation guidance
  - **wingetupgrade** - Intelligent Package Update Manager
    - **Automatic privilege elevation:**
      - Launches new elevated terminal if not run as admin
      - All parameters properly forwarded during re-launch
      - Uses `pwsh` (PowerShell 7+) for faster performance
    - **Real-time progress indicators:**
      - Visual progress bar showing percentage complete
      - Current package counter (e.g., "5/20")
      - Per-package status updates with colored output
      - Automatic progress bar cleanup when finished
    - **Intelligent parsing:**
      - Tries structured JSON output from winget first (≥ 1.6)
      - Header-aware text parsing to reduce false positives
      - Fallback to text regex if JSON unavailable
      - Duplicate package handling
    - **Flexible parameters:**
      - `-Force`: Skip confirmation prompt
      - `-Include <string[]>`: Add specific packages to upgrade list
      - `-SkipIgnoreList`: Ignore built-in exclusion list
      - `-DryRun`: Preview changes without installing
      - `-Verbose`: Detailed operation logs
      - `-WhatIf`: PowerShell standard preview (ShouldProcess support)
    - **Smart exclusion list (customizable):**
      - Excludes: `LeNgocKhoa.Laragon`, `Discord.Discord`, `Initex.YogaDNS`, `Spicetify.Spicetify`
      - Prevents updates that might interfere with other tools
    - **Comprehensive reporting:**
      - Success/failure tracking with summary
      - Failed packages listed with exit codes
      - Automatic log file generation in temp folder with timestamp
      - Colored output with visual indicators (✓, ✗, •)
      - Summary statistics: Total | Success | Failed
    - **Automatic privilege elevation** - launches new elevated terminal if needed
    - All parameters forwarded when re-launching
    - **Real-time progress indicators**
      - Visual progress bar showing percentage complete
      - Current package counter (e.g., "Processing 5/20")
      - Per-package status updates with colored output
      - Automatic progress bar cleanup when finished
    - **Intelligent parsing** - tries JSON output first, falls back to text parsing
    - Parameters:
      - `-Force`: Skip confirmation prompt
      - `-Include <string[]>`: Add specific packages
      - `-SkipIgnoreList`: Ignore the built-in exclusion list
      - `-DryRun`: Preview changes without installing
    - **WhatIf and ShouldProcess support**
      - `-WhatIf` parameter shows what would happen without making changes
      - ShouldProcess integration for PowerShell best practices
      - Respects `$PSCmdlet.ShouldProcess()` for conditional execution
      - Compatible with `-Confirm` parameter for extra safety
    - **Verbose logging support**
      - Use `-Verbose` flag for detailed operation logs
      - Shows package detection process
      - Displays filtering and exclusion decisions
      - Tracks each upgrade attempt with timestamps
  - **Update-Profile** - Smart Profile Version Management
    - **Intelligent 24-hour caching system:**
      - Checks for updates only once per day by default
      - Cache stored in `%TEMP%\profile-check.txt`
      - `-Force` parameter bypasses cache for immediate check
      - Cache automatically expires after 24 hours
    - **Custom profile source support:**
      - `-ProfileUrl` parameter accepts alternative GitHub repos
      - Default: `https://raw.githubusercontent.com/MF-Rozi/.dotfiles/main/windows/profile.ps1`
      - Useful for personal forks and custom distributions
    - **Cross-platform compatibility:**
      - Normalizes line endings (CRLF vs LF) for reliable comparison
      - Prevents false positives from encoding differences
      - Works seamlessly with git-managed profiles
    - **Safe update process:**
      - Creates timestamped backups (`$PROFILE.bak-YYYYMMDD-HHmmss`)
      - Handles missing `$PROFILE` file gracefully (first-time setup)
      - Writes updated profile with explicit UTF-8 encoding
      - User confirmation prompt before updating
      - Clear messaging on completion
      - **Usage examples:**
      ```powershell
      Update-Profile                    # Check with cache (once/day)
      Update-Profile -Force             # Force immediate check
      Update-Profile -Force -Verbose    # With detailed output
      Update-Profile -ProfileUrl "https://raw.githubusercontent.com/YOUR-USERNAME/.dotfiles/main/windows/profile.ps1"
      ```
  - **Automatic module loading:**
    - **posh-git** - Git Repository Status
      - Shows current branch name in prompt
      - Displays uncommitted changes indicator
      - Tracks ahead/behind remote status
    - **PSReadLine** - Enhanced Command-Line Editing
      - History-based command prediction with ListView
      - Incremental history save (up to 4096 entries)
      - Tab completion with interactive menu
      - Syntax highlighting for commands
    - **Silent loading** - Continues gracefully if modules not installed
    - **No errors on fresh installs** - Just optional enhancements

## 🛠️ Manual Installation

If you prefer to install configurations manually:

### Oh My Zsh Setup

```bash
# Backup existing config if it exists
cp ~/.zshrc ~/.zshrc.backup 2>/dev/null || true

# Copy zsh configuration
cp ~/.dotfiles/zsh/.zshrc ~/.zshrc

# Copy custom theme
cp ~/.dotfiles/oh-my-zsh/custom/themes/mf-rozi.zsh-theme ~/.oh-my-zsh/custom/themes/

# Install plugins if not already installed
[ ! -d ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions ] && \
  git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions

[ ! -d ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting ] && \
  git clone https://github.com/zsh-users/zsh-syntax-highlighting ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

### PowerShell Profile Setup (Windows)

```powershell
# Run in PowerShell (as Administrator recommended)
cd ~/dotfiles/windows
.\install-profile.ps1

# Or with options:
.\install-profile.ps1 -NoPrompt -InstallTerminalIcons -InstallPSReadLine

# For help:
.\install-profile.ps1 -Help
```

**Installation Options:**

- `-SkipOhMyPosh`: Skip Oh-My-Posh installation
- `-SkipBackup`: Skip backing up existing profile
- `-InstallTerminalIcons`: Install Terminal-Icons module
- `-InstallPSReadLine`: Install/Update PSReadLine module
- `-NoPrompt`: Install without prompting for optional modules
- `-ProfileSource <path>`: Specify custom profile.ps1 path

**Install Optional PowerShell Modules:**

```powershell
# Open PowerShell as Administrator (for AllUsers scope) or regular user (for CurrentUser)

# Essential modules
Install-Module PSReadLine -Force -Scope CurrentUser
Install-Module posh-git -Scope CurrentUser

# Optional visual enhancements
Install-Module Terminal-Icons -Scope CurrentUser  # File/folder icons in ls output
Install-Module PSFzf -Scope CurrentUser           # Fuzzy finder integration

# Verify installation
Get-Module -ListAvailable PSReadLine, posh-git, Terminal-Icons
```

### Port-Specific DNS Routing Setup (Linux)

```bash
# Basic setup with defaults (ports 19132, 25565)
sudo ./setup-scripts/setup-port-cloudflare-dns.sh setup

# View current rules
sudo ./setup-scripts/setup-port-cloudflare-dns.sh status

# Remove rules for specific ports
sudo ./setup-scripts/setup-port-cloudflare-dns.sh remove

# Reset all iptables rules (WARNING: destructive)
sudo ./setup-scripts/setup-port-cloudflare-dns.sh reset

# Environment variable overrides
sudo PORTS="19132 25565 8080" CLOUDFLARE_DNS="1.0.0.1" \
  ./setup-scripts/setup-port-cloudflare-dns.sh setup

# Preview changes without applying (Dry-run)
sudo ./setup-scripts/setup-port-cloudflare-dns.sh setup --dry-run
```

## 🎯 Customization

Feel free to fork this repository and customize it to your needs:

1. **Fork the repository**
2. **Clone your fork:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/.dotfiles.git ~/.dotfiles
   ```
3. **Make your changes**
4. **Test thoroughly before committing**

### Spaceship Prompt Customization

You can customize the Spaceship prompt by editing the configuration in `.zshrc`:

```bash
# Show/hide username
SPACESHIP_USER_SHOW="true"  # or "always", "false"

# Customize RAM section
SPACESHIP_RAM_SYMBOL="💾 "  # Change the symbol
SPACESHIP_RAM_COLOR="yellow"  # Change the color

# Modify prompt order
SPACESHIP_PROMPT_ORDER=(
  user
  dir
  git
  line_sep
  char
)
```

### Add More Servers To mcconsole Tab Completion

```powershell
# Edit profile.ps1 - modify the Register-ArgumentCompleter section
Register-ArgumentCompleter -CommandName mcconsole -ParameterName Server -ScriptBlock {
    param($commandName, $parameterName, $wordToComplete, $commandAst, $fakeBoundParameters)
    @('mc.mfrozi.xyz', 'localhost', 'dev.example.com', 'staging.example.com') |
        Where-Object { $_ -like "$wordToComplete*" } |
        ForEach-Object {
            [System.Management.Automation.CompletionResult]::new($_, $_, 'ParameterValue', $_)
        }
}
```

### Customize wingetupgrade Ignore List

Edit the ignore list array in [windows/profile.ps1](windows/profile.ps1):

```powershell
$ignorelist = @(
    "LeNgocKhoa.Laragon"
    "Discord.Discord"
    "Initex.YogaDNS"
    "Spicetify.Spicetify"
    "YourPackage.Id"              # Add your own packages
)
```

### Theme Management

The repository includes multiple theme files for reference:

- [`mf-rozi.zsh-theme`](oh-my-zsh/custom/themes/mf-rozi.zsh-theme) - Current active theme
- [`mf-rozi-backup-before-clearing-up.zsh-theme`](oh-my-zsh/custom/themes/mf-rozi-backup-before-clearing-up.zsh-theme) - Previous version backup
- These backup files are kept for version history and easy rollback

## 💡 Usage Examples

### PowerShell Functions

```powershell
# Connect to Minecraft server with smart SSH/PuTTY selection
mcconsole
mcconsole -Server "localhost"
mcconsole -User "admin" -ScreenSession "screen_name"

# Upgrade all packages (with confirmation)
wingetupgrade

# Force upgrade without confirmation
wingetupgrade -Force

# Preview what would be upgraded (dry-run)
wingetupgrade -DryRun

# Upgrade specific packages
wingetupgrade -Include "Microsoft.VisualStudioCode", "Git.Git" -Force

# Verbose output with progress
wingetupgrade -Verbose

# Respects PowerShell standards
wingetupgrade -WhatIf
wingetupgrade -Confirm

# Check for profile updates (with cache)
Update-Profile

# Force check bypassing cache (with verbose details)
Update-Profile -Force -Verbose
```

### Port-Specific DNS Routing

```bash
# Show current routing rules
sudo ./setup-scripts/setup-port-cloudflare-dns.sh status

# Route additional ports to Cloudflare
sudo PORTS="19132 25565 8080" ./setup-scripts/setup-port-cloudflare-dns.sh setup

# Use alternative DNS server
sudo CLOUDFLARE_DNS="1.0.0.1" ./setup-scripts/setup-port-cloudflare-dns.sh setup

# Remove only this script's rules (safe)
sudo ./setup-scripts/setup-port-cloudflare-dns.sh remove

# Back up rules before reset
sudo ./setup-scripts/setup-port-cloudflare-dns.sh status > iptables-backup-$(date +%s).txt
sudo ./setup-scripts/setup-port-cloudflare-dns.sh reset
```

## 📝 Planned Enhancements

- [ ] Tmux configuration
- [ ] Neovim/Vim plugin management with modern setup
- [ ] VS Code settings sync and extension list
- [ ] Terminal emulator configurations (Alacritty, Kitty)
- [ ] Additional custom themes and color schemes
- [ ] Git configuration files (.gitconfig, .gitignore_global)
- [ ] Automated backup and restore functionality
- [ ] Multi-platform support improvements

## ✅ Completed Features

- ✅ Automated installation script
- ✅ Spaceship Prompt integration
- ✅ DNSCrypt-Proxy configuration
- ✅ Windows setup automation
- ✅ PowerShell profile with Oh-My-Posh
- ✅ Port-specific DNS routing with idempotency
- ✅ System-specific installation scripts
- ✅ ASDF version manager setup
- ✅ SSH key-based authentication for mcconsole
- ✅ Intelligent wingetupgrade with JSON parsing
- ✅ 24-hour profile update caching

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Contributing Guidelines:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes with conventional commit messages
   - `feat: Add some AmazingFeature`
   - `fix: Resolve bug in mcconsole`
   - `docs: Update README for new features`
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request with title using conventional commit format

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by the amazing dotfiles community
- Thanks to the [Spaceship Prompt](https://spaceship-prompt.sh/) team for their beautiful prompt
- Thanks to all the open-source projects that make these configurations possible
- Special thanks to the zsh, Oh My Zsh, and vim communities for their excellent documentation
- DNSCrypt-Proxy for secure DNS resolution

## 📞 Support

If you have any questions or run into issues:

1. Check the [Issues](https://github.com/MF-Rozi/.dotfiles/issues) page
2. "Create a new issue if your problem isn't already reported"
3. Provide as much detail as possible about your system and the issue
4. Include relevant error messages and system information

## 💡 Tips & Troubleshooting

### Recommended Fonts for Linux

For the best experience with Spaceship theme and icons, install a Nerd Font:

```bash
# Install JetBrains Mono Nerd Font (recommended)
yay -S nerd-fonts-jetbrains-mono

# Or install other popular Nerd Fonts
yay -S nerd-fonts-fira-code
yay -S nerd-fonts-hack
```

### Windows Fonts

Download and install from [Nerd Fonts](https://www.nerdfonts.com/):

- JetBrains Mono Nerd Font (recommended)
- Fira Code Nerd Font
- Cascadia Code (built-in with Windows Terminal)

### Verbose Mode & Troubleshooting

```powershell
# See detailed information during operations
wingetupgrade -Verbose              # Shows all processing steps
mcconsole -Verbose -Server localhost # SSH connection details
Update-Profile -Verbose             # Profile comparison and cache info

# Dry run with detailed output
wingetupgrade -DryRun -Verbose      # See what would be upgraded + why
wingetupgrade -WhatIf               # PowerShell standard preview
```

### Port-Specific DNS Debugging

```bash
# List current rules with line numbers
sudo iptables -t mangle -L OUTPUT -v -n --line-numbers
sudo iptables -t nat -L OUTPUT -v -n --line-numbers

# Check if kernel modules are loaded
lsmod | grep -E "nf_nat|nf_conntrack"

# View log of DNS queries (if enabled in dnscrypt-proxy)
sudo journalctl -u dnscrypt-proxy -f
```

### PowerShell History & PSReadLine

```powershell
# View PSReadLine history location
$historyPath = (Get-PSReadLineOption).HistorySavePath
Write-Host "History saved at: $historyPath"

# Increase history count if needed
Set-PSReadLineOption -MaximumHistoryCount 10000

# Clear history if needed
Remove-Item (Get-PSReadLineOption).HistorySavePath
```

### Quick Commands

Check out the shortcuts.md file for a list of useful commands and shortcuts to enhance your productivity.

## 📚 References

- [Oh My Zsh](https://ohmyz.sh/)
- [Spaceship Prompt](https://spaceship-prompt.sh/)
- [DNSCrypt-Proxy](https://dnscrypt.info/)
- [ASDF Version Manager](https://asdf-vm.com/)
- [PowerShell Documentation](https://docs.microsoft.com/en-us/powershell/)
- [Oh-My-Posh](https://ohmyposh.dev/)
- [Nerd Fonts](https://www.nerdfonts.com/)
- [Winget](https://github.com/microsoft/winget-cli)
- [Iptables](https://netfilter.org/projects/iptables/index.html)
- [Arch Linux Wiki](https://wiki.archlinux.org/)
- [Zsh Users](https://zsh-users.github.io/)
- [Git](https://git-scm.com/)
- [PowerToys](https://docs.microsoft.com/en-us/powertoys/)
- [Spicetify](https://spicetify.app/)
- [Windows Terminal](https://aka.ms/terminal)
- [VS Code](https://code.visualstudio.com/)

**Happy coding!** 🚀

```

```
