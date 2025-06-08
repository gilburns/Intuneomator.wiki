# Intuneomator Wiki

Welcome to the Intuneomator documentation! This tool automates the deployment of macOS applications through Microsoft Intune using Installomator labels.

## 📋 Table of Contents

### Getting Started
- [Initial Setup](Initial-Setup.md) - First-time configuration and authentication
- [Creating Your First Automation](Creating-Your-First-Automation.md) - Step-by-step automation setup

### User Interface Guides
- [Main Window](Main-Window.md) - Overview of the primary interface
- [App Edit Interface](App-Edit-Interface.md) - Configuring individual app automations
- [Settings & Configuration](Settings-Configuration.md) - Global application settings
- [Certificate Management](Certificate-Management.md) - Setting up authentication certificates

### Advanced Features
- [Script Management](Script-Management.md) - Pre/post installation scripts
- [Group Assignments](Group-Assignments.md) - Targeting specific user/device groups
- [Schedule Editor](Schedule-Editor.md) - Automating execution timing
- [Statistics & Monitoring](Statistics-Monitoring.md) - Tracking usage and performance

### Troubleshooting
- [Common Issues](Common-Issues.md) - Solutions to frequent problems
- [Log Analysis](Log-Analysis.md) - Understanding system logs
- [Permission Problems](Permission-Problems.md) - Resolving authentication issues

### Architecture & Development
- [System Architecture](System-Architecture.md) - How Intuneomator works
- [XPC Service Communication](XPC-Service-Communication.md) - Inter-process communication
- [File Structure](File-Structure.md) - Understanding the app's file organization

## 🚀 Quick Start

1. **[Initial Setup](Initial-Setup.md)** - Configure authentication and basic settings
2. **[Creating Your First Automation](Creating-Your-First-Automation.md)** - Set up your first app automation
3. **[Main Window](Main-Window.md)** - Learn the primary interface

## 💡 Key Features

- **Installomator Integration**: Supports 900+ pre-configured application labels
- **Multiple Deployment Types**: DMG, PKG, and Line of Business (LOB) delivery
- **Architecture Support**: Universal, ARM64, and Intel  targeting
- **PKG Building**: Convert DMG to PKG to utilize the pre/post script functionality
- **Universal PKG**: Convert two separate apps (ARM and Intel) into a single universal PKG
- **Automated Scheduling**: Set up recurring automation runs
- **Script Support**: Pre/post installation scripts for PKG type deployments
- **Group Targeting**: Precise user and device group assignments
- **Filters**: Add filters into the targeting with groups for LOB type deployments
- **Multiple Auth types**: Choose between supported authentication types
	- Certificates
	- Secret Keys
- **Teams Integration**: Automated notifications and reporting

## 🔗 Related Resources

- [Installomator Project](https://github.com/Installomator/Installomator)
- [Microsoft Graph API Documentation](https://docs.microsoft.com/en-us/graph/)
- [Intune App Deployment Guide](https://docs.microsoft.com/en-us/mem/intune/apps/)

---

*For additional support, check the [Common Issues](Common-Issues.md) page or review the application logs as described in [Log Analysis](Log-Analysis.md).*