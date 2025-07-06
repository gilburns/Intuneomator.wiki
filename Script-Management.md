# Script Management

Scripts in Intune provide powerful automation capabilities through pre-installation, and post-installation. This feature is available for PKG deployment type applications and integrates seamlessly with Intune's script execution framework.

![Script Management Overview](images/script-management-overview.png)
*Script Management interface showing all script types and configuration options*

## 📜 Script Types

### Pre-Installation Scripts
Execute before the main application installation begins.

![Pre-Installation Scripts](images/pre-install-scripts.png)

**Common Use Cases:**
- **Environment Preparation**: Create directories, set permissions
- **Dependency Checking**: Verify required components exist
- **Cleanup**: Remove conflicting software versions
- **License Preparation**: Configure licensing files
- **System Configuration**: Modify system settings for compatibility

**Execution Context:**
- **System**: Run with elevated privileges
- **Timing**: Before main installer package runs
- **Success**: Requires successful execution before the PKG will install.
- **Retry**: If the script exits with a non-zero code, it will try again later.

### Post-Installation Scripts
Execute after successful application installation.

![Post-Installation Scripts](images/post-install-scripts.png)

**Common Use Cases:**
- **Configuration**: Set application preferences
- **Integration**: Register with system services
- **Cleanup**: Remove temporary installation files
- **Verification**: Confirm proper installation
- **Activation**: License activation or registration

**Execution Context:**
- **System**: Run with elevated privileges  
- **Timing**: After main installer completes successfully
- **Success**: Irrespective of the post-install script run status, an installed app reports its installation status as "success"

## 🛠️ Script Import Interface

### Code Import
![Script Editor](images/scripts-interface.png)

**Features:**
- **Format Validation**: Scripts must start with: `#!`
- **Length Validation**: Each pre or post script must be less than 15360 characters long

**Supported Languages:**
- **Shell Script** (`.sh`): Most common for macOS
- **Other Languages**: Command-line interpreters for the applicable shells should be installed
- **Python** (`.py`): For complex logic, (you need to provide the runtime)
- **AppleScript** (`.scpt`): macOS-specific automation
- **JavaScript** (`.js`): Cross-platform scripting
- **PowerShell** (.ps1): Needs to be installed on macOS devices before using

## 📁 File Management

### Script Storage Structure
```
labelname_guid/
├── preinstall.sh           # Pre-installation script
└── postinstall.sh          # Post-installation script
```
Scripts are imported and saved in the correct location when you save the tabbed edit window.

### Import
![Import Export Scripts](images/import-export-scripts.png)

**Import Sources:**
- **File System**: Load from local files
- **Script Library**: Pre-built scripts with automatic configuration
- **Previous Versions**: Restore from backups

## 🔧 Advanced Features
### Script Library
![Script Library Interface](images/script-library-for-pkg.png)
*Script Library showing available pre-built scripts with token substitution*

The **Script Library** provides a collection of pre-built, tested scripts that can be automatically configured for any PKG-type software installation. These scripts use token substitution to dynamically adapt to your specific application without manual editing. These scripts in the library come from this GitHub Repo: [https://github.com/gilburns/Intuneomator-PKGDeploymentScriptLibrary](https://github.com/gilburns/Intuneomator-PKGDeploymentScriptLibrary) 

This library is open for anyone that is interested, to contribute to. If you are not able to compose the scripts yourself, feel free to submit an Issue on that repo and submit your script idea.

Right now there are only a handful of scripts, but with your support, we can grow the library to support many other things.

**Key Features:**
- **Pre-built Templates**: Ready-to-use scripts for common installation scenarios
- **Automatic Configuration**: Scripts adapt to your app's specific details
- **Token Substitution**: Dynamic replacement of placeholders with actual values
- **Zero Manual Editing**: No need to modify script code for different apps

**Available Script Templates:**

#### Pre-Installation Scripts
- **Environment Cleanup**: Remove previous versions and conflicting software
- **Dependency Installer**: Install required components and frameworks
- **Permission Setup**: Configure directories and file permissions
- **Service Preparation**: Stop conflicting services before installation

#### Post-Installation Scripts
- **Application Configuration**: Set default preferences and settings
- **License Activation**: Configure licensing and registration
- **Service Integration**: Register with system services and LaunchDaemons
- **Cleanup and Verification**: Remove temporary files and verify installation

**How Script Library Works:**

1. **Browse Available Scripts**: View categorized collection of pre-built scripts
2. **Select Template**: Choose the script that matches your installation needs
3. **Automatic Token Replacement**: Script tokens are automatically replaced with your app's details
4. **Import to Project**: Script is imported and ready to use immediately

**Token Substitution Example:**
```bash
# Original template script with tokens
#!/bin/bash
echo "Installing {{APP_NAME}} version {{APP_VERSION}}"
killall "{{APP_NAME}}" 2>/dev/null
rm -rf "/Applications/{{APP_NAME}}.app"
echo "Preparation complete for {{APP_NAME}}"
```

```bash
# After automatic token substitution
#!/bin/bash
echo "Installing Adobe Photoshop version 24.1.0"
killall "Adobe Photoshop" 2>/dev/null
rm -rf "/Applications/Adobe Photoshop.app"
echo "Preparation complete for Adobe Photoshop"
```


### Variable Substitution

**Built-in Variables:**
```bash
${APP_NAME}           # Application name
${BUNDLE_ID}          # App bundle identifier
```

**Custom Variables:**
- **Configuration-Based**: Set in app configuration
- **Environment-Based**: Read from system environment
- **User-Defined**: Specified in script interface
- **Runtime-Generated**: Calculated during execution


## 🔍 Debugging and Monitoring

### Execution Logs
![Execution Logs](images/execution-logs.png)
**Log Location:**
- **Daemon Logs**: `/Library/Logs/intuneomator/`
- **Application Logs**: `~/Library/Logs/Intuneomator/`
- **Intune Real-time**: `/Library/Logs/Microsoft/Intune`
## 🎯 Best Practices

### Script Development
1. **Keep It Simple**: Write clear, maintainable code
2. **Document Everything**: Include comprehensive comments
3. **Test Thoroughly**: Validate in multiple environments
4. **Handle Errors**: Plan for failure scenarios
5. **Log Activities**: Provide clear execution logs

### Performance Guidelines
- **Minimize External Dependencies**: Reduce external tool requirements
- **Cache Expensive Operations**: Store results of slow operations
- **Use Efficient Algorithms**: Choose optimal approaches
- **Monitor Resource Usage**: Track CPU and memory consumption

### Maintenance
- **Regular Updates**: Keep scripts current with OS changes
- **Version Control**: Track all script modifications
- **Documentation**: Maintain current usage documentation
- **Testing Schedule**: Regular validation in test environments

## 🔗 Integration Points

### With App Edit Interface
- **Script Assignment**: Link scripts to specific apps
- **Configuration Sharing**: Pass app settings to scripts
- **Validation Integration**: Include scripts in app validation

### With Group Assignments
- **Conditional Execution**: Scripts based on group membership
- **Variable Assignment**: Group-specific variable values
- **Deployment Targeting**: Different scripts for different groups

## 🔗 Related Pages

- [App Edit Interface](App-Edit-Interface.md) - Integrating scripts with app configuration
- [Group Assignments](Group-Assignments.md) - Script execution targeting
- [Settings & Configuration](Settings-Configuration.md) - Global script settings
- [Common Issues](Common-Issues.md) - Troubleshooting script problems

---

*Next: Learn about targeting specific groups in [Group Assignments](Group-Assignments.md)*