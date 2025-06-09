# Universal PKG Creation in Intuneomator

Universal PKG creation allows you to combine separate ARM64 (Apple Silicon) and Intel x86_64 application versions into a single installer package that automatically detects the target Mac's architecture and installs the correct version at deployment time.

## What is a Universal PKG?

For applications that come from the vendor with architecture specific binaries, you can choose to create a Universal PKG with Intuneomator. A Universal PKG is an intelligent installer package that contains both ARM64 and Intel versions of an application. When installed, it automatically:

- Detects whether the target Mac is Apple Silicon (ARM64) or Intel (x86_64)
- Installs only the appropriate version for that architecture
- Provides a seamless installation experience regardless of Mac type
- Eliminates the need to configure separate installers for different Mac types in Intune

![Dual Arch Label](images/dual-arch-application.png)

## Benefits of Universal PKGs

### For IT Administrators
- **Single Package Management**: Setup one Intune deployment instead of maintaining separate ARM64 and Intel deployments
- **Simplified Distribution**: Use the same Intune policy across your entire Mac fleet
- **Reduced Confusion**: No need to identify Mac architecture before deployment
- **Future-Proof**: Handles transitions between Intel and Apple Silicon Macs

### For End Users
- **Automatic Detection**: No need to know your Mac's architecture
- **Faster Installation**: Only the correct version is installed
- **Error Prevention**: Eliminates installing the wrong architecture version

## Prerequisites

Before creating Universal PKGs in Intuneomator, ensure you have:

1. **Dual-Architecture Installomator Label**: The application must have an Installomator label that supports both architectures
2. **Both Architecture Versions Available**: The app developer must provide separate ARM64 and Intel downloads
3. **PKG Deployment Type**: Universal PKG creation only works with PKG deployment (not DMG)

### Identifying Dual-Architecture Apps

In Intuneomator's main table, look for applications showing:
- **Architecture Column**: "Universal" indicator
- **Dual Configuration**: Apps with both standard and Intel-specific configurations

![Dual Arch Label](images/dual-arch-application.png)

## Creating Universal PKGs

### Step 1: Select Your Application
1. Open Intuneomator and locate your desired application in the main table
2. Verify the application is a dual arch label and as not already a PKG. (See above)
3. Double-click the application or select "Edit" from the context menu

![[images/universal-capable-pkg.png]]

### Step 2: Configure Deployment Settings
1. In the Edit view, locate the **Deployment Type** dropdown
2. Select **"PKG (unmanaged package)"** from the dropdown
3. The Universal PKG option will automatically become available on the **Architecture Type**

![[images/universal-pkg-selection.png]]

### Step 3: Choose Universal PKG Deployment
1. In the **Architecture Deployment** dropdown, select **"🪐 Universal PKG"**
2. This tells Intuneomator to create a single package containing both architectures
3. Save your configuration changes

![[images/universal-arch-selection.png]]

### Step 4: Process the Application
1. Ensure your application is in "Ready for automation" status
2. Select the application and click **"Process Selected"** or use scheduled automation
3. Intuneomator will automatically:
   - Download both ARM64 and Intel versions
   - Validate they have matching bundle IDs and versions
   - Create the universal package
   - Upload to Microsoft Intune

![[images/universal-pkg-intune.png]]

## How Universal PKGs Work

### Technical Process
When you select Universal PKG creation, Intuneomator:

1. **Downloads Both Versions**: Retrieves separate ARM64 and Intel application binaries
2. **Validates Compatibility**: Ensures both versions have:
   - Identical bundle identifiers
   - Matching version numbers
   - Valid code signatures
3. **Creates Component Packages**: Builds separate installer components for each architecture
4. **Generates Smart Installer**: Creates a distribution package with JavaScript logic that:
   - Detects the Mac's CPU architecture at install time
   - Automatically selects and installs the appropriate version
   - Hides the architecture selection from the end user

### Installation Behavior
When an end user runs the Universal PKG:

- **On Apple Silicon Macs**: Automatically installs the ARM64 version
- **On Intel Macs**: Automatically installs the x86_64 version
- **User Experience**: Appears as a standard application installer
- **No User Choice**: Architecture selection happens transparently
![[images/universal-pkg-installer.png]]
## Managing Universal PKGs

### In Microsoft Intune
Universal PKGs appear in your Intune console as:
- **Single Application Entry**: One app listing instead of separate architecture versions
- **Standard Deployment**: Assign to groups normally using Intune's assignment features
- **Unified Reporting**: Single set of installation reports and compliance data

### Monitoring and Updates
- **Version Updates**: When new versions are available, Intuneomator updates both architectures simultaneously
- **Automation**: Scheduled automation processes both architectures in a single operation
- **Notifications**: Teams webhook notifications report on universal package status


## Best Practices

### When to Use Universal PKGs
✅ **Recommended for:**
- Mixed Mac environments (Intel and Apple Silicon)
- Applications with frequent updates
- Organization-wide software deployments
- Apps where architecture confusion could cause support issues

❌ **Not recommended for:**
- Architecture-specific applications (e.g., Intel-only legacy software)
- Applications only available for one architecture
- Environments with exclusively one Mac type (unless planning for future transitions)
- Large applications approaching Intune's 8 GB file size limit
- Applications where the combined Universal PKG would exceed 8 GB

### Planning Considerations
- **Package Size**: Universal PKGs effectively double the package size as they contain both ARM64 and Intel versions
- **Intune File Size Limit**: Microsoft Intune has a maximum PKG file size limit of 8 GB - Universal PKGs must stay under this limit
- **Storage Impact**: Consider the storage implications of larger packages on your distribution infrastructure
- **Network Bandwidth**: Larger packages require more bandwidth for downloads and distribution
- **Cost Considerations**: For very large applications (e.g., creative software, development tools), separate architecture-specific distributions may be more efficient
- **Testing**: Test installation on both Intel and Apple Silicon Macs
- **Legacy Apps**: Some older Intel apps may not have ARM64 versions available

### Package Size Guidelines
- **Small to Medium Apps** (< 1 GB each): Universal PKGs are ideal
- **Large Apps** (1-4 GB each): Consider bandwidth and storage impact, but Universal PKGs are usually acceptable
- **Very Large Apps** (> 4 GB each): Carefully evaluate whether Universal PKGs are appropriate:
  - Combined size approaching 8 GB may fail Intune upload
  - Network distribution costs may be significant
  - Consider separate architecture-specific deployments for better efficiency

## Troubleshooting Universal PKGs

### Common Issues

#### Universal Option Not Available
**Cause**: Deployment type is set to DMG or application doesn't support dual architecture
**Solution**: 
1. Change deployment type to "PKG (Installer Package)"
2. Verify the application has both ARM64 and Intel versions available
3. Check that the Installomator label supports dual architecture

#### Version Mismatch Errors
**Cause**: ARM64 and Intel versions have different version numbers
**Solution**:
1. Wait for developer to release matching versions
2. Check Installomator label for version detection issues
3. Contact app developer about version consistency

#### Architecture Detection Failure
**Cause**: JavaScript logic cannot determine Mac architecture
**Solution**:
1. Verify Mac meets minimum macOS requirements
2. Test installation manually on affected systems
3. Check system logs for installer errors

#### Installation Fails on Specific Architecture
**Cause**: One architecture version may be corrupted or incompatible
**Solution**:
1. Re-download and recreate the universal package
2. Test individual architecture versions separately
3. Verify code signatures for both versions

#### Package Upload Fails to Intune
**Cause**: Universal PKG exceeds Intune's 8 GB file size limit
**Solution**:
1. Check the final Universal PKG file size
2. If over 8 GB, consider separate architecture-specific deployments instead
3. Contact app vendor about package optimization options
4. Use Intune's Win32 app deployment method if available for larger packages


## Support and Limitations

### Current Limitations
- **PKG Only**: Universal creation only works with PKG deployment type
- **Automation Dependent**: Cannot manually select app files; must use Installomator labels
- **Developer Dependent**: Requires app developers to maintain separate architecture versions
- **Version Synchronization**: Both architectures must have identical version numbers

### Getting Help
If you encounter issues with Universal PKG creation:

1. **Check Logs**: Review Intuneomator logs for detailed error messages
2. **Verify Prerequisites**: Ensure all requirements are met
3. **Test Components**: Try processing individual architectures separately
4. **Community Support**: Report issues to the Intuneomator GitHub repository

### Future Enhancements
Universal PKG creation in Intuneomator continues to evolve with:
- Your ideas
- Size detection and warnings
- Improved error handling and reporting
- Better integration with Intune management features

Universal PKGs provide seamless installation experiences across diverse Mac environments while simplifying IT management and reducing user confusion.