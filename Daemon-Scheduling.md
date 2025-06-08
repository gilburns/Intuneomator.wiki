# Daemon Scheduling

![Daemon Scheduling Overview](images/daemon-scheduling-overview.png)

Intuneomator provides a powerful and flexible daemon scheduling system that allows users to automate maintenance and processing tasks. The Schedule Editor interface enables precise control over when and how frequently four different types of automated tasks execute through the macOS Launch Daemon system.

## Overview

The daemon scheduling system leverages macOS Launch Daemons to run background tasks with system-level privileges. This approach ensures reliable execution of automation tasks even when the main Intuneomator application is not running, providing enterprise-grade automation capabilities.

![Schedule Editor Interface](images/schedule-editor-interface.png)

### Key Benefits
- **Reliable Execution**: Tasks run with system privileges regardless of user login status
- **Flexible Scheduling**: Support for daily or specific weekday scheduling with precise time control
- **Multiple Task Types**: Four different automation categories with distinct purposes
- **Centralized Management**: Single interface for configuring all automated tasks
- **Real-time Validation**: Immediate feedback on schedule changes and conflicts
- **Persistent Configuration**: Schedules survive system reboots and application updates

## The Four Daemon Types

Intuneomator manages four distinct types of automated tasks, each serving specific operational needs:

### 1. Automation Daemon
**Purpose**: Core automation engine for processing Installomator labels

![Automation Daemon Configuration](images/automation-daemon-config.png)

- **Launch Daemon Label**: `com.gilburns.intuneomator.automation`
- **Service Argument**: `intune-automation`
- **Icon**: 🔄
- **Recommended Frequency**: Daily (at least once per day)

**What it does**:
- Scans for automation-ready label folders in the ManagedTitles directory
- Processes each folder through the complete automation workflow:
  - Downloads latest application versions using Installomator
  - Creates DMG/PKG packages as needed
  - Uploads packages to Microsoft Intune
  - Assigns applications to configured groups
- Sends Teams notifications for successful/failed processing
- Checks authentication certificate/secret expiration dates

**Typical Schedule**: 
- **Enterprise**: Twice daily (morning and evening) to catch new releases quickly
- **Small Office**: Once daily during off-hours
- **Testing**: Multiple times per day for rapid iteration

### 2. Cleanup Daemon
**Purpose**: Maintenance tasks for cache and log file management

![Cleanup Daemon Configuration](images/cleanup-daemon-config.png)

- **Launch Daemon Label**: `com.gilburns.intuneomator.cachecleaner`
- **Service Argument**: `cache-cleanup`
- **Icon**: 🗑️
- **Recommended Frequency**: Weekly

**What it does**:
- Removes old cached downloads from `/Library/Application Support/Intuneomator/Cache/`
- Maintains configured number of application versions (default: 2 versions)
- Cleans up expired log files from system and user log directories
- Frees disk space by removing unnecessary temporary files
- Maintains optimal performance by preventing cache bloat

**Cache Management**:
The cleanup daemon respects the "Apps to Keep" setting, which determines how many versions of each application to retain in the cache and in Intune.

![Cache Cleanup Rule Display](images/cache-cleanup-rule.png)

**Typical Schedule**:
- **Weekly**: Sunday night or early Monday morning

### 3. Label Updater Daemon
**Purpose**: Keeps Installomator labels current with latest definitions

![Label Updater Daemon Configuration](images/label-updater-daemon-config.png)

- **Launch Daemon Label**: `com.gilburns.intuneomator.labelupdater`
- **Service Argument**: `label-update`
- **Icon**: 🏷️
- **Recommended Frequency**: Weekly

**What it does**:
- Checks for updates to the Installomator label repository
- Downloads and installs the latest label definitions
- Updates in-use labels to reflect new download URLs, version detection methods, and installation procedures
- Sends Teams notifications about label updates and affected applications
- Ensures compatibility with the latest application releases

**Label Update Process**:
1. Compares local Installomator version with remote repository
2. Downloads updated labels if newer version available
3. Identifies which labels in active use have been updated
4. Sends notification with details of updated applications
5. Logs all changes for audit purposes

**Typical Schedule**:
- **Weekly**: Friday afternoon to prepare for weekend processing
- **Bi-weekly**: For stable environments with frequent application changes

### 4. Updater Daemon
**Purpose**: Self-maintenance for Intuneomator application updates

![Updater Daemon Configuration](images/updater-daemon-config.png)

- **Launch Daemon Label**: `com.gilburns.intuneomator.updatecheck`
- **Service Argument**: `update-check`
- **Icon**: ⚡
- **Recommended Frequency**: Weekly (conservative approach)
- **Unschedule**: To manually apply updates when you are ready

**What it does**:
- Checks for available Intuneomator application updates
- Downloads and validates update packages
- Performs automatic installation of updates or only notifies you updates are available
- Notifies via Teams if an update has been applied, or is available
- Maintains application security and feature currency

**Update Safety**:
- Validates digital signatures and checksums

**Typical Schedule**:
- **Weekly**: Conservative approach for stable operations

## Schedule Editor Interface

The Schedule Editor provides an intuitive interface for configuring all daemon schedules through a single, unified view.

![Schedule Editor Main Interface](images/schedule-editor-main.png)

### Interface Components

#### Task Type Selection
![Task Type Dropdown](images/task-type-dropdown.png)

The dropdown menu allows selection between the four daemon types. Each selection updates:
- Task icon and description
- Current schedule display
- Save button label
- Relevant help text

#### Schedule Table
![Schedule Table View](images/schedule-table-view.png)

The table displays all configured execution times for the selected task type:
- **Display Format**: "Weekday @ HH:MM" (e.g., "Monday @ 14:30", "Daily @ 09:00")
- **Sorting**: Chronological order by weekday and time
- **Selection**: Click to select entry for editing or deletion
- **Real-time Updates**: Immediately reflects changes from controls

#### Time Configuration Controls
![Time Configuration Controls](images/time-config-controls.png)

**Time Picker**: Standard macOS time picker for hour and minute selection
- 24-hour format display
- Minute-level precision
- Scroll wheel and keyboard input support

**Weekday Selector**: Dropdown for execution frequency
- **Daily**: Executes every day at specified time
- **Specific Weekdays**: Sunday through Saturday options
- **Multiple Schedules**: Add multiple entries for complex scheduling needs

#### Action Buttons
![Schedule Action Buttons](images/schedule-action-buttons.png)

**Add**: Creates new schedule entry with current picker values
**Update**: Modifies selected table entry with new picker values  
**Delete**: Removes selected schedule entry from configuration
**Save Schedule**: Commits all changes to Launch Daemon plist files
**Done**: Closes the schedule editor

### Advanced Scheduling Scenarios

#### Multiple Daily Executions

Configure multiple execution times per day:
```
Daily @ 08:30
Daily @ 12:00  
Daily @ 17:00
```

#### Weekday-Specific Scheduling

Different schedules for different days:
```
Monday @ 09:00
Wednesday @ 09:00
Friday @ 09:00
Saturday @ 06:00
```

#### Mixed Scheduling Patterns

Combination of daily and specific weekday schedules:
```
Daily @ 23:00      (nightly cleanup)
Monday @ 08:00     (weekly update check)
Friday @ 17:00     (end-of-week processing)
```

## Schedule Management Workflow

### Creating a New Schedule

![Creating New Schedule Workflow](images/create-schedule-workflow.png)

1. **Select Task Type**: Choose from Automation, Cleanup, Label Updater, or Updater
2. **Set Time**: Use time picker to specify execution time
3. **Choose Frequency**: Select "Daily" or specific weekday
4. **Add Entry**: Click "Add" to create schedule entry
5. **Repeat**: Add additional execution times as needed
6. **Save Configuration**: Click "Save Schedule for [Task Type]" to apply changes

### Modifying Existing Schedules

![Modifying Schedule Workflow](images/modify-schedule-workflow.png)

1. **Load Current Schedule**: Select task type to view existing schedule
2. **Select Entry**: Click table row to select schedule for modification
3. **Update Values**: Modify time or weekday using controls
4. **Apply Changes**: Click "Update" to modify selected entry

### Removing Schedules

![Removing Schedule Workflow](images/remove-schedule-workflow.png)

**Individual Entry Removal**:
1. Select schedule entry in table
2. Click "Delete" to remove entry

**Complete Schedule Removal**:
1. Delete all entries from table
2. Save to remove Launch Daemon entirely
3. Task will no longer execute automatically

## Technical Implementation

### Launch Daemon Architecture

Each scheduled task creates a dedicated Launch Daemon plist file in `/Library/LaunchDaemons/`:
- `com.gilburns.intuneomator.automation.plist`
- `com.gilburns.intuneomator.cachecleaner.plist`
- `com.gilburns.intuneomator.labelupdater.plist`
- `com.gilburns.intuneomator.updatecheck.plist`

### Plist Structure Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.gilburns.intuneomator.automation</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Library/Application Support/Intuneomator/IntuneomatorService</string>
        <string>intune-automation</string>
    </array>
    <key>StartCalendarInterval</key>
    <array>
        <dict>
            <key>Hour</key>
            <integer>8</integer>
            <key>Minute</key>
            <integer>30</integer>
        </dict>
        <dict>
            <key>Weekday</key>
            <integer>2</integer>
            <key>Hour</key>
            <integer>20</integer>
            <key>Minute</key>
            <integer>0</integer>
        </dict>
    </array>
</dict>
</plist>
```

## Best Practices

### Scheduling Recommendations

#### Production Environments
- **Automation**: Twice daily (08:30, 20:30) to catch updates quickly
#### Development/Testing Environments
- **Automation**: Every 4 hours during business hours for rapid iteration
- **On Demand**: Or keep the update the same as Production, and make use of the OnDemand running of automations.
#### Small Office Environments
- **Automation**: Daily at night (02:00) when systems are idle

#### All Environments for other schedules
- **Cleanup**: Daily to prevent disk space issues
- **Label Updater**: Weekly is sufficient. The Installomator label update cadence is generally measure in months.
- **Updater**: Weekly is sufficient. Since this is all new, we'll have to see what the update cadence turns out to be for Intuneomator
### Conflict Avoidance

**Time Separation**: Avoid scheduling multiple daemons at the same time
- Stagger execution by at least a few minutes
- Consider task duration when planning schedules

**Resource Considerations**: 
- Automation daemon is most resource-intensive. It is also dependent on how many automations are configured.

### Monitoring and Maintenance

**Daemon Log File Locations**:
- `/var/log/com.gilburns.intuneomator.automation.out.log`
- `/var/log/com.gilburns.intuneomator.cachecleaner.out.log`
- `/var/log/com.gilburns.intuneomator.labelupdater.out.log`
- `/var/log/com.gilburns.intuneomator.updatecheck.out.log`

**Teams Notifications**: Configure a web hook notifications for:
- Successful automation runs with processing summaries
- Failed automation attempts with error details
- Label update notifications with affected applications
- Update availability and installation results

## Troubleshooting

### Common Issues

![Troubleshooting Guide](images/troubleshooting-guide.png)

#### Schedule Not Executing
1. **Verify Plist Installation**: Check `/Library/LaunchDaemons/` for correct plist files
2. **Check Launch Daemon Status**: Use `sudo launchctl list | grep intuneomator`
3. **Review System Logs**: Examine `/var/log/system.log` for Launch Daemon errors
4. **Validate Permissions**: Ensure service binary has correct ownership and permissions

#### Execution Failures
1. **Authentication Issues**: Verify certificate/secret validity
2. **Network Connectivity**: Test Microsoft Graph API access
3. **Disk Space**: Ensure adequate space for downloads and processing
4. **Service Dependencies**: Confirm XPC service is running and responsive

#### Schedule Editor Issues
1. **Permission Denied**: Verify application has necessary privileges
2. **XPC Connection Failed**: Restart Intuneomator application
3. **Schedule Not Saving**: Check system disk space and plist file permissions
4. **Time Display Issues**: Verify system time zone and format settings

### Advanced Diagnostics

**Manual Daemon Testing**:
```bash
# Test automation daemon manually
sudo /Library/Application Support/Intuneomator/IntuneomatorService intune-automation

# Check daemon status
sudo launchctl list | grep com.gilburns.intuneomator

# Load/unload daemon manually
sudo launchctl bootout system /Library/LaunchDaemons/com.gilburns.intuneomator.automation.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.gilburns.intuneomator.automation.plist
```

**Log Analysis**:
```bash
# Monitor real-time daemon output
tail -f /var/log/com.gilburns.intuneomator.automation.out.log

# Check for daemon errors
grep ERROR /var/log/com.gilburns.intuneomator.*.log

# Review Launch Daemon system messages
grep intuneomator /var/log/system.log
```

The daemon scheduling system provides enterprise-grade automation capabilities with the flexibility to adapt to any organizational needs. By leveraging macOS Launch Daemons, Intuneomator ensures reliable, persistent task execution that scales from small offices to large enterprise environments.

---
