# Installomator

## Connection to Intuneomator:  

To fully understand what Intuneomator is doing, you need to have at least a basic understanding of Installomator too. The "label" files that make up Installomator, also make up the basis for Intuneomator.  

## What is Installomator?

[Installomator](https://github.com/Installomator/Installomator/) is a powerful bash script designed for macOS administrators that simplifies the installation and updating of third-party software on Mac computers. Often described as "the one installer script to rule them all," it provides a streamlined method for deploying and managing software in enterprise environments.

Launched in May 2020 by Armin Briegel (scriptingosx), Installomator has grown into a community-driven project with contributions from dozens of Mac administrators worldwide. What started as a solution for Jamf Pro deployments has evolved into a versatile tool that works with various MDM solutions and standalone Mac management.

## The Label System

At the heart of Installomator is its label-based architecture:

### What are Labels?

Labels are modular zsh code fragments that define how to download, verify, and install a specific application. Each label contains:

- **Download URL**: Direct link or logic to find the latest version
- **Expected Team ID**: Apple Developer ID for verification
- **Installation method**: Instructions for proper installation
- **Version detection**: Logic to determine if an update is needed
- **Custom behaviors**: Application-specific settings

### How Labels Work

Instead of maintaining one massive script, Installomator uses a modular approach:

1. Individual label files are stored in the [`fragments`](https://github.com/Installomator/Installomator/tree/main/fragments/labels) directory
2. During build time, these fragments are assembled into the complete `Installomator.sh` script
3. This approach makes maintenance, contributions, and updates much more manageable

### Community Contributions

The label system is designed for community collaboration:

- Contributors can create and submit new labels without needing to understand the entire codebase
- Pull requests for new applications or updates to existing labels are welcomed and reviewed by the core team
- The project has grown from supporting a handful of applications to over 900 labels thanks to community efforts

The Installomator community maintains an active presence in the #installomator channel in the MacAdmins.org Slack, where admins can get support, share tips, and coordinate development efforts.

## How It Works

Installomator operates using a simple label-based system:

1. **Label Selection**: Each application has a unique "label" identifier 
2. **Version Check**: Compares installed version with the latest available online
3. **Download & Verification**: Securely downloads from vendor and verifies code signing
4. **Installation Process**:
   - For DMG/ZIP: Extracts and copies to /Applications
   - For PKG: Installs using macOS installer tool
5. **Cleanup**: Removes temporary files and notifies user of completion

## Basic Usage

```bash
sudo /usr/local/Installomator/Installomator.sh [label]
```

Where `[label]` is the identifier for the application (e.g., `firefox`, `googlechrome`, etc.)

## Configuration Options

Installomator can be customized with variables to control:
- Notification behavior
- Handling of running applications
- Debug modes for testing
- User interaction preferences

## Example

To install the latest version of Firefox:

```bash
sudo /usr/local/Installomator/Installomator.sh firefox
```

---

Installomator is maintained as an open-source project on GitHub with an active community of contributors. The core team includes [Armin Briegel](https://github.com/scriptingosx), [Isaac Ordonez](https://github.com/isaacatmann), [Søren Theilgaard](https://github.com/Theile), [Adam Codega](https://github.com/acodega), [Trevor Sysock](https://github.com/bigmacadmin), and [Bart Reardon](https://github.com/bartreardon), along with numerous [contributions](https://github.com/Installomator/Installomator/graphs/contributors) from many others in the Mac admin community. For detailed documentation and the full list of supported applications, visit the [Installomator GitHub repository](https://github.com/Installomator/Installomator).

To stay up-to-date with the latest developments or get help with Installomator, join the #installomator channel in the [MacAdmins.org Slack](https://macadmins.org).
