# Script Execution Reporting

## Overview

Intuneomator provides comprehensive script execution reporting for both Custom Attributes and Shell Scripts deployed through Microsoft Intune. These reporting features help administrators monitor script execution across managed devices, track success rates, identify deployment issues, and troubleshoot execution problems.

Both Custom Attribute and Shell Script reporting use identical interfaces and functionality, providing a consistent experience for monitoring script deployments regardless of script type.

## Accessing Script Execution Reports

### For Custom Attributes
1. Open the **Custom Attribute Manager** from the main Intuneomator interface
2. Select a custom attribute from the list
3. Click the **"Report..."** button
4. The Custom Attribute Device Report window will open
![Execution Custom Attribute Report](images/script-execution-custom-attribute-main.png)
### For Shell Scripts
1. Open the **Shell Script Manager** from the main Intuneomator interface
2. Select a shell script from the list
3. Click the **"Report..."** button
4. The Shell Script Device Report window will open
![Execution Custom Attribute Report](images/script-execution-shell-script-main.png)

## Script Execution Report Interface

Both Custom Attribute and Shell Script reports use an identical interface that provides comprehensive execution analytics and device-level details.
![Script Execution Main Window](images/script-execution-report-main-window.png)
### Script Information Header

**Script Details**
- **Script Name**: Display name of the custom attribute or shell script
- **Creation Date**: When the script was first created in Intune
- **Last Modified**: Most recent modification timestamp
- **App Icon**: Visual indicator showing the script type

### Execution Summary

**Visual Status Overview**
The pie chart provides an immediate visual representation of script execution status across all assigned devices:

- 🟢 **Green (Success)**: Scripts that executed successfully
- 🔴 **Red (Failed)**: Scripts that failed execution or encountered errors
- 🟠 **Orange (Pending)**: Scripts that are pending execution or still running

**Summary Statistics**
Text summary showing execution breakdown:
- Example: "Total: 45 devices | Success: 38 | Failed: 3 | Pending: 4"
![Execution Pie Chart](images/script-execution-report-pie-chart.png)

### Device Execution Details

**Comprehensive Device List**
The main table displays detailed execution information for each assigned device:

**Device Information**
- **Device Name**: Name of the managed device
- **UPN (User Principal Name)**: User account associated with the device
- **OS Version**: Operating system version of the device

**Execution Status**
- **Run State**: Color-coded execution status
  - **Success** (Green): Script executed successfully
  - **Failed** (Red): Script execution failed
  - **Pending** (Orange): Script execution is pending or in progress
- **Result Message**: Detailed output or error message from script execution
- **Last Update**: Timestamp of the most recent execution attempt

**Column Sorting**
Click any column header to sort the device list:
- **Device Name**: Alphabetical sorting
- **UPN**: Sort by user principal name
- **OS Version**: Sort by operating system version
- **Run State**: Group by execution status
- **Last Update**: Sort by most recent execution

![Execution status indicators](images/script-execution-report-status-columns.png)
### Report Actions

**Data Export**
- Click **"Export CSV..."** to save execution data as a comma-separated values file
- Exported file includes all device details, execution status, and timing information
- Filename automatically includes script name and export timestamp
- Useful for detailed analysis, compliance reporting, and record keeping

**Intune Integration**
- Click **"Open in Intune..."** to view the script in the Microsoft Intune web console
- **Custom Attributes**: Opens device execution status view in Intune
- **Shell Scripts**: Opens script policy execution status in Intune
- Provides direct access to additional Intune management features

**Data Refresh**
- Click **"Refresh Data..."** to reload the latest execution information from Intune
- Automatically updates all device status and timing information
- Shows progress indicator during data loading

### Navigation and Controls

**Window Management**
- **Done**: Button close the report window
- **ESC Key**: Quick keyboard shortcut to close the window
- **Window Resizing**: Drag window borders to adjust size for optimal viewing

![Execution export dialog](images/script-execution-export-save-dialog.png)
## Understanding Execution States

### Success Status
**Indicators**: Green color coding, "success" run state
**Meaning**: The script executed completely without errors
**Next Steps**: No action required - script performed as intended

### Failed Status
**Indicators**: Red color coding, "fail" or "scriptError" run state
**Meaning**: Script execution encountered an error or failed to complete
**Troubleshooting**:
- Review the Result Message for specific error details
- Check device connectivity and compliance
- Verify script syntax and permissions
- Consider device-specific configuration issues

### Pending Status
**Indicators**: Orange color coding, "pending" run state
**Meaning**: Script is scheduled for execution but hasn't completed yet
**Considerations**:
- Scripts may be waiting for device to come online
- Execution may be scheduled for specific timing
- Large scripts may take time to complete
- Device may be pending restart after script execution

## Best Practices

### Regular Monitoring
1. **Weekly Reviews**: Check execution reports weekly for critical scripts
2. **Error Investigation**: Promptly investigate failed executions
3. **Trend Analysis**: Monitor success rates over time to identify patterns
4. **Device Targeting**: Pay attention to which devices consistently have issues

### Troubleshooting Workflow
1. **Identify Failed Devices**: Use sorting to group failed executions
2. **Review Error Messages**: Examine Result Message details for each failure
3. **Check Device Status**: Verify devices are online and compliant in Intune
4. **Test Script Logic**: Validate script syntax and logic independently
5. **Retry Execution**: Use Intune console to retry failed executions

### Data Management
1. **Regular Exports**: Export execution data for compliance and audit purposes
2. **Historical Tracking**: Maintain records of script performance over time
3. **Documentation**: Document common error patterns and resolutions
4. **Reporting**: Use exported data for management reporting and metrics

## Common Use Cases

### Custom Attribute Monitoring
- **Compliance Checking**: Monitor custom attributes that verify security settings
- **Configuration Validation**: Track scripts that validate device configurations
- **Data Collection**: Monitor attributes that gather device information
- **Inventory Management**: Track custom hardware or software inventory scripts

### Shell Script Monitoring
- **Software Installation**: Monitor deployment scripts for applications
- **Configuration Management**: Track scripts that apply system settings
- **Maintenance Tasks**: Monitor cleanup and maintenance script execution
- **Security Hardening**: Track scripts that apply security configurations

### Performance Analysis
- **Success Rate Tracking**: Monitor overall script reliability
- **Device Performance**: Identify devices that consistently have execution issues
- **Timing Analysis**: Track script execution timing patterns
- **Error Pattern Recognition**: Identify common failure causes

## Integration with Intune

### Direct Console Access
The "Open in Intune" feature provides seamless integration with the Microsoft Intune web console:

**Custom Attributes**
- Opens directly to the device execution status view
- Shows detailed per-device execution history
- Provides access to manual retry options
- Links to device-specific troubleshooting tools

**Shell Scripts**
- Opens directly to the script policy execution view
- Shows comprehensive execution analytics
- Provides access to script modification options
- Links to assignment and deployment settings

### Data Synchronization
- Report data is synchronized in real-time with Intune
- Refresh functionality ensures up-to-date information
- Execution status updates reflect current Intune state
- Export data matches Intune console information

## Troubleshooting

### Common Issues

**No Execution Data**
- Verify script is properly assigned to target devices
- Check that target devices are enrolled and compliant
- Confirm script syntax is valid and executable
- Ensure proper permissions for script execution

**Delayed Status Updates**
- Script execution may take time to complete
- Device check-in intervals affect status reporting
- Network connectivity can delay status updates
- Use Refresh button to get latest information

**Export Problems**
- Verify write permissions to selected export location
- Check available disk space for export files
- Large datasets may take time to export
- Try exporting to a different location if issues persist

### Getting Help
If you encounter issues with script execution reporting:
1. Verify script assignments and device targeting in Intune
2. Check device compliance and connectivity status
3. Review script syntax and execution requirements
4. Use Intune console for detailed device-level troubleshooting
5. Contact your system administrator for Intune configuration issues
---
Feature available in Intuneomator 1.0.2.x and later