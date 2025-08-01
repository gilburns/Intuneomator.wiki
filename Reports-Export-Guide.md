# Reports Export Guide

This guide explains how to export Intune reports using Intuneomator's Reports Export feature.

## Overview

The Reports Export feature allows you to generate and download comprehensive reports from Microsoft Intune. You can export data in CSV or JSON format with custom filtering options, making it easy to analyze your Intune environment and create documentation.

## Accessing Reports Export

1. Launch Intuneomator
2. Navigate to **Windows → Export Reports** from the main menu
3. The Reports Export window will open
![Reports Export Window](images/reports-export-window.png)
*The Reports Export interface showing available report types*

## How to Export a Report

### Step 1: Select a Report Type

1. Click the **report dropdown menu** at the top of the window
2. Browse through the categorized list of available reports:
   - **Device Management**: Device inventory, compliance, and status reports
   - **Application Management**: App installation and inventory reports  
   - **Device Compliance**: Compliance policies and device compliance status
   - **Device Configuration**: Configuration profiles and settings reports
   - **Device Enrollment**: Enrollment activity and failure reports
   - **Conditional Access**: Policy compliance and access reports
3. Select the report you want to export

### Step 2: Configure Export Options

After selecting a report, click the **"Export Report"** button. The export configuration dialog will appear with the following options:

#### Export Format
- **CSV**: Spreadsheet format, ideal for Excel analysis
- **JSON**: Structured data format, useful for further processing

#### Filter Options (if available)
Depending on the selected report, you may see filter options such as:

- **Device filters**: Device ID, device name, compliance state
- **Date filters**: Choose from preset ranges or specify custom dates
  - Last 1 day, 7 days, 15 days, 30 days, 90 days
  - More than 7 days, 15 days, 30 days, 90 days (for finding stale devices)
- **User filters**: User ID, email address, user name
- **Management filters**: Management agents, owner type, management state
![Export Configuration Dialog](images/reports-export-config-dialog.png)
*Export configuration dialog showing format and filter options*

### Step 3: Choose Save Location

1. After configuring your export options, click **"Export"**
2. Choose where to save the exported file using the file browser
3. The default filename includes the report name and timestamp for easy identification

### Step 4: Monitor Export Progress

- A progress indicator will show the export status
- Large reports may take several minutes to generate
- You can cancel the export at any time by clicking **"Cancel"**
- Status messages will keep you informed of the export progress

### Step 5: Access Your Report

Once the export completes successfully:

1. A completion dialog will appear with options to:
   - **Open File**: View the report immediately
   - **Show in Finder**: Navigate to the saved file location
   - **OK**: Close the dialog

## Report Types Available

The Reports Export feature includes dozens of pre-configured reports covering:

- **Device inventory and management status**
- **Application installation and compliance**
- **Security compliance and policy status** 
- **Enrollment activity and troubleshooting**
- **Configuration profile deployment**
- **Conditional access policy compliance**

Each report includes relevant columns and supports appropriate filtering options for that data type.

## Tips for Effective Reporting

### Filtering Best Practices
- **Use date filters** to focus on recent activity or identify stale devices
- **Apply device filters** when troubleshooting specific devices or groups
- **Combine multiple filters** to narrow down results to exactly what you need

### Format Selection
- **Choose CSV** for analysis in Excel, Numbers, or Google Sheets
- **Choose JSON** if you plan to process the data with scripts or other tools

### Large Reports
- **Filter when possible** to reduce export time and file size
- **Be patient with large datasets** - comprehensive reports can take several minutes
- **Use the cancel option** if you need to modify your filters

## Scheduled Reports

For automated reporting needs, you can create scheduled reports that run automatically and deliver results to Azure Storage with optional Teams notifications.

- Click **"Schedule Report"** to create automated reports (requires Azure Storage configuration)
- Click **"Manage Schedules"** to view and modify existing scheduled reports

> **Note**: See the [Scheduled Reports Guide](link-to-scheduled-reports-guide) for detailed instructions on setting up automated reporting.

## Troubleshooting

### Common Issues

**Report export fails or times out**
- Try applying filters to reduce the dataset size
- Check your internet connection
- Verify your Microsoft Graph API permissions are properly configured

**Empty or unexpected results**
- Review your filter settings - overly restrictive filters may exclude all results
- Verify the date range covers the period you're interested in
- Some reports may be empty if no matching data exists in your tenant

**Progress indicator stuck**
- Large reports can take 5-10 minutes or longer
- The export is likely still processing - avoid canceling unless necessary
- Check the status messages for progress updates

### Getting Help

If you encounter issues with report exports:

1. Check the application logs for detailed error messages
2. Verify your Microsoft Graph API credentials and permissions
3. Try exporting a smaller dataset with filters applied
4. Contact your administrator if authentication issues persist

## Next Steps

- **Analyze your data** using your preferred spreadsheet or data analysis tool
- **Set up scheduled reports** for regular monitoring and compliance reporting
- **Share reports** with stakeholders for decision-making and compliance documentation

---

*This guide covers the basic Reports Export functionality. For advanced features like scheduled reports and Azure Storage integration, see the related documentation.*