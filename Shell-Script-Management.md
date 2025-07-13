# Shell Script Management

Intuneomator provides comprehensive support for managing Microsoft Intune Shell Scripts directly from within the application. Shell scripts allow you to automate device configuration, software installation, security settings, and maintenance tasks on macOS devices managed through Intune.
![Shell Script Manager](images/shell-script-manager-main-window.png)
## Overview

Shell scripts in Microsoft Intune enable you to:

- Automate complex device configurations that aren't available through standard policies
- Install and configure software with custom requirements
- Perform system maintenance and security hardening
- Collect diagnostic information and perform troubleshooting
- Implement custom compliance checks and remediation
- Execute one-time or recurring administrative tasks

With Intuneomator's Shell Script management, you can:

- View all existing shell scripts in your Intune tenant
- Create new shell scripts with custom settings
- Edit existing shell scripts and their configurations
- Delete shell scripts you no longer need
- Manage group assignments for shell scripts
- Configure execution settings and retry behavior
- Monitor script deployment and assignment status
- [Report](Script-Execution-Reporting) device execution status.

## Accessing Shell Script Management

To open the Shell Script Manager:

1. Use the menu: Window → Shell Scripts Manager
![Shell Script Menu Item](images/shell-script-manager-menu-item.png)

## Using the Shell Script Manager

### Viewing Shell Scripts

The Shell Script Manager window displays all shell scripts in a table with the following information:

- **Name**: The name of the script as it appears in Intune
- **Assigned**: Indicator for groups being assigned to the script and how many
- **ID**: The Intune object ID
- **Run As**: Shows whether the script runs as "System" or "User"
- **Created**: When the script was added to Intune
- **Modified**: When the script was last updatedpn
![Shell Script Manager](images/shell-script-manager-main-window.png)

### Creating a New Shell Script

1. Click the **Add** (+) button
2. The Shell Script Editor will open with two tabs:
   - **Script**: Configure the script content and settings
   - **Groups**: Assign the script to device groups
#### Script Tab

- **Display Name**: Enter a descriptive name for your script
- **Description**: Optional description explaining what the script does
- **Script Content**: Write or paste your shell script code
- **Upload Script File**: Alternatively, upload a script file from your computer
- **Run As Account**: Choose execution context:
  - **System**: Runs with root privileges (recommended for system changes)
  - **User**: Runs in user context (for user-specific operations)
- **Hide Script Notifications**: Check to suppress notifications to end users during execution
- **Max Number of Retries**: Set retry attempts if script fails (1-3 retries recommended)
![Shell Script Manager Edit Tab](images/shell-script-edit-tab.png)
#### Groups Tab

- **Available Groups**: Shows all Entra ID groups that can be targeted
- **Virtual Groups**: Includes "All Users" and "All Devices" options
- **Assignment Type**: Set to Include or Exclude for each group
- Use the **Add** and **Remove** buttons to manage assignments
![Shell Script Manager Edit Tab](images/shell-script-groups-tab.png)
3. Click **Save** to create the shell script in Intune
![Shell Script Success Message](images/shell-script-success.png)
### Editing a Shell Script

1. Select a shell script from the list
2. Click the **Edit** button or double-click the script
3. The Shell Script Editor will open with the current settings
4. Make your changes in either the Script or Groups tabs
5. Click **Save** to update the script in Intune

### Deleting a Shell Script

1. Select a shell script from the list
2. Click the **Delete** (-) button
3. Confirm the deletion in the warning dialog

**⚠️ Warning**: Deleting a shell script is permanent and cannot be undone. All assignments and execution history will be lost.

## Writing Shell Scripts

### Script Requirements

Shell scripts for Intune must:
- Be written in shell script (bash/zsh)
- Use proper shebang line (`#!/bin/bash` or `#!/bin/zsh`)
- **Be 200KB or less** in total file size
- Exit with code 0 for success, non-zero for failure
- Handle errors gracefully with proper error checking
- Run within Intune's execution time limits (typically 15 minutes)
- Be compatible with macOS versions in your environment

### Example Scripts

#### System Configuration - Set Computer Name
```bash
#!/bin/bash

# Set computer name based on serial number
serial=$(system_profiler SPHardwareDataType | awk '/Serial Number/ {print $4}')
computerName="MAC-$serial"

# Set all three name types
scutil --set ComputerName "$computerName"
scutil --set LocalHostName "$computerName"
scutil --set HostName "$computerName"

echo "Computer name set to: $computerName"
exit 0
```

#### Software Installation - Install PKG from URL
```bash
#!/bin/bash

# Download and install a PKG file
packageURL="https://example.com/software.pkg"
tempDir="/tmp/intuneInstall"
packagePath="$tempDir/software.pkg"

# Create temp directory
mkdir -p "$tempDir"

# Download package
echo "Downloading package..."
curl -L "$packageURL" -o "$packagePath"

if [ $? -eq 0 ]; then
    echo "Installing package..."
    installer -pkg "$packagePath" -target /
    installResult=$?
    
    # Cleanup
    rm -rf "$tempDir"
    
    if [ $installResult -eq 0 ]; then
        echo "Installation completed successfully"
        exit 0
    else
        echo "Installation failed"
        exit 1
    fi
else
    echo "Download failed"
    exit 1
fi
```

#### Security Configuration - Enable FileVault
```bash
#!/bin/bash

# Check if FileVault is already enabled
fvStatus=$(fdesetup status)

if [[ "$fvStatus" == *"FileVault is On"* ]]; then
    echo "FileVault is already enabled"
    exit 0
elif [[ "$fvStatus" == *"FileVault is Off"* ]]; then
    echo "Enabling FileVault..."
    fdesetup enable -defer /tmp/
    
    if [ $? -eq 0 ]; then
        echo "FileVault enablement deferred - will activate on next logout"
        exit 0
    else
        echo "Failed to enable FileVault"
        exit 1
    fi
else
    echo "Unable to determine FileVault status"
    exit 1
fi
```

### Best Practices for Scripts

- **Test thoroughly**: Test scripts on representative devices before wide deployment
- **Use full paths**: Always use complete paths to commands and files
- **Include error handling**: Check command exit codes and handle failures gracefully
- **Log meaningful information**: Use `echo` statements for progress and error messages
- **Handle edge cases**: Consider different macOS versions and configurations
- **Keep scripts focused**: Each script should accomplish one main task
- **Use variables**: Define reusable values at the top of scripts
- **Check prerequisites**: Verify required files, applications, or settings exist

## Execution Settings

### Run As Account

- **System**: 
  - Runs with root privileges
  - Can modify system settings, install software, change configurations
  - Recommended for administrative tasks
  - Required for most system-level changes

- **User**: 
  - Runs in the context of the logged-in user
  - Limited to user-level permissions
  - Good for user-specific configurations
  - Cannot modify system-level settings

### Script Notifications

- **Show Notifications**: Users see notifications when scripts run
- **Hide Notifications**: Scripts run silently without user notification
- Consider user experience when choosing notification settings

### Retry Behavior

- **Max Retries**: Set 1-3 retry attempts for failed scripts
- **Retry Logic**: Intune will retry failed scripts based on your setting
- **Use Cases**: Helpful for scripts that might fail due to temporary conditions

## Group Assignments

### Assignment Strategy

- **Start Small**: Begin with test groups before wide deployment
- **Use Staging**: Deploy to pilot groups first, then expand
- **Consider Timing**: Think about when scripts should run relative to other policies
- **Device Types**: Ensure scripts are appropriate for targeted device types

### Virtual Groups

- **All Users**: Targets all user devices in the tenant
- **All Devices**: Targets all devices in the tenant (including shared devices)

### Include vs Exclude

- **Include Groups**: Script will run on devices in these groups
- **Exclude Groups**: Script will NOT run on devices in these groups
- **Conflict Resolution**: Exclude takes precedence over include

## Monitoring and Troubleshooting

### Viewing Execution Results

Script execution results can be monitored in:
- Microsoft Intune admin center under Device Management → Scripts
- Individual device pages showing script execution history
- Reports section for aggregate script success/failure data

### Common Issues

#### Script Fails to Execute
- Verify group assignments are correct
- Check that devices are checking in with Intune
- Ensure script syntax is valid
- Review execution timeout settings

#### Permission Denied Errors
- Verify "Run As" setting is appropriate for the script's actions
- Check file permissions and paths in the script
- Ensure system-level changes use "System" execution context

#### Script Times Out
- Simplify complex scripts or break into smaller scripts
- Remove unnecessary delays or long-running operations
- Consider background execution for long-running tasks

#### Inconsistent Results
- Test scripts on different macOS versions
- Handle different system configurations in the script
- Add more robust error checking and logging

## Security Considerations

### Script Security

- **Avoid hardcoded secrets**: Never include passwords, API keys, or credentials
- **Validate inputs**: If processing external data, validate it thoroughly
- **Use least privilege**: Choose appropriate "Run As" setting
- **Secure downloads**: Verify checksums or signatures for downloaded content
- **Monitor execution**: Review script results for unexpected behavior

### Access Control

- **Limit script access**: Only authorized administrators should manage scripts
- **Review changes**: Implement approval processes for script modifications
- **Audit regularly**: Periodically review deployed scripts for necessity

### Data Protection

- **Minimize data collection**: Only gather necessary information
- **Protect sensitive data**: Ensure scripts don't expose confidential information
- **Secure temporary files**: Clean up any temporary files created during execution

## Integration with Other Features

Shell scripts complement other Intuneomator and Intune features:

- **Configuration Profiles**: Use scripts for settings not available in profiles
- **App Deployment**: Scripts can prepare systems for application installation
- **Compliance Policies**: Scripts can remediate compliance issues
- **Custom Attributes**: Scripts can collect data for reporting and compliance
- **Conditional Access**: Script results can influence access decisions

## Additional Resources

For more detailed information about shell scripts and technical requirements, refer to the official Microsoft documentation:

- [Use shell scripts on macOS devices in Microsoft Intune](https://learn.microsoft.com/en-us/intune/apps/macos-shell-scripts)

For information about Custom Attributes, see the [Custom Attribute Management](link-to-custom-attribute-page) documentation.

For application management features, see the [Application Management](link-to-app-management-page) documentation.

---

*Shell Script management support is available starting in Intuneomator version 1.0.1.x*