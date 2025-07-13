# App Installation Status Reporting

## Overview

The App Installation Status Reporting feature provides comprehensive visibility into your Intune application deployments across all platforms. This powerful reporting system helps administrators monitor app installation success rates, identify deployment issues, and assess security vulnerabilities for deployed applications.

## Accessing App Installation Reporting

To access the App Installation reporting features:

1. Open Intuneomator
2. From the menu bar, select **Window** → **App Installation Status…**
3. The Apps Installation Status window will open, displaying all apps in your Intune tenant
![App Installation Status Window](images/app-installation-status-menu-item.png)

## Apps Installation Status (Main View)

The main Apps Installation Status window displays a comprehensive list of all applications in your Intune tenant with powerful filtering and management capabilities.
![App Installation Status Window](images/app-installation-status-window.png)
### Key Features

#### Application List
- **App Name**: Display name of the application
- **Automation Status**: ✅ (managed by Intuneomator) or ☑️ (unmanaged)
- **Assignment Status**: ✅ (assigned) or ☑️ (not assigned) 
- **App Type**: Platform-specific app type (e.g., "macOS DMG", "Windows Win32 LOB")
- **Open in Intune**: Direct link button to open the app in Intune web console
- **App ID**: Unique identifier for the application

#### Advanced Filtering

**Platform Filter**
Select from platform-specific views to focus on your area of responsibility:
- **All Platforms**: Shows applications for all platforms
- **Android**: Android LOB, Store, and Managed apps
- **iOS**: iOS LOB, Store, VPP, and WebClip apps  
- **macOS**: macOS DMG, PKG, LOB, VPP, and built-in apps
- **Windows**: Windows Win32, Store, MSI, and Office apps

*Your platform selection is automatically remembered for future sessions.*
![Mac OS Only](images/app-installation-status-platform-choices.png)

**App Type Filter**
Once you select a platform, the app type dropdown updates to show relevant app types for that platform. For example:
- **macOS**: DMG, PKG, LOB, VPP, WebClip, Defender, Edge, Office
- **Windows**: Win32 LOB, Store, AppX, MSI, Office, Business Store, WebApp
![Mac OS Only](images/app-installation-status-macos-only.png)

**Assignment Filter**
- ☑️ **Show only assigned apps**: Filter to display only applications that have been assigned to Entra ID groups
- *This setting is also remembered between sessions*

**Search**
- Real-time search across app names, types, and IDs
- Search works in combination with platform and assignment filters
- App counter shows filtered results (e.g., "25 of 150 apps")

#### Column Sorting
Click any column header to sort the application list:
- **App Name**: Alphabetical sorting
- **Assignment Status**: Assigned apps first or last
- **App Type**: Sorted by platform and type
- **Automation Status**: Automated apps grouped together

#### Quick Actions

**Open in Intune Console**
- Click the **"Open in Intune"** button for any app
- Automatically opens the app's settings page in your default browser
- Direct link to: `https://intune.microsoft.com/#view/Microsoft_Intune_Apps/SettingsMenu/~/0/appId/[APP_ID]`

**View Installation Report**
- Double-click any app or select an app and click **"Report…"** button
- Opens detailed installation status reporting for that specific app
![App Installation Report Button](images/app-installation-status-report-button.png)
## Detailed Installation Report

When you open a detailed installation report for a specific app, you get comprehensive deployment analytics and security information.
![App Report Main View](images/app-installation-report-main-view.png)
### Installation Summary

**Visual Overview**
- **Pie Chart**: Color-coded visualization of installation status across all assigned devices
  - 🟢 **Green**: Successfully installed
  - 🔴 **Red**: Failed installations  
  - 🟠 **Orange**: Pending installations/restarts
  - ⚪ **Gray**: Not applicable devices

**Summary Statistics**
- Total device count with breakdown by status
- Example: "Total: 45 devices | Installed: 38 | Failed: 3 | Pending: 4"

![App Report Pie Chart](images/app-installation-report-pie-chart.png)
### Device Installation Details

**Comprehensive Device List**
Each device shows detailed installation information:
- **Device Name**: Name of the device (hover for Device ID)
- **User**: User principal name and display name
- **Installation State**: Color-coded status with detailed descriptions
- **App Version**: Installed version of the application
- **Error Codes**: Specific error codes for failed installations
- **Last Modified**: When the installation status was last updated

**Installation States**
- **Installed** (Green): App successfully installed
- **Failed** (Red): Installation failed with error details
- **Not Installed** (Orange): Installation pending or not started
- **Pending Restart** (Orange): Installation complete, restart required
- **Not Applicable** (Gray): App not applicable to this device

### Security Intelligence (CVE Information)

**Vulnerability Assessment**
The report automatically searches for Common Vulnerabilities and Exposures (CVE) affecting the deployed application.

![App Report CVE view](images/app-installation-report-cve-view.png)

**CVE Header Information**
- Shows app name and vulnerability count
- Example: "🔍 CVE Information for 'Google Chrome' (5 for the last 90 days)"

**Vulnerability Details**
For each CVE found:
- **CVE ID**: Official vulnerability identifier (clickable link to NIST)
- **Publication Date**: When the vulnerability was published
- **CVSS Score & Severity**: Color-coded security impact rating
  - 🔴 **CRITICAL**: Immediate attention required
  - 🟠 **HIGH**: High priority remediation
  - 🟡 **MEDIUM**: Moderate priority
  - 🟢 **LOW**: Low priority
- **Description**: Summary of the vulnerability
- **NIST Link**: Direct link to official vulnerability details

**No Vulnerabilities Found**
When no recent vulnerabilities are discovered, you'll see:
"✅ No recent vulnerabilities found in the last 90 days."

### Export and Integration

**CSV Export**
- Click **"Export"** to save installation data as CSV
- Includes all device details, installation states, and error information
- Filename automatically includes app name and timestamp

**Open in Intune Console**
- **"Open in Intune"** button provides direct access to app settings
- Opens in your default browser to the specific app configuration page

**App Information**
- **App Name**: Full display name from Intune
- **Created Date**: When the app was first added to Intune
- **Modified Date**: Last modification timestamp

### Keyboard Shortcuts

**Quick Navigation**
- **Return/Enter**: Close the report window
- **ESC**: Close the report window
- **Click & Drag**: Resize the report window as needed

## Best Practices

### Monitoring App Deployments
1. **Regular Review**: Check installation reports weekly for critical applications
2. **Platform Focus**: Use platform filters to focus on your managed devices
3. **Assignment Review**: Use "Show only assigned apps" to focus on active deployments
4. **Error Investigation**: Pay attention to failed installations and error codes

### Security Management
1. **CVE Monitoring**: Review vulnerability information for all deployed apps
2. **Critical Priority**: Address CRITICAL and HIGH severity vulnerabilities immediately
3. **Update Planning**: Use CVE information to prioritize app updates
4. **Documentation**: Export reports for compliance and audit purposes

### Workflow Optimization
1. **Saved Preferences**: Your platform and assignment filter preferences are automatically saved
2. **Quick Access**: Use "Open in Intune" buttons for immediate app management
3. **Search Efficiency**: Combine search with filters for targeted app management
4. **Export Data**: Use CSV exports for detailed analysis and reporting

## Troubleshooting

### Common Issues

**No Data Displayed**
- Verify your Intune connection and permissions
- Check that apps are properly assigned to devices
- Refresh the view using the refresh button

**CVE Information Not Loading**
- CVE data requires internet connectivity to NIST servers
- Some apps may not have CVE information available
- Corporate firewalls may block NIST access

**Export Issues**
- Ensure you have write permissions to the selected export location
- Large datasets may take time to export
- Check available disk space for export files

### Getting Help
If you encounter issues with the App Installation reporting features:
1. Check your Intune permissions and connectivity
2. Verify app assignments in the Intune portal
3. Review the application logs for detailed error information
4. Contact your system administrator for Intune access issues
---
Feature available in Intuneomator 1.0.2.x or later