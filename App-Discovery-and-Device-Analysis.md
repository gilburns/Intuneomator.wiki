# App Discovery and Device Analysis

![App Discovery Overview](images/app-discovery-overview.png)

The App Discovery and Device Analysis system provides powerful capabilities for discovering applications installed across your macOS fleet through Microsoft Intune, matching them with available Installomator labels, and analyzing device deployment patterns. This intelligent system enables administrators to identify automation opportunities and streamline application management across managed devices.

## Overview

The discovery system leverages Microsoft Graph API's detected applications endpoint to provide real-time insights into your macOS application landscape. By correlating this live data with Intuneomator's extensive library of 900+ Installomator labels, administrators can quickly identify which applications can be automated and understand deployment patterns across their device fleet.

![Discovery System Architecture](images/discovery-system-architecture.png)

### Key Capabilities
- **Live Intune Integration**: Real-time retrieval of detected applications from Microsoft Graph API
- **Intelligent Label Matching**: Automatic correlation with 700+ Installomator automation labels
- **Device Analysis**: Deep insights into application deployment across managed devices
- **Automation Opportunities**: Instant identification of applications ready for automated management
- **Export Functionality**: CSV export capabilities for reporting and analysis
- **Search and Filtering**: Advanced filtering options for focused analysis

## Core Components

The App Discovery system consists of two primary view controllers that work together to provide comprehensive application and device insights:

### DiscoveredAppsViewController
**Purpose**: Main interface for discovering and analyzing detected applications

![Discovered Apps Interface](images/discovered-apps-interface.png)

**Key Features**:
- Fetches live application data from Microsoft Intune
- Matches applications with available Installomator labels
- Provides filtering for apps with automation potential
- Enables instant automation setup for matched applications
- Supports comprehensive search across app names and labels

### DevicesSheetViewController  
**Purpose**: Detailed device analysis for specific applications

![Devices Sheet Interface](images/devices-sheet-interface.png)

**Key Features**:
- Shows device lists for selected applications
- Provides device details including name, ID, and user email
- Supports CSV export for reporting and analysis
- Enables device-level deployment analysis

## App Discovery Interface

### Main Discovery View

The primary interface provides a comprehensive view of all detected applications with powerful analysis capabilities:

![App Discovery Main View](images/app-discovery-main-view.png)

#### Interface Components

**Application Table**: Central table displaying discovered applications with sortable columns:
- **Display Name**: Application name as detected by Intune
- **Version**: Current version detected across devices  
- **Device Count**: Number of devices where app is installed
- **Installomator Label**: Matched automation label (or "No match detected")

**Search Controls**: Powerful filtering capabilities for focused analysis:

![Search and Filter Controls](images/search-filter-controls.png)

- **Search Field**: Real-time search across application names and Installomator labels
- **Filter Matched Checkbox**: Toggle to show only applications with available automation labels
- **Count Display**: Shows filtered results count vs. total discovered applications

**Action Buttons**: Context-sensitive buttons for selected applications:

![Action Buttons](images/action-buttons.png)

- **Automate Label**: Creates automated management for matched applications
- **Preview Label**: Shows Installomator script content for review
- **View Devices**: Opens device analysis sheet for deployment insights

### Application Matching Logic

The system implements sophisticated matching logic to correlate detected applications with Installomator labels:

![App Matching Logic](images/app-matching-logic.png)

#### Matching Process

1. **Label Library Scanning**: Reads all 900+ Installomator label scripts from disk
2. **Name Extraction**: Parses `name` and `appName` fields from each script
3. **Correlation Mapping**: Creates mappings between application names and label identifiers
4. **Multi-Label Support**: Handles applications with multiple matching labels
5. **Duplicate Generation**: Creates separate table rows for each matching label

#### Matching Criteria

**Primary Match Fields**:
- **name**: Direct application name from Installomator script
- **appName**: Application bundle name (with .app extension removed)

**Example Matching**:
```bash
# In firefox.sh
name="Firefox"
appName="Firefox.app"

# Matches detected app: "Firefox" → "firefox" label
# Also matches: "Mozilla Firefox" → "firefox" label  
```

#### Multiple Label Handling

![Multiple Label Handling](images/multiple-label-handling.png)

When applications match multiple Installomator labels:
- **Separate Rows**: Each matching label creates a distinct table row
- **Individual Actions**: Each row can be automated independently
- **Label Specificity**: Allows choosing the most appropriate automation approach

**Example Scenario**:
```
App: "Microsoft Teams"
├── Row 1: Microsoft Teams → microsoftteams (classic version)
├── Row 2: Microsoft Teams → microsoftteamswork (work version)
└── Row 3: Microsoft Teams → msteams (alternative label)
```

### Search and Filtering Capabilities

#### Advanced Search Functionality

![Advanced Search](images/advanced-search.png)

**Search Scope**: Searches across multiple fields simultaneously
- Application display names (case-insensitive)
- Installomator label names
- Real-time filtering as you type
- Highlights matching content in results

**Search Examples**:
- `"office"` → Finds Microsoft Office, LibreOffice, OnlyOffice
- `"browser"` → Finds applications with browser-related labels
- `"adobe"` → Discovers all Adobe Creative Suite applications

#### Filtering Options

**Filter Matched Applications**:

![Filter Matched Toggle](images/filter-matched-toggle.png)

- **Enabled**: Shows only applications with available Installomator labels
- **Disabled**: Shows all detected applications including unmatchable ones
- **Use Case**: Quickly identify automation opportunities

**Result Counts**:
```
"125 of 558" = 125 visible after search/filter from 558 total matches
```

## Automation Workflow

### Creating Automated Management

When a suitable application match is identified, the automation process is streamlined:

![Automation Workflow](images/automation-workflow.png)

#### Step-by-Step Process

1. **Selection**: Choose application with matching Installomator label
2. **Label Preview**: Optionally review script content before automation
3. **Automate Action**: Click "Automate Label" to begin setup
4. **Background Processing**: System creates managed title directory structure
5. **Main Window Integration**: New automation appears in main application interface
6. **Configuration**: Complete setup in main window (metadata, groups, scheduling)

#### Label Preview Feature

![Label Preview Popover](images/label-preview-popover.png)

**Preview Capabilities**:
- **Script Content**: Full Installomator label
- **Variable Review**: Examine download URLs, version detection, and installation methods
- **Compatibility Check**: Verify script requirements and dependencies
- **Decision Support**: Make informed choices before automation

**Preview Interface**:
- **Popover Display**: Non-modal interface for easy reference
- **Scrollable Content**: Handle long scripts with proper navigation
- **Copy Support**: Text selection for reference or customization

### Success and Error Handling

![Automation Success Dialog](images/automation-success-dialog.png)
**Success Flow**:
- Confirms successful automation setup
- Provides next steps guidance
- Integrates with main window workflow
- Updates application state appropriately

**Error Scenarios**:
- **Missing Labels**: Clear messaging when automation isn't available
- **Permission Issues**: Guidance for resolving access problems


## Device Analysis System

### Detailed Device Insights

The device analysis component provides comprehensive insights into application deployment patterns:

![Device Analysis Sheet](images/device-analysis-sheet.png)

#### Device Information Display

**Device Table Columns**:
- **Device Name**: Human-readable device identifier
- **Device ID**: Unique Intune device identifier
- **Email Address**: Primary user email associated with device

**Table Features**:
- **Sortable Columns**: Click headers to sort by any field
- **Selectable Text**: Copy device information for external use
- **Resizable Interface**: Adjustable window size with persistent preferences
- **Scrollable Content**: Handle large device lists efficiently

#### Use Cases for Device Analysis

**Deployment Planning**:

![Deployment Planning Analysis](images/deployment-planning-analysis.png)

- **Scope Assessment**: Understand deployment breadth before automation
- **User Impact**: Identify affected users through email addresses
- **Device Targeting**: Select specific devices for pilot deployments
- **Rollout Strategy**: Plan phased deployments based on device distribution

**Compliance Monitoring**:
- **Version Tracking**: Identify devices with outdated application versions
- **Coverage Analysis**: Ensure comprehensive application deployment
- **Exception Handling**: Identify devices requiring special attention

### Export and Reporting

#### CSV Export Functionality

![CSV Export Options](images/csv-export-options.png)

**Export Features**:
- **Complete Device Lists**: Full device information for selected applications
- **Formatted Output**: Professional CSV format for spreadsheet import
- **Custom Filenames**: Application-specific naming for easy organization
- **Header Inclusion**: Proper column headers for data analysis

**Export Use Cases**:
- **Management Reporting**: Share deployment status with stakeholders
- **Compliance Documentation**: Maintain records for audit purposes
- **External Analysis**: Import into BI tools or Excel for advanced analysis
- **User Communication**: Create deployment notification lists

**Sample CSV Output**:
```csv
Device Name, ID, Email Address
"MacBook-Pro-001","abc123-def456-ghi789","john.doe@company.com"
"iMac-Marketing-02","xyz789-uvw456-rst123","jane.smith@company.com"
"Mac-Studio-Design","mno345-pqr678-stu901","design.team@company.com"
```

## Technical Implementation

### Microsoft Graph API Integration

![Graph API Integration](images/graph-api-integration.png)

#### API Endpoints Used

**Detected Applications**:
```
GET https://graph.microsoft.com/beta/deviceManagement/detectedApps
```
- **Purpose**: Retrieve all applications detected across managed devices
- **Pagination**: Handles large datasets with automatic pagination
- **Filtering**: Server-side filtering for macOS platform applications

**Device Details**:
```  
GET https://graph.microsoft.com/beta/deviceManagement/detectedApps/{appId}/managedDevices
```
- **Purpose**: Retrieve device list for specific detected applications
- **Selection**: OData select for specific device properties
- **Optimization**: Minimal data transfer for performance

#### Authentication and Security

**OAuth2 Flow**:
- **Bearer Token**: Uses authentication tokens from Setup Wizard configuration
- **Permission Scope**: Requires `DeviceManagementApps.ReadWrite.All` permission
- **Error Handling**: Graceful handling of authentication failures and permission issues

**Security Considerations**:
- **Privilege Separation**: Graph API calls performed through XPC service
- **Token Management**: Secure token storage and refresh handling
- **Data Privacy**: Device information handled according to privacy requirements

## Integration with Main Application

### Workflow Integration

The App Discovery system seamlessly integrates with Intuneomator's main workflow:

![Main App Integration](images/main-app-integration.png)

### User Experience Flow

![User Experience Flow](images/user-experience-flow.png)

#### Typical Usage Scenarios

**New Environment Setup**:
1. **Initial Discovery**: Run discovery to understand current application landscape
2. **Opportunity Assessment**: Filter for applications with automation potential
3. **Prioritization**: Focus on high-device-count applications for maximum impact
4. **Pilot Automation**: Start with familiar applications for validation
5. **Scale Deployment**: Expand to additional applications based on success

**Ongoing Management**:
1. **Regular Discovery**: Periodic scans to identify new applications
2. **Version Tracking**: Monitor for version changes across device fleet
3. **Compliance Monitoring**: Ensure automation coverage for critical applications
4. **Optimization**: Adjust automation based on deployment patterns

## Best Practices

### Discovery Strategy

![Discovery Best Practices](images/discovery-best-practices.png)

#### Effective Discovery Workflows

**Regular Check Application Discovery**:
- **Weekly Discovery**: Identify new applications quickly
- **Monthly Analysis**: Deep dive into deployment patterns
- **Quarterly Review**: Assess automation effectiveness and coverage

**Filtering Strategies**:
- **Start with Matched**: Begin with applications having available automation
- **High Device Count**: Prioritize applications with broad deployment
- **Critical Applications**: Focus on business-critical software first
- **Version Consistency**: Target applications with version sprawl

## Troubleshooting

### Common Issues and Solutions

![Troubleshooting Guide](images/troubleshooting-guide.png)

#### Discovery Problems

**No Applications Found**:
1. **Permission Check**: Verify `DeviceManagementApps.ReadWrite.All` permission
2. **Authentication**: Confirm valid OAuth token and proper setup
3. **Device Enrollment**: Ensure devices are properly enrolled in Intune
4. **Platform Filter**: Verify macOS devices exist in managed environment

**Incomplete Data**:
1. **API Limitations**: Check for Graph API throttling or rate limits
2. **Pagination Issues**: Verify all pages are being processed
3. **Network Connectivity**: Ensure stable internet connection
4. **Service Status**: Check Microsoft Graph API service health

#### Matching Problems

**Labels Not Matching**:
1. **Label Updates**: Ensure Installomator labels are current. They should be updating automatically
2. **Name Variations**: Check for application name discrepancies
3. **Script Format**: Verify proper parsing of label scripts
4. **Case Sensitivity**: Review case-insensitive matching logic

**Multiple Unwanted Matches**:
1. **Label Specificity**: Choose most appropriate label from options
2. **Script Review**: Use preview function to verify automation approach
3. **Custom Labels**: Consider creating custom labels for specific needs
4. **Exclusion Lists**: Implement filtering for unwanted matches

#### Device Analysis Issues

**Device List Empty**:
1. **Application ID**: Verify correct application identifier in request
2. **Device Association**: Confirm application is actually installed on devices
3. **Graph API Scope**: Ensure proper permissions for device data access
4. **Timing Issues**: Allow time for Intune data synchronization

**Export Failures**:
1. **File Permissions**: Check write permissions for export location
2. **Data Format**: Verify CSV formatting and special character handling
3. **Large Datasets**: Consider chunking for very large device lists
4. **Memory Limits**: Monitor memory usage during export operations

The App Discovery and Device Analysis system provides powerful capabilities for understanding and managing your macOS application landscape. By leveraging real-time Intune data and intelligent automation matching, administrators can quickly identify opportunities for streamlined application management and gain valuable insights into their device fleet deployment patterns.

---
