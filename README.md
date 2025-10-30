# NixOS Configuration

A clean, heim-aligned NixOS configuration emphasizing explicit imports, feature-based organization, and maintainability.

[![Built with Nix](https://img.shields.io/badge/Built%20with%20Nix-5277C3?logo=nixos&logoColor=white)](https://nixos.org)

## 📖 Table of Contents

- [Philosophy](#philosophy)
- [Structure](#structure)
- [Quick Start](#quick-start)
- [Adding Hosts](#adding-hosts)
- [Adding Users](#adding-users)
- [Managing Features](#managing-features)
- [Managing Packages](#managing-packages)
- [Common Tasks](#common-tasks)
- [Heim Alignment](#heim-alignment)
- [Troubleshooting](#troubleshooting)

---

## Philosophy

This configuration follows the organizational patterns from [heim](https://github.com/zacharyarnaise/heim), prioritizing:

### 🎯 Core Principles

1. **Explicit over Implicit**
   - Every import is visible at the host level
   - No hidden conditionals
   - Clear dependency chains

2. **Feature-Based Organization**
   - Group related functionality together
   - Easy to enable/disable entire feature sets
   - Logical separation of concerns

3. **Minimal Abstractions**
   - Simple, straightforward code
   - Avoid complex helper functions
   - Prefer clarity over cleverness

4. **Type Safety**
   - Use host specifications for configuration
   - Validated at evaluation time
   - Prevent configuration errors early

5. **Maintainability**
   - Easy to understand for newcomers
   - Changes propagate cleanly
   - Well-documented decisions

---

## Structure

```
.
├── flake.nix                    # Flake entry point
├── flake.lock
├── lib/
│   └── default.nix              # Custom library functions
├── hosts/
│   ├── snow/                    # Host-specific configuration
│   │   ├── spec.nix             # Host specification
│   │   ├── default.nix          # Host imports and config
│   │   ├── hardware-configuration.nix
│   │   └── ...                  # Other host-specific files
│   └── common/
│       ├── global/              # Always imported by all hosts
│       │   ├── default.nix      # Core imports
│       │   └── home-manager.nix # Home-manager integration
│       ├── optional/            # Selectively imported features
│       │   ├── flatpak.nix
│       │   ├── pipewire.nix
│       │   ├── steam.nix
│       │   └── ...
│       ├── desktop.nix          # Desktop preset
│       └── users/
│           └── user/            # User declarations
│               └── default.nix
├── home/
│   └── user/
│       ├── snow.nix             # Standalone home-manager config
│       └── features/            # Feature modules
│           ├── cli/
│           ├── dev/
│           └── media/
├── modules/
│   ├── common/                  # Shared by NixOS and home-manager
│   │   ├── default.nix
│   │   └── host-spec.nix        # Host specification system
│   ├── nixos/                   # Core NixOS modules
│   │   ├── default.nix
│   │   ├── system.nix
│   │   ├── network.nix
│   │   └── ...
│   └── home-manager/            # Home-manager modules
│       ├── default.nix
│       └── ...
├── overlays/
│   └── default.nix              # Package modifications
└── pkgs/
    ├── custom-scripts/          # Custom shell scripts
    └── ...                      # Other custom packages
```

### Key Directories

- **`hosts/`** - Host-specific and shared configurations
- **`home/`** - Home-manager configurations (standalone and features)
- **`modules/`** - Reusable module definitions
- **`pkgs/`** - Custom package definitions
- **`overlays/`** - Package modifications and additions
- **`lib/`** - Helper functions

---

## Quick Start

### Building Your System

```bash
# Check configuration validity
nix flake check

# Build without switching
nh os build

# Build and switch
nh os switch

# Standalone home-manager (if needed)
home-manager switch --flake .#user@snow
```

### Common Commands

```bash
# Update flake inputs
nix flake update

# Update specific input
nix flake lock --update-input nixpkgs

# List available configurations
nix flake show

# Clean old generations
nh clean all --keep 5
```

---

## Adding Hosts

### 1. Create Host Directory

```bash
mkdir -p hosts/newhostname
```

### 2. Create Host Specification

```nix
# hosts/newhostname/spec.nix
{
  hostSpec = {
    name = "newhostname";
    kind = "desktop";  # "desktop" | "laptop" | "headless"
    
    # Optional specifications
    hasDiscreteGPU = false;
    isWork = false;
    wlanInterface = null;
    cpuThermalZone = null;
  };
}
```

### 3. Create Host Configuration

#### For Desktop:
```nix
# hosts/newhostname/default.nix
{ lib, ... }:
{
  imports = [
    # Desktop preset (includes global + desktop optional modules)
    ../common/desktop.nix
    
    # User configuration
    ../common/users/user
    
    # Host-specific configuration
    ./hardware-configuration.nix
    ./spec.nix
  ];
  
  # Host-specific overrides
  networking.hostName = "newhostname";
}
```

#### For Laptop:
```nix
# hosts/newhostname/default.nix
{ lib, ... }:
{
  imports = [
    # Minimal base
    ../common/global
    
    # User configuration
    ../common/users/user
    
    # Laptop-specific optional modules
    ../common/optional/pipewire.nix
    ../common/optional/bluetooth.nix
    
    # Host-specific configuration
    ./hardware-configuration.nix
    ./spec.nix
  ];
  
  # Laptop-specific configuration
  powerManagement.cpuFreqGovernor = "powersave";
  services.tlp.enable = true;
}
```

#### For Server:
```nix
# hosts/newhostname/default.nix
{ lib, ... }:
{
  imports = [
    # Just the essentials
    ../common/global
    
    # Headless user (if needed)
    ../common/users/user
    
    # Host-specific configuration
    ./hardware-configuration.nix
    ./spec.nix
  ];
  
  # Server-specific configuration
  networking.firewall.enable = true;
}
```

### 4. Generate Hardware Configuration

```bash
nixos-generate-config --show-hardware-config > hosts/newhostname/hardware-configuration.nix
```

### 5. Register in Flake

```nix
# flake.nix
nixosConfigurations = lib.listToAttrs [
  (mkNixos "snow")
  (mkNixos "newhostname")  # Add this line
];
```

### 6. Build and Test

```bash
nix flake check
nh os build
```

---

## Adding Users

### 1. Create User Directory

```bash
mkdir -p hosts/common/users/newuser
```

### 2. Create User Configuration

```nix
# hosts/common/users/newuser/default.nix
{ pkgs, inputs, lib, config, ... }:
let
  username = "newuser";
  ifTheyExist = groups: builtins.filter (group: builtins.hasAttr group config.users.groups) groups;
in
{
  imports = [
    inputs.mango.nixosModules.mango  # If using mango
  ];
  
  # Home-manager configuration
  home-manager.users.${username} = { hostSpec, ... }: {
    imports = 
      (map lib.custom.relativeToRoot ["modules/home-manager" "modules/common"])
      ++ [
        inputs.mango.hmModules.mango
      ]
      # Feature imports (customize per user)
      ++ (map lib.custom.relativeToRoot [
        "home/newuser/features/cli/basics.nix"
        "home/newuser/features/dev/git.nix"
      ]);
    
    # Inherit hostSpec for submodules
    inherit hostSpec;
      
    home = {
      username = username;
      homeDirectory = "/home/${username}";
      stateVersion = "25.11";
    };
    
    programs.home-manager.enable = true;
  };

  # System-level user configuration
  users.users.${username} = {
    isNormalUser = true;
    description = "New User";
    extraGroups = [
      "wheel"
      "networkmanager"
    ] ++ ifTheyExist [
      "audio"
      "video"
      "docker"
    ];
    shell = pkgs.zsh;
  };
  
  nix.settings.allowed-users = [ username ];
}
```

### 3. Create User Home Features

```bash
mkdir -p home/newuser/features/{cli,dev,media}
```

```nix
# home/newuser/features/cli/basics.nix
{ pkgs, ... }:
{
  home.packages = with pkgs; [
    git
    vim
    htop
  ];
  
  programs.zsh.enable = true;
}
```

### 4. Import User in Host

```nix
# hosts/newhostname/default.nix
{
  imports = [
    ../common/global
    ../common/users/newuser  # Add user
    ./hardware-configuration.nix
  ];
}
```

### 5. Optional: Standalone Home-Manager

```nix
# home/newuser/newhostname.nix
{ lib, hostSpec, ... }:
{
  imports =
    (map lib.custom.relativeToRoot ["modules/home-manager" "modules/common"])
    ++ (map lib.custom.relativeToRoot [
      "home/newuser/features/cli/basics.nix"
    ]);
  
  inherit hostSpec;
  
  home = {
    username = "newuser";
    homeDirectory = "/home/newuser";
    stateVersion = "25.11";
  };
  
  programs.home-manager.enable = true;
}
```

Register in flake:
```nix
homeConfigurations = lib.listToAttrs [
  (mkHome "newuser" "newhostname")
];
```

---

## Managing Features

Features are modular pieces of configuration that can be easily enabled or disabled.

### Feature Organization

```
home/user/features/
├── cli/              # Command-line tools
│   ├── basics.nix
│   ├── git.nix
│   └── scripts.nix
├── dev/              # Development tools
│   ├── python.nix
│   ├── rust.nix
│   └── doom.nix
├── media/            # Media applications
│   ├── mpv.nix
│   └── scripts.nix
└── desktop/          # Desktop environment
    ├── hyprland.nix
    └── waybar.nix
```

### Creating a New Feature

```nix
# home/user/features/dev/go.nix
{ pkgs, ... }:
{
  home.packages = with pkgs; [
    go
    gopls
    delve
  ];
  
  programs.go = {
    enable = true;
    package = pkgs.go;
  };
  
  home.sessionVariables = {
    GOPATH = "$HOME/.go";
    GOBIN = "$HOME/.go/bin";
  };
}
```

### Enabling a Feature

Add the feature to your user's imports:

```nix
# hosts/common/users/user/default.nix
home-manager.users.${username} = { hostSpec, ... }: {
  imports = 
    (map lib.custom.relativeToRoot ["modules/home-manager" "modules/common"])
    ++ (map lib.custom.relativeToRoot [
      "home/user/features/cli/basics.nix"
      "home/user/features/dev/go.nix"        # Add this line
    ]);
};
```

### Conditional Features

Use `lib.optionals` for conditional imports:

```nix
imports = 
  (map lib.custom.relativeToRoot ["modules/home-manager" "modules/common"])
  ++ (map lib.custom.relativeToRoot [
    "home/user/features/cli/basics.nix"
  ])
  ++ lib.optionals (hostSpec.kind == "desktop") (map lib.custom.relativeToRoot [
    "home/user/features/desktop/hyprland.nix"
  ])
  ++ lib.optionals hostSpec.isWork (map lib.custom.relativeToRoot [
    "home/user/features/dev/work-tools.nix"
  ]);
```

### Feature Best Practices

1. **Keep features focused** - One concern per feature
2. **Document dependencies** - Note required packages/services
3. **Use lib.mkIf for options** - Conditional configuration within features
4. **Group related configuration** - Keep related settings together

Example:
```nix
# home/user/features/dev/docker.nix
{ pkgs, config, lib, ... }:
{
  home.packages = with pkgs; [
    docker
    docker-compose
    lazydocker
  ];
  
  # Only set these if Docker is actually available on the system
  programs.zsh.shellAliases = lib.mkIf (config.home.packages ? pkgs.docker) {
    d = "docker";
    dc = "docker-compose";
  };
}
```

---

## Managing Packages

### Adding System Packages

For system-wide packages, add to NixOS configuration:

```nix
# hosts/snow/default.nix
{
  environment.systemPackages = with pkgs; [
    vim
    git
    htop
  ];
}
```

Or in a module:
```nix
# modules/nixos/packages.nix
{ pkgs, ... }:
{
  environment.systemPackages = with pkgs; [
    # System utilities
    vim
    git
    htop
  ];
}
```

### Adding User Packages

For user-specific packages, add to home-manager:

```nix
# home/user/features/cli/basics.nix
{ pkgs, ... }:
{
  home.packages = with pkgs; [
    ripgrep
    fd
    bat
  ];
}
```

### Using builtins.attrValues

Prefer `builtins.attrValues` for clarity:

```nix
home.packages = builtins.attrValues {
  inherit (pkgs)
    ripgrep
    fd
    bat
    eza
    ;
};
```

Benefits:
- ✅ Clear what's being installed
- ✅ Each package on its own line
- ✅ Easy to comment out individual packages
- ✅ Trailing semicolon is fine

### Custom Packages

#### 1. Create Package

```nix
# pkgs/my-tool/default.nix
{ pkgs, lib }:

pkgs.stdenv.mkDerivation {
  pname = "my-tool";
  version = "1.0.0";
  
  src = ./.;
  
  buildInputs = [ pkgs.bash ];
  
  installPhase = ''
    mkdir -p $out/bin
    cp my-tool $out/bin/
    chmod +x $out/bin/my-tool
  '';
  
  meta = {
    description = "My custom tool";
    license = lib.licenses.mit;
  };
}
```

#### 2. Use Package

Call it directly in feature modules:

```nix
# home/user/features/dev/my-tools.nix
{ pkgs, lib, ... }:
let
  myTool = pkgs.callPackage (lib.custom.relativeToRoot "pkgs/my-tool") { };
in
{
  home.packages = [ myTool ];
}
```

Or add to overlays for system-wide availability:

```nix
# overlays/default.nix
{inputs, ...}: {
  custom-packages = final: prev: {
    my-tool = prev.callPackage ../pkgs/my-tool { };
  };
}
```

Then use anywhere:
```nix
home.packages = [ pkgs.my-tool ];
```

### Package Scripts

See `pkgs/custom-scripts/README.md` for the scripts system.

Quick example:
```nix
# pkgs/custom-scripts/default.nix
{ pkgs, lib }:
let
  makeScript = name: file: 
    pkgs.writeShellScriptBin name (builtins.readFile file);

  scripts = {
    my-script = makeScript "my-script" ./scripts/my-script;
  };
in
{
  inherit scripts;
  all = pkgs.buildEnv {
    name = "custom-scripts";
    paths = builtins.attrValues scripts;
  };
}
```

Use in features:
```nix
# home/user/features/cli/scripts.nix
{ pkgs, lib, ... }:
let
  customScripts = pkgs.callPackage (lib.custom.relativeToRoot "pkgs/custom-scripts") { };
in
{
  home.packages = [ customScripts.all ];
}
```

---

## Common Tasks

### Updating the System

```bash
# Update flake inputs
nix flake update

# Update specific input
nix flake lock --update-input nixpkgs

# Build and check
nh os build

# Switch to new configuration
nh os switch
```

### Cleaning Old Generations

```bash
# Clean system and user profiles
nh clean all --keep 5

# Clean only system
nh clean system --keep 5

# Clean only user
nh clean user --keep 5
```

### Testing Changes

```bash
# Check for errors
nix flake check

# Build without switching
nh os build

# Build and show differences
nh os build --show-trace

# Test in VM (if configured)
nixos-rebuild build-vm --flake .#snow
```

### Reverting Changes

```bash
# List generations
sudo nix-env --list-generations --profile /nix/var/nix/profiles/system

# Rollback to previous generation
sudo nixos-rebuild switch --rollback

# Switch to specific generation
sudo nix-env --profile /nix/var/nix/profiles/system --switch-generation 123
```

### Adding Optional Modules

```nix
# hosts/snow/default.nix
{
  imports = [
    ../common/desktop.nix
    ../common/users/user
    
    # Add optional features
    ../common/optional/steam.nix
    ../common/optional/bluetooth.nix
    
    ./hardware-configuration.nix
  ];
}
```

### Removing Optional Modules

Just remove or comment out the import:

```nix
{
  imports = [
    ../common/desktop.nix
    ../common/users/user
    
    # ../common/optional/steam.nix  # Commented out
    
    ./hardware-configuration.nix
  ];
}
```

### Temporary Packages

```bash
# Run package without installing
nix run nixpkgs#cowsay

# Open shell with packages
nix shell nixpkgs#cowsay nixpkgs#fortune

# Dev shell with packages
nix develop
```

---

## Heim Alignment

This configuration follows [heim](https://github.com/zacharyarnaise/heim)'s patterns:

### ✅ Explicit Imports

**Do:**
```nix
# hosts/snow/default.nix
{
  imports = [
    ../common/desktop.nix
    ../common/users/user
    ./hardware-configuration.nix
  ];
}
```

**Don't:**
```nix
# Automatic imports based on conditions
imports = if hostSpec.kind == "desktop" then [...] else [...]
```

### ✅ Feature-Based Organization

**Do:**
```
home/user/features/
├── cli/basics.nix
├── dev/python.nix
└── media/mpv.nix
```

**Don't:**
```
home/user/packages.nix  # Everything in one file
```

### ✅ Minimal Abstractions

**Do:**
```nix
let
  username = "user";
in
{
  users.users.${username} = { ... };
}
```

**Don't:**
```nix
# Complex helper functions
lib.custom.mkUser { name = "user"; groups = [...]; ... }
```

### ✅ Module Arguments

**Do:**
```nix
# flake.nix
specialArgs = {
  inherit lib inputs outputs;
  configRev = self.shortRev or "unknown";
};

# No username in specialArgs - hardcode it
```

**Don't:**
```nix
specialArgs = {
  inherit username hostname;  # Too much in specialArgs
};
```

### ✅ hostSpec Pattern

**Do:**
```nix
# User config
home-manager.users.${username} = { hostSpec, ... }: {
  inherit hostSpec;  # Makes config.hostSpec available
  
  imports = [...];
};

# In submodules
{ config, ... }:
{
  home.packages = lib.optionals (config.hostSpec.kind == "desktop") [
    pkgs.gui-tool
  ];
}
```

**Don't:**
```nix
# Passing hostSpec to every module
{ hostSpec, ... }:  # In every submodule
```

### ✅ Presets for Common Configs

**Do:**
```nix
# hosts/common/desktop.nix
{
  imports = [
    ./global
    ./optional/pipewire.nix
    ./optional/wayland.nix
  ];
}

# Use in host
{
  imports = [ ../common/desktop.nix ];
}
```

### Key Patterns Summary

| Pattern | Heim Way | Not Heim Way |
|---------|----------|--------------|
| Imports | Explicit at host level | Conditional in modules |
| Features | Separate files by purpose | One big config file |
| Arguments | Minimal specialArgs | Everything in specialArgs |
| Helpers | Inline `let` bindings | Complex lib functions |
| Packages | In pkgs/ directory | Inline definitions |
| hostSpec | Inherit at top level | Pass as argument |

---

## Troubleshooting

### Build Errors

#### Infinite Recursion
```
error: infinite recursion encountered
```

**Fix:** Check for circular imports between modules.

```bash
# Find the cycle
nix flake check --show-trace
```

#### Missing Attribute
```
error: attribute 'packageName' missing
```

**Fix:** Check package name spelling, or if it exists in nixpkgs:

```bash
nix search nixpkgs packageName
```

#### Option Does Not Exist
```
error: The option 'some.option' does not exist
```

**Fix:** Make sure you've imported the module that defines the option.

### Runtime Issues

#### Service Won't Start

```bash
# Check service status
systemctl status service-name

# Check logs
journalctl -u service-name

# Check configuration
systemctl cat service-name
```

#### Package Not Available

```bash
# Verify package is in PATH
echo $PATH

# Check if package is installed
which package-name

# Rebuild home-manager
home-manager switch --flake .#user@snow
```

### Common Mistakes

1. **Forgetting to import modules/common**
   ```nix
   # In home-manager config, must import both:
   imports = (map lib.custom.relativeToRoot [
     "modules/home-manager"
     "modules/common"  # Don't forget this!
   ]);
   ```

2. **Wrong path separators**
   ```nix
   # Wrong: Using _ instead of /
   lib.custom.relativeToRoot "modules_nixos"
   
   # Correct: Use / for directory separators
   lib.custom.relativeToRoot "modules/nixos"
   ```

3. **Missing inherit hostSpec**
   ```nix
   # Must inherit hostSpec to make it available to submodules
   home-manager.users.${username} = { hostSpec, ... }: {
     inherit hostSpec;  # Don't forget this!
     imports = [...];
   };
   ```

4. **Forgetting to register in flake**
   ```nix
   # After creating new host/user, add to flake.nix:
   nixosConfigurations = lib.listToAttrs [
     (mkNixos "newhostname")  # Add this
   ];
   ```

---

## Resources

### Documentation

- [NixOS Manual](https://nixos.org/manual/nixos/stable/)
- [Home-Manager Manual](https://nix-community.github.io/home-manager/)
- [Nix Pills](https://nixos.org/guides/nix-pills/)
- [NixOS Wiki](https://nixos.wiki/)

### Inspirations

- [heim](https://github.com/zacharyarnaise/heim) - Primary pattern inspiration
- [Misterio77's config](https://github.com/Misterio77/nix-config) - Well-organized examples
- [EmergentMind's config](https://github.com/EmergentMind/nix-config) - Host spec system

### Community

- [NixOS Discourse](https://discourse.nixos.org/)
- [r/NixOS](https://www.reddit.com/r/NixOS/)
- [NixOS Matrix](https://matrix.to/#/#community:nixos.org)

### Tools

- [nh](https://github.com/viperML/nh) - NixOS helper (used in this config)
- [nix-search](https://search.nixos.org/) - Search packages
- [home-manager](https://github.com/nix-community/home-manager) - User environment manager

---

## Contributing

When modifying this configuration:

1. **Follow heim patterns** - Keep changes aligned with the established structure
2. **Test thoroughly** - Use `nix flake check` and `nh os build` before switching
3. **Document changes** - Update README if adding new patterns
4. **Keep it simple** - Prefer clarity over cleverness

---

## License

This configuration is provided as-is for personal use and learning. Feel free to use it as a reference or starting point for your own configuration.

---

## Acknowledgments

- [heim](https://github.com/zacharyarnaise/heim) for the excellent organizational patterns
- The NixOS community for the amazing ecosystem
- All the maintainers of the packages and modules used in this configuration
