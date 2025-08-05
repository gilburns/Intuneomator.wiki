# Scheduled Reports Guide

This guide explains how to create, manage, and configure automated scheduled reports in Intuneomator.

## Overview

Scheduled Reports allow you to automate the generation and delivery of Intune reports. Reports can be configured to run daily, weekly, or monthly, with results automatically uploaded to Azure Storage and optional Teams notifications sent when reports complete.

## Prerequisites

Before using scheduled reports, ensure you have:

- **Azure Storage configured** in Intuneomator Settings
- **Teams webhook URL** (optional, for notifications)
- **Appropriate Microsoft Graph permissions** for report generation

> **Note**: See the [Azure Storage Configuration Guide](Azure-Storage-Setup-Guide) for setup instructions.

## Accessing Scheduled Reports

### From Reports Export Window
1. Open **Reports → Export Reports** from the main menu
2. Select a report type from the dropdown
3. Click **"Schedule Report"** to create a new scheduled report
4. Click **"Manage Schedules"** to view existing scheduled reports

### From Main Menu
Navigate to **Reports → Manage Scheduled Reports** to open the schedule manager directly.

## Managing Scheduled Reports
![Scheduled Reports Manager](images/scheduled-reports-manager.png)
*The Scheduled Reports Manager showing existing scheduled reports*

### Schedule Manager Interface

The Scheduled Reports Manager displays all your automated reports in a table with the following information:

- **Report Name**: Custom name for the scheduled report
- **Report Type**: The Intune report being generated
- **Schedule**: How often the report runs (Daily, Weekly, Monthly)
- **Next Run**: When the report will next execute
- **Status**: Whether the schedule is enabled or disabled
- **Last Result**: Success/failure status of the most recent run

### Managing Existing Schedules

#### Edit a Scheduled Report
1. Select a report from the list
2. Click **"Edit"** or double-click the report row
3. Modify settings in the Schedule Editor (see below)
4. Click **"Save"** to apply changes

#### Enable/Disable Schedules
1. Select one or more reports from the list
2. Click **"Enable"** or **"Disable"** to toggle the schedule status
3. Disabled schedules will not run until re-enabled

#### Delete Scheduled Reports
1. Select one or more reports from the list  
2. Click **"Delete"** to permanently remove the schedules
3. Confirm the deletion when prompted

#### View Report Details
- Click on any report to see detailed information
- Review last run results and error messages (if any)
- Check next scheduled execution time

## Creating and Configuring Scheduled Reports

### Schedule Editor Interface
![Schedule Editor](images/schedule-editor.png)
*The Schedule Editor showing all configuration options*

The Schedule Editor provides comprehensive options for configuring automated reports:

### Basic Information

#### Report Details
- **Report Name**: Enter a descriptive name for your scheduled report
- **Description**: Optional description explaining the report's purpose
- **Report Type**: Select the Intune report to generate (same options as manual export)
- **Format**: Choose CSV or JSON output format

#### Column Selection
- **Column Selection**: Choose which data columns to include in your reports
- **Select Columns Button**: Opens a searchable dialog showing all available columns for the selected report type
- **Column Status**: Shows how many columns are selected (e.g., "24 of 67 columns selected")
- **Smart Defaults**: Reports start with sensible default columns, but you can customize as needed

> **New Feature**: Column selection allows you to customize exactly which data fields are included in your scheduled reports. This is especially useful for reports with many columns (some have 60+ available columns) - you can focus on just the data you need.

### Schedule Configuration

#### Frequency Options
- **Daily**: Report runs every day at the specified time
- **Weekly**: Report runs once per week on the selected day
- **Monthly**: Report runs once per month on the specified day

#### Time Settings
- **Time of Day**: Set the time when the report should run (24-hour format)
- **Time Zone**: Reports run in your system's time zone
- **Start Date**: When the schedule should begin (defaults to today)
- **End Date**: Optional end date for the schedule

#### Advanced Scheduling
- **Weekly**: Choose which day of the week (Monday through Sunday)
- **Monthly**: Choose which day of the month (1st through 31st)

### Filter and Column Configuration

#### Filtering Options
Apply the same filtering options available in manual reports:

- **Device Filters**: Filter by device ID, name, compliance state, management agents
- **Date Filters**: Set date ranges for time-sensitive data
- **User Filters**: Filter by user ID, email, or name
- **Platform Filters**: Limit results to specific device platforms

#### Advanced Column Selection
![Column Selection Dialog](images/column-selection-dialog.png)
*The Column Selection dialog showing searchable columns with checkboxes*

**Using Column Selection:**
1. Click **"Select Columns"** button next to the report format options
2. **Search**: Use the search box to quickly find specific columns by name or API key
3. **Select/Deselect**: Check boxes for columns you want to include
4. **Bulk Actions**: Use "Select All" or "Deselect All" for quick changes
5. **Review**: The status shows "X of Y columns selected" to track your selection
6. **Apply**: Click "OK" to save your column choices

**Column Information Displayed:**
- **Column Name**: User-friendly display name for the data field
- **API Key**: The technical field name used by Microsoft Graph API
- **Checkbox**: Select/deselect individual columns

> **Tips**: 
> - Use filters to reduce the number of records, and column selection to reduce the data fields per record
> - Search functionality is essential when working with reports that have 60+ available columns
> - Column selections are saved with each scheduled report for consistency
> - Start with default columns and then customize based on your specific needs

### Delivery Configuration

#### Azure Storage Settings
- **Storage Configuration**: Select which Azure Storage account to use
- **Folder Path**: Specify the folder structure for storing reports
  - Use placeholders like `{reportType}` and `{date}` for organization
- **File Name Template**: Customize the naming pattern for report files
  - Available placeholders: `{reportName}`, `{date}`, `{time}`, `{jobId}`, `{extension}`

#### Shareable Links
- **Create Shareable Link**: Generate download links for easy access
- **Link Expiration**: Set how long download links remain valid (1-365 days)
- **Sharable Limits:** You cannot create a sharable link that lasts longer than the storage cleanup rule. (Otherwise the file would potentially already be deleted when someone clicked to download it. 😁)

### Notification Configuration

#### Teams Integration
- **Enable Notifications**: Send Teams messages when reports complete
- **Use Global Webhook**: Use the webhook configured in Intuneomator settings
- **Custom Webhook**: Specify a different Teams channel webhook URL
- **Message Template**: Customize the notification message content

#### Notification Variables
Use these variables in custom message templates:
- `{reportName}`: Name of the scheduled report
- `{recordCount}`: Number of records in the report
- `{fileSize}`: Size of the generated file
- `{format}`: Report format (CSV/JSON)
- `{azureLink}`: Download link (if shareable links enabled)
- `{expirationDate}`: When the download link expires

## Best Practices

### Scheduling Recommendations

**Timing Considerations**
- Schedule reports during off-peak hours to avoid impacting system performance
- Stagger multiple reports to prevent overlapping execution
- Consider time zones when scheduling for global organizations

**Frequency Guidelines**
- **Daily**: Use for critical compliance reports or rapidly changing data
- **Weekly**: Good for general inventory and status reports
- **Monthly**: Suitable for trend analysis and executive summaries

### Storage Organization

**Folder Structure**
```
/reports/
  /devices/
    /inventory/
    /compliance/
  /applications/
    /installation/
    /inventory/
```

**File Naming**
- Include date stamps for chronological organization
- Use descriptive names that indicate content and scope
- Consider file name length limits in your storage system

### Notification Strategy

**Teams Channels**
- Create dedicated channels for different report types
- Use separate channels for critical vs. informational reports
- Consider notification frequency to avoid channel spam

**Message Templates**
- Keep messages concise but informative
- Include key metrics like record counts and file sizes
- Provide clear download links when using shareable links

## Monitoring and Troubleshooting

### Checking Report Status

#### In Schedule Manager
- Review the "Last Result" column for success/failure status
- Check "Next Run" times to verify schedules are active
- Look for warning indicators on failed reports

#### In Application Logs
- Check Intuneomator logs for detailed error messages
- Review Microsoft Graph API response codes
- Monitor Azure Storage upload success/failure

### Common Issues

**Reports Not Running**
- Verify the schedule is enabled in the manager
- Check that the next run time is in the future
- Confirm Microsoft Graph API credentials are valid
- Ensure the scheduled reports daemon is running

**Upload Failures**
- Verify Azure Storage configuration and credentials
- Check storage account permissions and quotas
- Review network connectivity to Azure Storage endpoints

**Notification Issues**
- Test Teams webhook URLs manually
- Verify webhook permissions in Teams
- Check notification settings in the schedule configuration

**Large Report Timeouts**
- Apply filters to reduce report size
- Consider breaking large reports into smaller, focused reports
- Monitor report execution times and adjust scheduling accordingly

### Performance Optimization

**Resource Management**
- Limit concurrent scheduled reports to avoid system overload
- Use filters to reduce processing time and storage requirements
- **Use column selection** to reduce file sizes and processing time by excluding unnecessary data fields
- Monitor disk space for temporary files during processing

**Network Considerations**
- Schedule large reports during low-bandwidth periods
- Consider report frequency vs. data freshness requirements
- Monitor Azure Storage transfer costs for large reports

## Scheduled Report Examples

### Daily Compliance Report
- **Report Type**: Device Compliance Summary
- **Schedule**: Daily at 6:00 AM
- **Filters**: Non-compliant devices only
- **Columns**: Essential compliance fields only (Device Name, Compliance State, Last Contact, User)
- **Delivery**: Azure Storage with 7-day shareable links
- **Notifications**: Teams channel for IT Security team

### Weekly Device Inventory
- **Report Type**: Devices with Inventory
- **Schedule**: Weekly on Mondays at 8:00 AM
- **Filters**: All active devices, last contact within 30 days
- **Columns**: Core inventory fields (Device Name, Model, OS Version, Storage, Memory, Last Contact)
- **Delivery**: Azure Storage in `/inventory/weekly/` folder
- **Notifications**: Teams channel for IT Operations

### Monthly Executive Summary
- **Report Type**: Device Enrollment Activity  
- **Schedule**: Monthly on the 1st at 9:00 AM
- **Filters**: Previous month's data only
- **Columns**: High-level metrics only (Enrollment Date, Platform, Status, User Count)
- **Delivery**: Azure Storage with 30-day shareable links
- **Notifications**: Teams channel for IT Leadership

## Next Steps

- **Test your schedules** with short intervals initially to verify configuration
- **Monitor execution logs** during the first few runs to identify issues
- **Adjust timing and frequency** based on your organization's needs
- **Set up alerts** for failed report executions
- **Document your reporting schedule** for team members and stakeholders

---

*For manual report exports, see the [Reports Export Guide](Reports-Export-Guide). For Azure Storage configuration, see the [Azure Storage Setup Guide](Azure-Storage-Setup-Guide).*