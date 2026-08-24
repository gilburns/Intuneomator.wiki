# Intuneomator Wiki

Welcome to the Intuneomator documentation! This tool automates the deployment of macOS applications through Microsoft Intune using [Installomator](https://github.com/Installomator/Installomator/wiki) labels.

## 📋 Table of Contents

### Getting Started
- [Initial Setup](Initial-Setup) - First-time configuration and authentication
- [Creating Your First Automation](Creating-Your-First-Automation) - Step-by-step automation setup
- [F.A.Q.s](FAQ) - Frequently asked questions about Intuneomator

### User Interface Guides
- [Setup Wizard](Setup-Wizard) - Helpful guide for setting up Intuneomator
- [Main Window](Main-Window) - Overview of the primary interface
- [App Edit Interface](App-Edit-Interface) - Configuring individual app automations
- [Settings & Configuration](Settings-Interface-Guide) - Global application settings
- [Certificate Management](Certificate-Generation) - Setting up authentication certificates

### Advanced Features
- [Automatic Metadata](Automatic-Metadata-Lookups) - Metadata lookups from [Installomator Metadata](https://github.com/gilburns/Installomator-Metadata) companion project
- [Script Management](Script-Management) - Pre/post installation scripts
- [Group Assignments](Group-Assignments) - Targeting specific user/device groups
- [Daemon Scheduling](Daemon-Scheduling) - Automating execution timing
- [Application Discovery](App-Discovery-and-Device-Analysis) - Discover application usage in your environment
- [Custom Labels](Custom-Labels) - Extend Intuneomator’s automation to fit your needs
- [Universal Packages](Universal-PKG-Creation) - Combine separate app architectures into one deployment 
- [Adobe CC Installation](Adobe-Creative-Cloud-Support) - Special support for Adobe's non-standard installation methods 
- [Teams Notifications](Teams-Notifications-User-Guide): - Stay on top of the automation with comprehensive notifications

### Reporting
- [App Installation Status](App-Installation-Status-Reporting) - Installation Status Reports for all Intune apps for any platform
- [App Discovery](App-Discovery-and-Device-Analysis) - Intune Discovered Apps device reporting with option to add new automation
- [Custom Attribute & Shell Scripts](Script-Execution-Reporting) - Status reporting for both macOS script types
	
### Management
- [App Categories](App-Category-Management) - Add or Edit custom Intune app categories
- [Custom Attributes](Custom-Attribute-Management) - Manage Intune Custom Attributes for macOS
- [Shell Scripts](Shell-Script-Management) - Manage Intune Shell Scripts for macOS
- [Web Clips](Web-Clip-Manager) - Manage Intune Web Clips for macOS

### Intune Reports Export
- [Reports Export](Reports-Export-Guide) - Export many types of reports from Intune
- [Reports Scheduling](Scheduled-Reports-Guide) - Schedule and delivery the many types of reports from Intune

### Troubleshooting
- [Common Issues](Common-Issues) - Solutions to frequent problems
- [Log Guide](Intuneomator-Logging-Guide) - Understanding Intuneomator logs
- [Permission Problems](Permission-Problems) - Resolving authentication issues

### Architecture & Development
- [System Architecture](System-Architecture) - How Intuneomator works
- [File Structure](File-Structure) - Understanding the app's file organization
- [Installomator Project](Installomator-Integration) - Understend how Intuneomator uses the labels
- [To-Do-List](To-Do-List) - Planned features for potential implementation in future versions

## 🚀 Quick Start

1. **[Initial Setup](Initial-Setup)** - Configure authentication and basic settings
2. **[Creating Your First Automation](Creating-Your-First-Automation)** - Set up your first app automation
3. **[Main Window](Main-Window)** - Learn the primary interface

## 💡 Key Features

- **Installomator Integration**: Supports 900+ pre-configured application labels
- **Multiple Deployment Types**: DMG, PKG, and Line of Business (LOB) delivery
- **CLI App Installation**: Package Installomator labels that install via command-line installer tools into a custom PKG
- **Architecture Support**: Universal, ARM64, and Intel targeting
- **PKG Building**: Convert DMG to PKG to utilize the pre/post script functionality
- **Universal PKG**: Convert two separate apps (ARM and Intel) into a single universal PKG
- **Custom Intune Display Name**: Override the default Installomator label name shown in Intune and Company Portal
- **Single App Policy**: Update the same Intune app record in place across versions instead of creating a new record for every release
- **Pause Automation**: Freeze any automation on its current version without removing its configuration
- **Automation Readiness Detail**: See exactly which required items are missing for apps that aren't ready for automation
- **Automated Scheduling**: Set up recurring automation runs
- **Script Support**: Pre/post installation scripts for PKG type deployments
- **Group Targeting**: Precise user and device group assignments
- **Filters**: Add targeting filters with groups for LOB deployments
- **Multiple Auth types**: Choose between supported authentication types
	- Certificates
	- Secret Keys
- **Teams Integration**: Automated notifications and reporting

## 🔗 Related Resources

- [Intune Mac Deployment Guide](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/deployment-guide-platform-macos)
- [Installomator Project](https://github.com/Installomator/Installomator)
- [Microsoft Graph API Documentation](https://docs.microsoft.com/en-us/graph/)


---

*For additional support, check the [Common Issues](Common-Issues.md) page or review the application logs as described in [Log Analysis](Log-Analysis.md).*