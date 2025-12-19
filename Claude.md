# Project Context for Claude

## Overview
This repository contains personal machine setup scripts for automating development environment configuration across Windows, Linux, Raspberry Pi, and WSL systems.

## Important Notes
- **Personal Use**: These scripts are designed for personal use by the repository owner
- **Manual Execution**: Scripts assume manual execution with user oversight
- **Not Production-Ready**: No extensive error handling or rollback mechanisms
- **Destructive Operations**: Some scripts remove packages (e.g., desktop environments on Pi Zero/1)
- **Security Assumptions**: SSH keys generated without passphrases for convenience

## Script Purposes

### setup-linux.sh
Configures Debian/Ubuntu-based systems with:
- SSH keys and config for multiple Raspberry Pi hosts
- Essential development tools
- Platform-specific optimizations (Pi Zero/1/2/4/5, WSL)
- IDE installations (VS Code, Arduino)
- Embedded development tools (ARM toolchain, Pico SDK)
- AI assistants (GitHub Copilot, Claude)

### setup-windows.ps1
Configures Windows 10/11 with:
- WSL setup and Linux environment
- SSH keys and config matching Linux setup
- Development tools via winget
- IDE installations
- USBIPD for USB device access in WSL

## Design Philosophy
- Idempotent: Safe to run multiple times
- Selective: Installs heavy tools only on systems with 4GB+ RAM
- Platform-aware: Adapts to Raspberry Pi models and WSL
- Consistent: Same SSH config and tools across all machines

## Copyright
Copyright © 2024. All rights reserved.
