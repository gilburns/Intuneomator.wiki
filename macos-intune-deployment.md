# macOS Software Distribution with Intune

This guide covers the three primary methods for distributing macOS software through Microsoft Intune:

- [Line of Business Apps](#line-of-business-apps)
- [PKG Packages](#pkg-packages)
- [DMG Files](#dmg-files)

Each method has specific use cases, advantages, and limitations that will be covered in detail.

## Line of Business Apps

Line of Business (LOB) apps in Intune allow you to deploy signed and notarized PKG files directly to macOS devices.

### Overview

LOB app deployment in Intune is for deploying signed PKG applications that install a single app to the /Applications directory. This method is ideal for deploying standard applications that have been properly signed with a Developer ID Installer certificate.

### Requirements

- The PKG file must be signed with a "Developer ID Installer" certificate from an Apple Developer account
- The PKG file must contain a component package or multiple packages
- The PKG must contain a payload (packages without a payload will attempt to reinstall indefinitely)
- The PKG must not contain a bundle, disk image, or .app file
- Maximum size: 8GB (though keeping packages under 2GB is recommended for reliability)
- The PKG must install to the /Applications directory

### Process

1. **Prepare the PKG File**:
   - Ensure your PKG is properly signed with a Developer ID Installer certificate
   - Verify it meets all the requirements listed above
   - Test the PKG installation locally

2. **Create the LOB App in Intune**:
   - Navigate to **Intune portal** > **Apps** > **All apps** > **Create**
   - Under "Other app types," select **Line-of-business app**
   - Click **Select app package file** and choose your .pkg file
   - Fill in required metadata (name, description, publisher, etc.)
   - Configure "Install as managed" option if applicable (macOS 11 and higher)
   - Configure assignment details

3. **Deploy to Devices**:
   - Assign the app to relevant groups
   - Select installation type (Required, Available for enrolled devices, or Uninstall)

### Advantages

- Direct deployment without requiring external hosting
- Ability to uninstall apps (when "Install as managed" is set to "Yes")
- Simpler deployment than shell scripts
- Good for standard applications with straightforward installation

### Limitations

- Limited to PKG files that install a single app to /Applications
- No support for pre/post-installation scripts
- Not suitable for applications requiring complex setup

### Best Practices

- Use code signing to ensure app integrity and security
- Test deployment on a small group before full rollout
- Use the "Install as managed" option when possible for better app lifecycle management

### Resources

- [Microsoft Documentation: Add macOS LOB app to Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/lob-apps-macos)
- [Apple Developer Documentation: Code Signing](https://developer.apple.com/documentation/security/code_signing)

## PKG Packages

Intune supports deploying unmanaged PKG files that don't meet the requirements for LOB apps, offering more flexibility for complex installations.

### Overview

Unmanaged PKG deployments in Intune allow you to deploy PKG files that include multiple apps, custom installation paths, or require pre/post-installation scripts. This method provides greater flexibility compared to the LOB app approach.

### Requirements

- PKG file (can be signed or unsigned)
- The PKG file must be smaller than 8GB
- Microsoft Intune management agent version 2308.006 or greater must be installed
- The PKG file must run successfully using the installer command in Terminal

### Process

1. **Prepare the PKG File**:
   - Create or obtain your PKG file
   - Test the PKG installation locally

2. **Add the PKG App in Intune**:
   - Navigate to **Intune portal** > **Apps** > **macOS** > **Add**
   - Select **macOS app (PKG)** as the App Type
   - Upload your PKG file
   - Fill in required metadata (name, description, publisher, etc.)
   - Configure detection rules, including app bundle ID and version
   - Add pre-installation or post-installation scripts if needed
   - Configure "Ignore app version" setting based on your needs

3. **Deploy to Devices**:
   - Assign the app to relevant groups (Required or Available)
   - Configure assignment details

### Advantages

- Supports complex installation scenarios
- Can deploy unsigned packages, packages without payload, and component packages
- Supports custom installation paths (not limited to /Applications)
- Allows for pre-installation and post-installation scripts
- Direct upload to Intune without external hosting

### Limitations

- Uninstall assignment type is not available
- More complex to set up correctly compared to LOB apps
- Requires proper detection rule configuration

### Best Practices

- Use pre-installation scripts for environment validation
- Include detailed logging in your scripts
- Configure detection rules carefully to ensure proper installation reporting
- Set "Ignore app version" appropriately based on whether the app auto-updates
- Test thoroughly before deployment

### Resources

- [Microsoft Documentation: Add an unmanaged macOS PKG app to Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/macos-unmanaged-pkg)
- [Apple Developer Documentation: Package Installer](https://developer.apple.com/documentation/packagekit)

## DMG Files

DMG (Disk Image) files are directly supported in Intune and can be deployed to managed macOS devices.

### Overview

DMG deployment in Intune allows you to upload disk image files containing applications directly to Intune and deploy them to managed macOS devices. This is ideal for standard macOS applications distributed as DMG files.

### Requirements

- The DMG file must contain one or more .app files
- Full disk access permission is required to update or delete DMG apps (automatically requested on macOS 13+)
- DMG file should be smaller than 2GB
- Microsoft Intune management agent must be installed on the device
- A single DMG should only contain a single application or multiple interdependent applications

### Process

1. **Prepare the DMG File**:
   - Ensure your DMG contains the application(s) you want to deploy
   - Identify the app bundle ID and version for detection rules

2. **Add the DMG App in Intune**:
   - Navigate to **Intune portal** > **Apps** > **macOS** > **Add**
   - Select **macOS app (DMG)** as the App Type
   - Upload your DMG file
   - Fill in required metadata (name, description, publisher, etc.)
   - Configure detection rules, including app bundle ID and version
   - Configure "Ignore app version" setting based on your needs
   - Add all included app bundle IDs and versions for detection

3. **Deploy to Devices**:
   - Assign the app to relevant groups (Required or Uninstall)
   - Configure assignment details

### Advantages

- Direct upload to Intune without external hosting
- Simpler configuration than legacy script-based approaches
- Works with the common DMG distribution format
- Native support for the format many macOS applications are distributed in

### Limitations

- Only Required and Uninstall assignments are available (no Available option)
- Full disk access permission is needed for updating/deleting apps
- Some DMG apps may display warnings to end-users on launch
- If multiple independent apps are deployed using the same DMG, failure to install one will cause others to be reinstalled

### Best Practices

- Configure "Ignore app version" setting appropriately:
  - Set to "Yes" for apps that have an auto-update mechanism
  - Set to "No" for apps you want to manage versions through Intune
- Include all app bundle IDs in the detection rules for proper installation reporting
- Test deployment on a small group before full rollout
- For apps with frequent updates, consider your update strategy

### Resources

- [Microsoft Documentation: Add a macOS DMG app to Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/lob-apps-macos-dmg)
- [Apple Developer Documentation: Disk Images](https://developer.apple.com/documentation/diskimages)

## Comparison of Deployment Methods

| Feature | Line of Business | PKG (Unmanaged) | DMG |
|---------|-----------------|-----------------|-----|
| Complexity | Low | Medium | Medium |
| Installation Flexibility | Limited | High | Limited |
| Pre/Post Scripts | No | Yes | No |
| System Modifications | Limited | Extensive | Limited |
| Uninstall Support | Yes (if managed) | No | Yes |
| Best For | Single app PKGs that install to /Applications | Complex installations, custom paths | Standard macOS apps |

## Troubleshooting Tips

### General Troubleshooting

1. **Check Device Logs**:
   - Review device logs in Intune portal
   - Check local logs on the device  
   (PKG and DMG types will install with the Intune Agent. Logs go here: /Library/Logs/Microsoft/Intune)
   - For macOS 11 and later, check the installation logs in Console.app

2. **Verify Requirements**:
   - Ensure the Microsoft Intune management agent is installed and up to date
   - Verify file size is under the recommended limits (2GB preferred)
   - Check that the device is properly enrolled in Intune

3. **Check Signing Certificates**:
   - Verify applications are properly signed where required
   - Ensure certificates haven't expired

### LOB App Issues

- Verify the PKG file is signed with a Developer ID Installer certificate
- Check that the PKG file installs to the /Applications directory
- Ensure the PKG contains an Application payload that installs to /Applications
- If no error messages appear but app isn't installing, check if the PKG info file contains required information (CFBundleVersion and install-location)

### PKG Issues

- Run the PKG manually on a test device to verify functionality
- Check pre/post script syntax if used (pre-install script must exit with code 0)
- Verify detection rules are properly configured with the correct bundle ID and version
- For multiple apps in a PKG, ensure all are listed in the Included apps section

### DMG Issues

- Ensure DMG contains app files (not PKG files)
- For detection issues, verify the correct bundle ID and version are configured

## Resources and Documentation

### Microsoft Documentation

- [Microsoft Endpoint Manager Admin Center](https://endpoint.microsoft.com/)
- [Intune macOS Management Documentation](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/deployment-guide-platform-macos)
- [Intune App Management](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-add)

### Apple Documentation

- [Apple Enterprise Developer Program](https://developer.apple.com/programs/enterprise/)
- [macOS Deployment Reference](https://support.apple.com/guide/deployment-reference-macos/welcome/web)
- [Code Signing Requirements](https://developer.apple.com/documentation/security/code_signing)

### Community Resources

- [MacAdmins Slack](https://www.macadmins.org/)
- [r/Intune Subreddit](https://www.reddit.com/r/Intune/)
- [Mac Enterprise GitHub Repository](https://github.com/macadmins/mdm-documentation)

## Best Practices Summary

1. **Testing**:
   - Always test on a small group before wide deployment
   - Create a testing environment that mirrors production

2. **Monitoring**:
   - Implement proper logging in all deployment methods
   - Monitor deployment success rates

3. **Security**:
   - Always use code signing where applicable
   - Implement checksum verification for critical applications
   - Follow principle of least privilege for installation processes

4. **Performance**:
   - Keep package sizes manageable (under 2GB when possible)
   - Consider bandwidth limitations for device deployment

5. **Documentation**:
   - Document all deployment procedures
   - Keep records of app versions and changes
   - Document troubleshooting steps for common issues

## Conclusion

Selecting the right deployment method depends on your specific requirements, app complexity, and management needs. 

- **Line of Business apps** offer simplicity for standard PKG files that install a single app to the /Applications directory
- **Unmanaged PKG** provides flexibility for complex installations with custom scripts and paths
- **DMG** allows for direct deployment of disk image files containing applications, which is a common distribution format for macOS software

By understanding the strengths and limitations of each approach, you can create effective deployment strategies for your macOS environment managed through Microsoft Intune.