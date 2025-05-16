# Third-Party Options for Managing macOS Software Distributions in Intune

While Microsoft Intune provides native capabilities for managing macOS devices, many organizations find that third-party tools can enhance and streamline the software distribution process. This document explores various options for managing macOS software distributions in Intune environments.

## Contents
- [Native Intune Capabilities](#native-intune-capabilities)
- [Third-Party Management Tools](#third-party-management-tools)
  - [IntuneBrew](#intunebrew)
  - [Intune Uploader](#intune-uploader)
  - [Pckgr](#pckgr)
  - [PatchMyPC](#patchmypc)
  - [Installomator](#installomator)
  - [Munki](#munki)
- [Comparison](#comparison)
- [Best Practices](#best-practices)

## Native Intune Capabilities

Before discussing third-party options, it's important to understand Intune's native capabilities for macOS software deployment:

- **Line-of-Business (LOB) Apps**: Similar to PKG deployment but with additional management capabilities. Apps can be marked as "managed" which enables app removal when assignments change or devices are unenrolled. Requires packages to be signed with a Developer ID Installer certificate.

- **macOS app (PKG)**: Deploys .pkg installer files directly from Intune. Allows for a pre or post install script to be added and run with the installation process.
  
- **macOS app (DMG)**: Supports deployment of .dmg files containing .app files. This feature requires the Microsoft Intune agent for macOS.

- **Mac App Store Apps**: Deploy applications from the Mac App Store via Apple Business Manager integration.

Despite these improvements, Intune still has limitations when it comes to macOS application management, including:
- Limited automation for update management
- Lack of a comprehensive self-service portal
- Challenges with complex applications that don't neatly fit the .pkg or .dmg format
- No unified solution for both Windows and macOS environments

## Third-Party Management Tools

### IntuneBrew

IntuneBrew leverages the power of Homebrew, a popular package manager for macOS, to integrate with Microsoft Intune.

**Key Features:**
- Simplifies deployment of macOS applications through Homebrew's package ecosystem
- Provides an intuitive platform for managing macOS apps
- Helps with packaging macOS apps for Intune deployment
- Offers documentation on best practices for packaging

**Website:** [IntuneBrew](https://www.intunebrew.com/)

IntuneBrew's focus is on streamlining the process of creating Intune-ready packages for macOS and provides resources to help administrators navigate the complexities of macOS app deployment in Intune.

### Intune Uploader

Intune Uploader is a set of custom processors for AutoPkg that's focused on Intune management, enabling automation of application packaging and deployment to Intune.

**Key Features:**
- Integrates with AutoPkg for automatic app packaging
- Supports app version management in Intune
- Includes a processor called IntuneAppCleaner to remove old versions of applications
- Automates the creation and assignment of applications in Intune
- Supports both LOB and PKG deployment types

**Website:** [Intune Uploader](https://almenscorner.io/intune-uploader/)

Intune Uploader is particularly useful for organizations that want to automate their application management workflow with minimal manual intervention. It leverages AutoPkg's recipe system to standardize and automate app deployment processes.

### Pckgr

Pckgr is an application deployment solution designed to simplify the deployment and updating of applications within Microsoft Intune. This solution is based off an open-source project called Installomator. (See below for more details on that.)

**Key Features:**
- Allows deployment and updating of applications from anywhere
- For macOS, integrates with Installomator to manage software on Mac devices
- Eliminates the need for .pkg or .dmg files by using shell scripts
- Ensures applications stay updated automatically
- Provides seamless integration with Intune for managing both Windows and Mac applications

**Website:** [Pckgr](https://intunepckgr.com/)

Pckgr's approach of using shell scripts with Installomator rather than traditional package files makes it a flexible option for organizations that need simplified app management across platforms.

### PatchMyPC

PatchMyPC provides third-party patch management solutions that extend to Intune environments, though its macOS support is still evolving.

**Key Features:**
- Offers a catalog of supported applications for patch management
- Provides automation for application updates
- Integrates with Microsoft Intune for deployment
- Primarily focused on Windows with growing macOS support

**Website:** [PatchMyPC](https://patchmypc.com/)

While PatchMyPC is well-established in the Windows ecosystem, its macOS support is less comprehensive than some of the more Mac-focused solutions. However, for organizations primarily using Windows with some macOS devices, it can provide a unified update management solution.

### Installomator

Installomator is a tool for macOS application deployment that can be integrated with Intune through shell scripts. Notably, Pckgr uses Installomator as its underlying mechanism for macOS app management.

**Key Features:**
- Open-source tool for macOS application deployment
- Works through shell scripts that can be deployed via Intune
- Handles installation and updates of numerous macOS applications
- Can be automated and integrated with various MDM solutions

**GitHub Repository:** [Installomator](https://github.com/Installomator/Installomator)

Installomator provides a lightweight, script-based approach to application management that can work well in Intune environments, especially when combined with other tools like Pckgr or custom scripting solutions.

### Munki

Munki is a robust, open-source software management system for macOS that can be integrated with Intune for comprehensive application management.

**Key Features:**
- Complete package management system for macOS
- Can be deployed and managed through Intune
- Supports a wide range of installation methods including PKG, DMG, and app bundles
- Includes a self-service portal for users
- Can be hosted in cloud storage like Azure Blob Storage

**Website:** [Munki](https://www.munki.org/munki/)

Munki offers more comprehensive macOS application management capabilities than Intune's native tools but requires additional setup and infrastructure. Organizations can deploy Munki via Intune and then use it as the primary mechanism for software distribution to macOS devices.

## Comparison

| Tool | Focus | Integration Model | Self-Service | Auto-Updates | Best For |
|------|-------|------------------|--------------|--------------|----------|
| **IntuneBrew** | macOS packaging | Documentation/Guidance | No | No | Teams needing help with macOS packaging for Intune |
| **Intune Uploader** | Automation | AutoPkg integration | No | Yes | Organizations with existing AutoPkg workflows |
| **Pckgr** | Deployment | Installomator-based scripts | No | Yes | Simple deployments across platforms |
| **PatchMyPC** | Patch management | Direct Intune integration | No | Yes | Organizations primarily managing Windows with some Macs |
| **Installomator** | App management | Script-based | No | Yes | Script-friendly environments |
| **Munki** | Complete software management | Middleware/parallel system | Yes | Yes | Environments needing comprehensive macOS management |

## Best Practices

When selecting a third-party solution for managing macOS software distributions in Intune, consider the following best practices:

1. **Assess your environment**: The right solution depends on your mix of devices, existing infrastructure, and IT team capabilities.

2. **Consider scale**: Some solutions work better at scale than others. For example, Intune Uploader with AutoPkg can significantly reduce manual work in large environments.

3. **Evaluate security requirements**: Ensure the solution meets your organization's security standards, especially regarding application signing and validation.

4. **Plan for the future**: Consider how the solution will handle upcoming macOS versions and changes to Intune.

5. **Test thoroughly**: Implement a pilot program before full deployment to identify any issues specific to your environment.

6. **Document your approach**: Create clear documentation about your implementation, including how applications are packaged, deployed, and updated.

7. **Consider a hybrid approach**: Many organizations successfully use multiple tools together, such as Intune for basic management with Munki or Installomator for software distribution.

Ultimately, the best approach depends on your specific requirements, existing investments, and the expertise available within your IT team. Many organizations find that a combination of tools provides the most comprehensive solution for managing macOS software distributions in an Intune environment.
