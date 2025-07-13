# Custom Attribute Management

Intuneomator provides comprehensive support for managing Microsoft Intune Custom Attributes directly from within the application. Custom Attributes are shell scripts that run on macOS devices to collect specific information about the device or its configuration, which can then be used for reporting, compliance, or conditional access policies.
![Custom Attribute Main Window](images/custom-attributes-main-window.png)
## Overview

Custom Attributes in Microsoft Intune allow you to:

- Collect custom device information that's not available through standard inventory
- Create compliance rules based on specific device configurations
- Generate reports with custom data points
- Use collected data for conditional access policies
- Monitor specific applications, settings, or security configurations

With Intuneomator's Custom Attribute management, you can:

- View all existing custom attributes in your Intune tenant
- Create new custom attribute scripts
- Edit existing custom attribute scripts and settings
- Delete custom attributes you no longer need
- Manage group assignments for custom attributes
- Import custom attributes from Jamf Pro (XML format)
- [Report](Script-Execution-Reporting) device execution status.

## Accessing Custom Attribute Management

To open the Custom Attribute Manager:

1. Use the menu: Window → Custom Attribute Manager
![Custom Attribute Menu](images/custom-attributes-menu-item.png)

## Using the Custom Attribute Manager

### Viewing Custom Attributes

The Custom Attribute Manager window displays all custom attributes in a table with the following information:

- **Display Name**: The name of the custom attribute as it appears in Intune
- **Type**: The data type the script returns (String, Integer, or Date)
- **Assignments**: Shows which groups the custom attribute is assigned to
- **Last Modified**: When the custom attribute was last updated

*[Screenshot placeholder: Custom Attribute Manager window showing the table with sample custom attributes]*

### Creating a New Custom Attribute

1. Click the **Add** (+) button
2. Select your Custom Attribute script for import
3. The Custom Attribute Editor will open with two tabs:
   - **Custom Attribute**: Configure the script and settings
   - **Groups**: Assign the custom attribute to device groups

#### Custom Attribute Tab

- **Display Name**: Enter a descriptive name for your custom attribute
- **Description**: Optional description explaining what the attribute collects
- **Data Type**: Choose the expected return type:
  - **String**: For text values (most common)
  - **Integer**: For numeric values
  - **Date**: For date/time values
- **Script Content**: Write or paste your shell script that will collect the data
![Custom Attribute Edit Tab](images/custom-attributes-import-pending.png)
#### Groups Tab

- **Available Groups**: Shows all Entra ID groups that can be targeted
- **Virtual Groups**: Includes "All Users" and "All Devices" options
- **Assignment Type**: Set to Include or Exclude for each group
- Use the **Add** and **Remove** buttons to manage assignments
![Custom Attribute Groups Tab](images/custom-attributes-group-assign.png)

3. Click **Save** to create the custom attribute in Intune

### Editing a Custom Attribute

1. Select a custom attribute from the list
2. Click the **Edit** button or double-click the custom attribute
3. The Custom Attribute Editor will open with the current settings
4. Make your changes in either the Custom Attribute or Groups tabs
5. Click **Save** to update the custom attribute in Intune

### Deleting a Custom Attribute

1. Select a custom attribute from the list
2. Click the **Delete** (-) button
3. Confirm the deletion in the warning dialog

**⚠️ Warning**: Deleting a custom attribute is permanent and cannot be undone. All collected data and assignments will be lost.

## Writing Custom Attribute Scripts

### Script Requirements

Custom attribute scripts must:
- Be written in shell script (bash/zsh)
- **Echo the result to stdout** - Use `echo` to output the final value
- **Match the selected data type** - Output format must match the attribute's configured type
- **Return 20KB or less** - Script output is limited to 20KB maximum
- Exit with code 0 for success
- Handle errors gracefully
- Run within Intune's execution time limits

**Important**: Date type attributes must output in **ISO-8601 format** (YYYY-MM-DDTHH:MM:SSZ) to be accepted by Intune.

### Example Scripts

#### String Example - Get Computer Model
```bash
#!/bin/bash
model=$(system_profiler SPHardwareDataType | grep "Model Name" | awk -F': ' '{print $2}')
echo "$model"
```

#### Integer Example - Get Available Disk Space (GB)
```bash
#!/bin/bash
diskspace=$(df -g / | awk 'NR==2 {print $4}')
echo "$diskspace"
```

#### Date Example - Get Last System Boot Time (ISO-8601 Format)
```bash
#!/bin/bash
# Get boot time in seconds since epoch
boot_time=$(sysctl -n kern.boottime | awk '{print $4}' | sed 's/,//')
# Convert to ISO-8601 format required by Intune
iso_date=$(date -r "$boot_time" -u '+%Y-%m-%dT%H:%M:%SZ')
echo "$iso_date"
```

### Best Practices for Scripts

- **Keep scripts simple**: Complex scripts may timeout or fail
- **Handle errors**: Include error checking and fallback values
- **Test thoroughly**: Test scripts on various macOS versions
- **Use full paths**: Always use complete paths to commands
- **Return appropriate data types**: Ensure output matches your selected data type

## Group Assignments

### Assignment Types

- **Include**: The custom attribute will run on devices in these groups
- **Exclude**: The custom attribute will NOT run on devices in these groups

### Virtual Groups

- **All Users**: Targets all user devices in the tenant
- **All Devices**: Targets all devices in the tenant

### Assignment Strategy

- Start with a small test group before deploying widely
- Use exclude groups for devices that shouldn't run the script
- Consider device types and OS versions when assigning
- Monitor execution results before expanding assignments

## Importing from Jamf Pro Extension Attributes

Intuneomator can import custom attributes from Jamf Pro XML or Script exports:

1. Click the **Import Jamf Attribute** button in the Custom Attribute Manager window
2. Select your Jamf Pro XML or Script file containing extension attributes
3. Review the modified Jamf script and adjust the scripts as needed before import
4. Assign to appropriate groups
![Jamf XML Import](images/custom-attribute-jamf-import.png)
**Note**: Imported Jamf scripts should automatically be updated to work with Intune, but you should review the updated script before clicking the save button. In some cases additional modifications may be required to work properly in the Intune environment.

## Data Collection and Reporting

### Viewing Results

Once deployed, custom attribute data can be viewed in:
- Microsoft Intune admin center
- Device details pages
- Custom reports and dashboards
- Microsoft Graph API queries

### Execution Frequency

Custom attributes typically run:
- During device enrollment
- At regular check-in intervals (varies by configuration)

## Troubleshooting

### Custom Attribute Not Running
If a custom attribute isn't executing:
1. Check group assignments are correct
2. Verify the script syntax is valid
3. Ensure devices are checking in with Intune
4. Review script execution timeouts

### Script Errors
If scripts are failing:
1. Test the script manually on a macOS device
2. Check for syntax errors or missing commands
3. Verify file paths and permissions
4. Simplify complex scripts

### Data Not Appearing
If custom attribute data isn't showing in Intune:
1. Allow time for device check-ins (can take several hours)
2. Verify the script returns data to stdout
3. Check that the data type matches what the script returns
4. Review Intune reporting for any errors

### Assignment Issues
If assignments aren't working:
1. Verify group membership of target devices
2. Check for conflicting exclude assignments
3. Ensure groups exist and are properly synced
4. Review virtual group assignments

## Security Considerations

### Script Security
- **Avoid hardcoded credentials**: Never include passwords or secrets
- **Use least privilege**: Scripts run with system permissions
- **Validate inputs**: If processing user data, validate it first
- **Monitor execution**: Review script results for unexpected behavior

### Data Privacy
- **Collect only necessary data**: Only gather information you actually need
- **Consider privacy implications**: Be mindful of what personal data might be collected
- **Document data usage**: Clearly document what each custom attribute collects

## Related Features

Custom Attributes work well with other Intuneomator features:
- Use with compliance policies for device requirements
- Integrate with conditional access for security policies
- Combine with shell scripts for device management
- Utilize in reporting and analytics workflows

## Additional Resources

For more detailed information about custom attributes and technical requirements, refer to the official Microsoft documentation:

- [Custom attributes for macOS - Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/macos-shell-scripts#custom-attributes-for-macos)
- [Microsoft Sample shell scripts Custom attributes for macOS GitHub Repo](https://github.com/gilburns/shell-intune-samples/tree/master/macOS/Custom%20Attributes)

For more information about shell script management, see the [Shell Script Management](link-to-shell-script-page) documentation.

---

*Custom Attribute management support is available starting in Intuneomator version 1.0.1.x*