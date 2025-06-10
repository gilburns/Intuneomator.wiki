# Settings & Configuration

The Settings panel provides comprehensive configuration options for Intuneomator's Microsoft Entra integration, notifications, and operational preferences.

![Settings Overview](images/settings-overview.png)
*Main settings interface with all configuration sections*

## Authentication Configuration

### Microsoft Entra ID Settings
Configure your connection to Microsoft Graph API for Intune management.

**Required Fields:**
- **Tenant ID**: Your Microsoft Entra tenant identifier
- **Client (Application) ID**: The registered app ID from Azure portal
- **Authentication Method**: Choose between Certificate or Client Secret

![Authentication Settings](images/auth-settings.png)
*Microsoft Entra ID authentication configuration*

### Authentication Methods

#### Certificate-Based Authentication (Recommended)
- **Import Certificate**: Click to select and import a .p12 certificate file
- **Passphrase**: Enter certificate passphrase when prompted
- **Expiration**: Displays certificate expiration date
- **Enhanced Security**: More secure than client secrets

#### Client Secret Authentication
- **Import Secret**: Click to securely enter your client secret
- **Expiration Reminder**: Optional expiration date notification
- **Masked Display**: Secret is displayed masked for security

![Authentication Methods](images/auth-methods.png)
*Certificate vs. Client Secret authentication options*

### Test Connection
- **Validate Credentials**: Test your authentication setup
- **Permission Check**: Verifies required DeviceManagementApps.ReadWrite.All permissions
- **Real-time Feedback**: Success or error alerts with detailed information

## Teams Notifications

Configure Microsoft Teams webhook notifications for automation events.

![Teams Settings](images/teams-settings.png)
*Teams notification configuration panel*

### Notification Settings
- **Enable Notifications**: Master toggle for all Teams notifications
- **Webhook URL**: Your Teams channel webhook URL
- **Notification Style**: Choose between combined or separate notifications

### Notification Categories
**Available notification types:**
- **Cleanup Operations**: Cache and maintenance activities
- **CVE Alerts**: Security vulnerability notifications
- **Group Assignments**: Application group assignment updates
- **Label Updates**: Installomator label refresh notifications
- **App Updates**: Application version update notifications

See this article for examples of the various notification options: [Teams Notifications](Teams-Notifications-User-Guide)

## System Preferences

### Cache Management
- **Apps to Keep**: Number of previous app versions to retain in cache
- **Default**: 2 versions per application
- **Storage Optimization**: Automatically cleans older versions

![System Settings](images/system-settings.png)
*Cache and logging configuration options*

### Logging Configuration
- **Max Log Age**: Maximum age (in days) before log rotation
- **Max Log Size**: Maximum log file size (in MB) before rotation
- **Automatic Cleanup**: Old logs are automatically removed

### Application Updates
- **Update Mode**: Choose how Intuneomator handles self-updates
  - **Automatic**: Download and install updates automatically
  - **Notify Only**: Receive update notifications without auto-install

## Visual Feedback

### Change Tracking
- **Highlight Changes**: Modified fields are highlighted in yellow
- **Unsaved Indicator**: Save button activates when changes are detected
- **Real-time Validation**: Immediate feedback on field changes

![Change Tracking](images/change-tracking.png)
*Visual indicators for unsaved changes*

### Status Indicators
- **Expiration Dates**: Clear display of certificate and secret expiration
- **Connection Status**: Test results with success/failure alerts
- **Save Confirmation**: Visual confirmation of successful configuration saves

## Getting Started

1. **Set up Authentication**: Enter your Tenant ID and Client ID
2. **Choose Auth Method**: Select Certificate or Client Secret
3. **Test Connection**: Verify your credentials work correctly
4. **Configure Notifications**: Set up Teams webhooks (optional)
5. **Adjust Preferences**: Set cache and logging preferences
6. **Save Settings**: Click Save to apply all changes

![Setup Workflow](images/setup-workflow.png)
*Recommended configuration workflow*