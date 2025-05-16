# Choosing Between DMG and PKG Deployment Types in Intune for macOS
 
## Introduction

When deploying applications to macOS devices through Microsoft Intune, administrators often encounter vendors offering both DMG (Apple Disk Image) and PKG (Package) file formats for the same application. While both formats ultimately install the same application to the /Applications folder, they differ in their installation methodology, management capabilities, and uninstall options. This guide focuses on the key differences to help you choose the right format for your environment.

## Quick Comparison

| Feature | DMG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="20"> |
|---------|-----|-----|
| Installation Method | Direct copy of .app file to /Applications | Structured installation with potential scripting |
| Scripting Capabilities | No pre/post-installation scripts | Supports pre/post-installation scripts |
| Uninstall via Intune | Supports uninstallation | Uninstall not supported for unmanaged PKG |
| File Size Limit in Intune | 8GB | 8GB for unmanaged PKG |
| Installation Customization | None | Extensive with pre and post scripts |

## Key Differences

### 1. Installation Methodology

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20">**DMG Deployment**:
- Simple copy operation of the .app file to the /Applications folder
- Minimal system interaction beyond the file copy
- No installation scripting capability

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="20">**PKG Deployment**:
- Runs an installer that can perform multiple operations
- Can execute pre and post-installation scripts
- Provides more structured and controlled installation process

### 2. Script Support

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20">**DMG Deployment**:
- No built-in scripting capabilities
- Cannot perform additional actions beyond copying the application

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="20">**PKG Deployment**:
- Supports pre-installation scripts (must have exit code 0 for installation to proceed)
- Supports post-installation scripts for configuration and setup
- Can perform system modifications, create additional files, or configure settings

### 3. Uninstall Capabilities

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20">**DMG Deployment**:
- Supports uninstallation through Intune
- Can be assigned the "Uninstall" action to remove the application

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="20">**PKG Deployment (Unmanaged)**:
- Does not support direct uninstallation through Intune
- Requires manual removal or deployment of a separate uninstallation script
- Applications remain on the device even after MDM profile removal

### 4. Size Limitations (Same for both types)

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20">**DMG Deployment**:
- Supports up to 8GB for DMG files

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="20">**PKG Deployment**:
- Supports up to 8GB for unmanaged PKG files

## When to Choose DMG Deployment

### Best Scenarios for DMG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="30">

1. **Simple Application Management**: When you need straightforward installation and removal capabilities.

2. **Lifecycle Management**: When you want the ability to uninstall applications through Intune directly.

3. **Standard Applications**: For applications that don't require additional configuration beyond being placed in the /Applications folder.

4. **Default Configuration**: When using the application's default settings is acceptable without customization.

## When to Choose PKG Deployment

### Best Scenarios for PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="20"> | PKG <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="20">

1. **Installation Customization**: When you need to run scripts that configure the application during installation.

2. **System Integration**: When the application requires additional components or configurations beyond simply copying files.

3. **Custom Configuration**: When you need to customize the application's installation or default settings.

## Decision Framework

When a vendor offers both formats and the application will be installed to the /Applications folder regardless of the format chosen, consider these questions:

1. **Do you need installation scripting?**
   - If yes → Choose PKG
   - If no → Consider DMG

2. **Is uninstallation through Intune important?**
   - If yes → Choose DMG
   - If no → Either format works

3. **Will you need to customize the installation?**
   - If yes → Choose PKG
   - If no → Consider DMG

## Implementation Considerations

### For DMG Deployments

1. **File Content**: The DMG file must contain only .app files.

2. **Bundle ID Verification**: Ensure the app's bundle ID (CFBundleIdentifier) and version are correctly identified for proper installation monitoring.

### For PKG Deployments

1. **Script Testing**: If using pre or post-installation scripts, thoroughly test them before deployment.

2. **Uninstallation Plan**: Since uninstallation isn't supported directly, plan for how you'll remove the application if needed (typically through scripts).

3. **Detection Rules**: Set up proper detection rules to ensure Intune can verify successful installation.

## External Resources

* [Add a macOS DMG app to Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/lob-apps-macos-dmg)
* [Add an unmanaged macOS PKG app to Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/macos-unmanaged-pkg)
* [Deploy DMG Apps for macOS using Intune](https://www.prajwaldesai.com/deploy-dmg-apps-for-macos-using-intune/)
* [Deploy PKG Apps using Intune on macOS Devices](https://www.prajwaldesai.com/deploy-pkg-apps-using-intune-on-macos/)

## Conclusion

When vendors offer both DMG and PKG formats for the same application, your choice should primarily be based on:

1. **DMG for simplicity and uninstall capabilities**: Choose DMG when you need straightforward installation and uninstallation capabilities, with no need for installation customization.

2. **PKG for scripting and customization**: Choose PKG when you need pre/post-installation scripts, custom configuration during installation.

The tradeoff is clear: DMG offers simpler management with uninstallation capability, while PKG offers more powerful customization through scripting but sacrifices the built-in uninstall capability.

For most standard applications where no special configuration is needed, DMG might be the simpler choice. For enterprise deployments requiring customization, PKG's scripting capabilities often outweigh the lack of direct uninstallation support.