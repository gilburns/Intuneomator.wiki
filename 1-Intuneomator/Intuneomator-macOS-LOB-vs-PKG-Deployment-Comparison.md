# Choosing Between Line of Business and PKG Deployment Types in Intune for macOS

## Introduction

While both Line of Business (LOB) and macOS app (PKG) deployment types in Microsoft Intune utilize PKG files, they serve different purposes and have distinct requirements and capabilities. This guide will help you understand when to choose one over the other for your macOS application deployment needs.

## Quick Comparison

| Feature | Line of Business (LOB) <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/LOB.png" width="20"> | macOS app (PKG) <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="20"> |
|---------|------------------------|-----------------|
| Type | Managed | Unmanaged |
| App Signing | Requires Developer ID Installer certificate | No signing requirement |
| Installation Location | Must install to /Applications folder | Flexible installation location |
| Multiple Apps | Limited support (single app preferred) | Supports complex PKGs with multiple apps |
| Uninstall Capability | Can be uninstalled via Intune (if "Install as managed" = Yes) | No built-in uninstall capability |
| MDM Profile Removal | Apps removed when MDM profile is removed (if managed) | Apps remain when MDM profile is removed |
| Pre/Post-Install Scripts | Not supported | Robust script support |
| File Size Limit | 8GB | 8GB |
| Complexity | Simpler deployment | Handles complex installation scenarios |

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/LOB.png" width="36"> ## When to Choose Line of Business (LOB) Deployment

### Advantages of LOB Deployment

1. **App Management**: When configured as "Install as managed," LOB apps can be remotely uninstalled through Intune and are automatically removed when the MDM profile is removed.

2. **Security**: Requires apps to be signed with a Developer ID Installer certificate, ensuring higher security standards.

3. **Organizational Control**: Better suited for corporate-owned devices where IT needs complete control over the application lifecycle.

4. **Reporting Accuracy**: Provides more reliable detection and status reporting for simple applications.

### Best Use Cases for LOB Deployment

* Simple, single-application PKG installers
* Applications that install directly to the /Applications folder
* Corporate applications where lifecycle management is important
* Scenarios where remote uninstallation capability is required
* When working with signed applications from trusted developers

<img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="36"> ## When to Choose macOS app (PKG) Deployment

### Advantages of PKG Deployment

1. **Flexibility**: Supports more complex PKG files, including those with multiple applications, nested packages, or custom installation locations.

2. **No Signing Requirement**: Can deploy unsigned PKG files, which is useful for internal or custom applications.

3. **Installation Scripts**: Better support for pre-install and post-install scripts for complex deployments.

4. **Simplicity**: Recommended by Microsoft as "a straightforward and easy option" for most scenarios.

### Best Use Cases for PKG Deployment

* Complex packages containing multiple applications
* Applications that don't install to the standard /Applications folder
* Unsigned applications or custom in-house apps
* Packages requiring pre-install or post-install scripts
* When deployment simplicity is prioritized over uninstall capabilities

## Key Considerations for Your Decision

### Application Structure

* **Single App to /Applications**: If your PKG installs a single application to the /Applications folder, LOB deployment may be preferable.
* **Multiple Apps or Custom Locations**: If your PKG installs multiple applications or to non-standard locations, use macOS app (PKG) deployment.

### Certificate Signing

* If your application is signed with a Developer ID Installer certificate, you can use either method.
* For unsigned applications, you must use the macOS app (PKG) deployment.

### App Lifecycle Management

* If you need to remotely uninstall applications or ensure they're removed when a device is unenrolled from MDM, use LOB deployment with "Install as managed" set to Yes.
* Note that unmanaged PKG apps will remain on the device even after MDM profile removal, requiring manual cleanup before device retirement.

### Deployment Complexity

* If your deployment requires complex pre/post-installation scripts, use macOS app (PKG) deployment.
* For simpler deployments, either method will work, but Microsoft often recommends macOS app (PKG) as the more straightforward option.

## Testing Recommendations

Regardless of which deployment method you choose:

1. Install the application first on a test machine manually to verify:
   * Where it installs (check for /Applications folder)
   * The application's BundleID (CFBundleIdentifier)
   * The application's version (CFBundleShortVersionString)

2. Test the deployment on a small group of devices before full rollout.

3. For LOB type installations, check the `/private/var/log/install.log` files for troubleshooting if deployment issues occur.  
For PKG type installations, check the `/Library/Logs/Microsoft/Intune/IntuneMDMDaemon *.log` files for troubleshooting if deployment issues occur.  


## Expert Recommendations

* When in doubt about which method to use, Microsoft generally recommends using the macOS app (PKG) option as it is "a straightforward and easy option" with broader compatibility.

* For organizational apps requiring full lifecycle management and uninstallation capabilities, use Line of Business deployment with "Install as managed" set to Yes.

* Consider using shell scripts for deployment as an alternative approach if both PKG deployment methods fail to meet your requirements.

## External Resources

* [How to add macOS line-of-business apps to Microsoft Intune](https://learn.microsoft.com/en-us/mem/intune/apps/lob-apps-macos)
* [Add an unmanaged macOS PKG app to Microsoft Intune](https://learn.microsoft.com/en-us/mem/intune/apps/macos-unmanaged-pkg)
* [Understanding application types in Microsoft Intune for macOS](https://techcommunity.microsoft.com/blog/intunecustomersuccess/understanding-application-types-in-microsoft-intune-for-macos/4373987)
* [Deploying macOS Line-of-Business and Unmanaged PKG Applications using Intune](https://www.dmtt.blog/post/deploying-macos-line-of-business-pkg-applications-using-intune)

## Conclusion

Both Line of Business and macOS app (PKG) deployment types have their place in your Intune application management strategy. The choice between them should be based on:

1. Your application's structure and installation requirements
2. Whether it's signed with a Developer ID Installer certificate
3. Your need for uninstallation and lifecycle management
4. The complexity of your deployment scenario

By understanding these key differences, you can make a more informed decision about which deployment type best meets your organizational needs for macOS application management.
