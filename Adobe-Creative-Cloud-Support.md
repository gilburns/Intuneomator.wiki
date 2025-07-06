# Adobe Creative Cloud Support

Intuneomator now includes specialized support for Adobe Creative Cloud Desktop, addressing Adobe's non-standard installation process that differs from typical macOS applications.

![Adobe Creative Cloud Edit](images/adobe-cc-edit.png)

## Overview

Adobe Creative Cloud Desktop uses a unique installation method that requires special handling to work properly with Microsoft Intune. Intuneomator automatically detects and processes Adobe Creative Cloud installations using the `adobecreativeclouddesktop` label.

## What's Supported

- **Adobe Creative Cloud Desktop**: Full support for the main Creative Cloud installer
- **Automatic Detection**: Intuneomator recognizes Adobe installers and applies special processing
- **Custom Package Creation**: Generates proper installer packages that work with Intune's deployment system
- **Silent Installation**: Ensures Adobe installers run silently during device deployment

## How It Works

When processing the `adobecreativeclouddesktop` label, Intuneomator:

1. **Detects Adobe Format**: Recognizes Adobe's unique installer structure
2. **Extracts Metadata**: Reads Adobe's ApplicationInfo.xml for proper app identification
3. **Copies All Resources**: Includes all necessary files and folders, not just the app bundle
4. **Creates Custom Scripts**: Generates specialized installation scripts for Adobe's installer
5. **Packages for Intune**: Creates PKG files compatible with Microsoft Intune deployment

## Using Adobe Creative Cloud

To deploy Adobe Creative Cloud Desktop:

1. Add the `adobecreativeclouddesktop` label to your managed titles
2. Configure the label with your Adobe Creative Cloud installer DMG
3. Run automation as normal - Intuneomator will automatically handle the special processing
4. The resulting package will be uploaded to Intune and ready for deployment

## Technical Details

Adobe Creative Cloud requires special handling because:
- It doesn't follow standard macOS app installation patterns
- The installer includes multiple components and support files
- Adobe's installer expects all resources to be available during installation
- Standard packaging methods don't work with Adobe's installation process
- Universal PKG is **NOT** supported for Adobe Creative Cloud PKG deployment

Intuneomator's Adobe support addresses these challenges automatically, requiring no additional configuration from administrators.

## Requirements

- Adobe Creative Cloud Desktop installer DMG
- Valid Adobe licensing for your organization
- Standard Intuneomator setup with Microsoft Intune integration

---

*Adobe Creative Cloud Desktop support is available starting in Intuneomator version 1.0.1.x*