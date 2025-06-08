# Group Assignments

Group Assignments in Intuneomator provide precise control over which users and devices receive your app deployments. This powerful targeting system integrates with Azure Active Directory groups and Intune's assignment framework to ensure apps reach the right audiences.

![Group Assignments Overview](images/group-assignments-overview.png)
*Group Assignments interface showing groups and assignment configuration*

## 🎯 Assignment Types

### Available Assignments
Apps appear in the Company Portal for users to install voluntarily.

![Available Assignments](images/available-assignments.png)

**Characteristics:**
- **User Choice**: Users decide when to install
- **Company Portal**: Apps listed in self-service portal
- **Optional Installation**: No enforcement
- **User Experience**: Familiar app store-like interface

**Best For:**
- Productivity tools (Office, Creative apps)
- Optional utilities
- User-requested software
- Non-critical applications
- Scope to groups of Users only
- Device groups are not supported

### Required Assignments
Apps are automatically installed without user intervention.

![Required Assignments](images/required-assignments.png)

**Characteristics:**
- **Automatic Installation**: No user action required
- **Policy Enforcement**: Installation is mandatory
- **Compliance**: Part of device compliance requirements
- **Silent Installation**: Minimal user disruption

**Best For:**
- Security software (antivirus, VPN clients)
- Corporate standards (browsers, productivity suites)
- Line-of-business applications
- Compliance requirements
- Can be scoped to User or Device groups

### Uninstall Assignments
Apps are automatically removed from targeted devices.

![Uninstall Assignments](images/uninstall-assignments.png)

**Characteristics:**
- **Automatic Removal**: App uninstalled automatically
- **Policy Cleanup**: Remove deprecated software
- **Compliance**: Ensure prohibited apps are removed
- **Selective Targeting**: Remove from specific groups only
- **Support**: Only available for DMG or Managed LOB type deployments

**Best For:**
- Deprecated software versions
- Security vulnerabilities
- License compliance
- Policy violations

### Filter Assignments
Intune filters allow you to selectively target specific devices or users when deploying applications. Filters are currently only supported in Intune for LOB type deployments.

![Uninstall Assignments](images/filter-assignments.png)

**Characteristics:**
- **Granular Targeting**: Deploy applications to specific device types or user groups
- **Reduced Deployment Scope**: Avoid applying policies or apps unnecessarily to devices that don't need them
- **Improved Efficiency**: Ensure that the correct configurations are applied to the right devices, reducing potential issues and errors
- **Speed**: Filters are resolved quickly, while dynamic groups take a lot extra processing time
- **Support**: Only available for LOB type deployments
## 👥 Group Types

### User Groups
Target specific users regardless of which device they use.

![User Groups](images/user-groups.png)

**Assignment Behavior:**
- **User-Based**: Follows users across devices
- **Multi-Device**: Apps on all user's devices
- **Profile-Based**: Honors user preferences
- **Login-Triggered**: Installation on first login
- **Available Assignment**: For Available assignment, this is the only group type supported

**Example Scenarios:**
- **Department-Specific**: Sales team gets CRM tools
- **Role-Based**: Managers get executive dashboard apps
- **Project-Based**: Project team gets collaboration tools
- **Temporary**: Contractors get limited access

### Device Groups
Target specific devices regardless of who uses them.

![Device Groups](images/device-groups.png)

**Assignment Behavior:**
- **Device-Based**: Tied to specific hardware
- **Location-Based**: Apps for specific offices/locations
- **Function-Based**: Apps based on device purpose
- **Shared Devices**: Apps for multi-user devices

**Example Scenarios:**
- **Conference Rooms**: Presentation and collaboration tools
- **Kiosks**: Limited, purpose-specific applications
- **Lab Computers**: Development and testing tools
- **Shared Workstations**: Common productivity tools

### Dynamic Groups
Groups with membership based on attributes and rules. These can be slow to process by Intune and can still be used, but the speed should be accounted for in your planning.

![Dynamic Groups](images/dynamic-groups.png)

**Membership Rules:**
```
# All macOS devices
(device.deviceOSType -eq "MacMDM")

# Devices in specific department
(user.department -eq "Engineering")

# Devices with specific OS version
(device.deviceOSVersion -startsWith "13.")

# Users with specific job title
(user.jobTitle -contains "Manager")
```

**Advantages:**
- **Automatic Membership**: No manual group management
- **Attribute-Based**: Uses existing directory data
- **Self-Maintaining**: Membership updates automatically
- **Scalable**: Handles large, changing populations

## 🔧 Assignment Configuration

### Basic Assignment Setup
![Basic Assignment Setup](images/basic-assignment-setup.png)

**Step-by-Step Process:**
1. **Select Assignment Type**: Available, Required, or Uninstall
2. **Choose Target Groups**: Select user or device groups
3. **Apply Settings**: Save assignment configuration

### Include and Exclude Groups
![Include Exclude Groups](images/include-exclude-groups.png)

**Include Groups** (Targeted for assignment):
- Primary groups that should receive the app
- Multiple groups can be included
- Users/devices in ANY included group get the assignment

**Exclude Groups** (Exempted from assignment):
- Groups that should NOT receive the app
- Exclusions override inclusions
- Useful for exceptions within larger groups

**Example Scenario:**
- **Include**: "All Employees" group
- **Exclude**: "Contractors" and "Executives" groups
- **Result**: All employees except contractors and executives get the app

## 📊 Assignment Analytics

### Deployment Status
(Viewable in the Intune console)
![Deployment Status](images/deployment-status.png)

**Status Categories:**
- **Installed**: Successfully deployed and installed
- **Pending**: Queued for installation
- **Failed**: Installation attempts failed
- **Not Applicable**: Device/user not eligible

**Status Details:**
- **Total Devices**: Number of targeted devices
- **Success Rate**: Percentage of successful installations
- **Failure Reasons**: Common causes of installation failures
- **Timeline**: Installation progress over time

## 🛠️ Troubleshooting Assignments

### Common Assignment Issues

**Typical Problems:**
- **Group Membership Delays**: Azure AD sync timing, especially with dynamic groups
- **Assignment Conflicts**: Conflicting include/exclude rules
- **Network Connectivity**: Download failures
- **Device Capacity**: Insufficient storage space

**Diagnostic Tools:**
- **Assignment Reports**: Detailed assignment status
- **Group Membership Verification**: Confirm user/device membership
- **Installation Logs**: Detailed error information
- **Network Diagnostics**: Connectivity testing

### Resolution Strategies

**Troubleshooting Steps:**
1. **Verify Group Membership**: Confirm targets are in correct groups
2. **Check Assignment Logic**: Review include/exclude rules
3. **Validate Permissions**: Ensure sufficient installation rights
4. **Test Network Connectivity**: Verify download capability
5. **Review Device Requirements**: Confirm compatibility
6. **Check Installation Logs**: Analyze failure details
	1. DMG and PKG logs will be here: `/Library/Logs/Microsoft/Intune`
	2. LOB install logs will be part of the standard install logs: `/private/var/log/install.log`

## 🎯 Best Practices

### Group Design
1. **Logical Organization**: Groups reflect business structure
2. **Minimal Overlap**: Avoid complex membership scenarios
3. **Clear Naming**: Descriptive group names
4. **Regular Review**: Periodic membership validation
5. **Documentation**: Document group purposes and rules

### Assignment Strategy
1. **Start Small**: Begin with pilot groups
2. **Monitor Progress**: Track deployment success
3. **Plan for Scale**: Design for growth
4. **Test Thoroughly**: Validate in test environment
5. **Communicate Clearly**: Inform users about changes

### Performance Optimization
- **Batch Operations**: Group similar assignments
- **Timing Considerations**: Avoid peak usage periods
- **Resource Planning**: Ensure adequate bandwidth
- **Monitoring**: Track deployment performance
- **Optimization**: Tune based on results

## 🔗 Related Pages

- [App Edit Interface](App-Edit-Interface.md) - Basic assignment configuration
- [Script Management](Script-Management.md) - Group-specific script execution
- [Schedule Editor](Schedule-Editor.md) - Timing assignment deployments
- [Common Issues](Common-Issues.md) - Troubleshooting assignment problems

---

*Next: Learn about automation timing in [Schedule Editor](Schedule-Editor.md)*