# Intuneomator Settings Interface Guide

## Overview

Intuneomator's settings interface has been redesigned with a modern tabbed layout that provides a more organized and user-friendly experience for IT administrators. This guide covers all aspects of the new settings system, from basic configuration to advanced Azure Storage integration.

## Table of Contents

1. [Accessing Settings](#accessing-settings)
2. [Settings Interface Overview](#settings-interface-overview)
3. [Application Settings](#application-settings)
4. [Notifications Settings](#notifications-settings)
5. [Entra ID Authentication](#entra-id-authentication)
6. [Azure Storage Configuration](#azure-storage-configuration)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)

---

## Accessing Settings

The Intuneomator settings can be accessed in several ways:

- **Menu Bar**: Navigate to `Intuneomator` → `Preferences...`
- **Keyboard Shortcut**: Press `⌘,` (Command + Comma)
- **Main Window Button**: Click the gear icon in the main window

![Settings Overview](images/settings-overview.png)

---

## Settings Interface Overview

The new settings interface features a tabbed design with four main sections:

- **🔧 Application**: General app settings and cache management
- **📢 Notifications**: Teams webhook notifications configuration
- **🔐 Entra ID**: Microsoft Entra ID authentication setup
- **☁️ Azure Storage**: Azure Storage account configuration for report delivery
![Settings Tab Bar](images/settings-tab-bar.png)

### Key Features

- **Real-time Validation**: Settings are validated as you type, with immediate feedback
- **Unsaved Changes Indicator**: The Save button only enables when changes are made
- **Tabbed Navigation**: Easy switching between different configuration areas
- **Contextual Help**: Clear labels and descriptions for all settings

---

## Application Settings

The Application settings tab manages core Intuneomator functionality and system behavior.
![App Settings](images/setting-tab1-application.png)

### Cache Management

**Apps to Keep**
- **Purpose**: Controls how many previous versions of applications are retained in the cache
- **Default**: 2 versions
- **Range**: 1-99 versions
- **Impact**: Higher values use more disk space but provide better rollback capabilities

### Logging Configuration

**Log Maximum Age**
- **Purpose**: Automatically removes log files older than the specified number of days
- **Default**: 30 days
- **Range**: 1-365 days
- **Location**: `/Library/Application Support/Intuneomator/Logs/`

**Log Maximum Size**
- **Purpose**: Limits the maximum size of individual log files
- **Default**: 50 MB
- **Range**: 1-1000 MB
- **Behavior**: Logs rotate when size limit is reached

### Update Management

**Intuneomator Update Mode**
- **Automatically keep Intuneomator up-to-date**: Downloads and installs updates automatically
- **Send Teams Notification when an update is available**: Notifies via Teams webhook but requires manual update

---

## Notifications Settings

Configure Microsoft Teams webhook notifications to stay informed about Intuneomator activities.
![App Settings](images/setting-tab2-notifications.png)

### Teams Webhook Configuration

**Send Teams Notifications**
- Enable this checkbox to activate Teams notifications
- All other notification options become available when enabled

**Teams Webhook URL**
- **Format**: Must be a valid HTTPS URL
- **Supported Domains**:
  - `webhook.office.com` (Traditional Teams webhooks)
  - `logic.azure.com` (Logic Apps webhooks)
  - `outlook.office.com` (Outlook connectors)
  - `teams.microsoft.com` (Teams connectors)

### Notification Categories

**Available Categories**:
- **Cleanup**: Notifications about cache cleanup operations
- **CVEs**: Security vulnerability notifications
- **Groups**: Group assignment notifications
- **Label Updates**: Installomator label update notifications
- **Updates**: Application update notifications

### Notification Style

**Send a notification for each software title update**
- Individual notifications for each app update
- Provides detailed information per application
- Recommended for smaller environments

**Send a notification each automation run**
- Single summary notification per automation cycle
- Reduces notification volume
- Recommended for larger environments

---

## Entra ID Authentication

Configure Microsoft Entra ID (formerly Azure AD) authentication for Microsoft Graph API access.
![App Settings](images/setting-tab3-entra.png)
### Required Information

**Tenant ID**
- Your Microsoft Entra ID tenant identifier (GUID format)
- Found in Azure Portal → Entra ID → Overview

**Client ID**
- Application (client) ID from your Entra ID app registration
- Found in Azure Portal → App registrations → [Your App] → Overview

### Authentication Methods

Intuneomator supports two authentication methods:

#### Certificate Authentication (Recommended)

**Advantages**:
- More secure than client secrets
- No expiration management required
- Supports automated workflows

**Setup**:
1. Select "Certificate" radio button
2. Click "Import Certificate" button
3. Select your `.p12` certificate file
4. Enter the certificate passphrase
5. Certificate thumbprint and expiration date will be displayed automatically
![App Settings](images/certificate-passphrase-dialog.png)

#### Client Secret Authentication

**Advantages**:
- Simpler initial setup
- No certificate management required

**Setup**:
1. Select "Secret" radio button
2. Click "Import Secret" button
3. Enter your client secret
4. Optionally set expiration date for notifications
![App Settings](images/secret-expiration-dialog.png)

### Testing Connection

**Test Connection Button**
- Automatically enables when all required fields are populated
- Validates credentials against Microsoft Graph API
- Shows success or failure message with details

### Required Permissions

Your Entra ID application must have the following Microsoft Graph permissions:
- `DeviceManagementApps.ReadWrite.All`
- `DeviceManagementConfiguration.ReadWrite.All`
- `Directory.Read.All` (if using group assignments)

---

## Azure Storage Configuration

Configure Azure Storage accounts for automated report delivery and file management.
![App Settings](images/setting-tab4-azurestorage.png)

### Storage Configuration Management

The Azure Storage tab displays a table of all configured storage locations with the following information:

- **Name**: Unique identifier for the storage configuration
- **Account**: Azure Storage account name
- **Container**: Container name within the storage account
- **Authentication**: Type of authentication (Storage Key or SAS Token)
- **Cleanup**: File cleanup configuration summary
- **Description**: Optional description of the storage purpose

### Adding New Storage Configuration

Click the "+" button to add a new storage configuration.
![App Settings](images/storage-newconfig-settings.png)
#### Basic Information

**Configuration Name**
- Unique name for this storage setup
- Must be 1-50 characters
- Alphanumeric characters, spaces, dashes, and underscores allowed
- Cannot use reserved names: "default", "system", "temp", "cache"

**Description** (Optional)
- Human-readable description of the storage purpose
- Helps identify the configuration's intended use

#### Storage Account Details

**Storage Account Name**
- Name of your Azure Storage account
- Format: lowercase letters and numbers only

**Container Name**
- Container within the storage account where files will be stored
- Will be created automatically if it doesn't exist

#### Authentication Methods

Choose one of two authentication methods:

**Storage Account Key**
- Most secure option for internal use
- Full access to the storage account
- Key is stored securely in macOS Keychain

**SAS Token**
- Shared Access Signature with limited permissions
- Can be time-limited and scope-limited
- Useful for temporary access or third-party scenarios

![App Settings](images/storage-auth-settings.png)

### File Cleanup Configuration

Configure automatic cleanup of old files to manage storage costs and organization.
![App Settings](images/storage-cleanup-settings.png)
#### Cleanup Options

**Enable Automatic Cleanup**
- Activates automatic file deletion based on age rules
- Disabled by default (files kept forever)

**Maximum File Age (Days)**
- Files older than this age will be automatically deleted
- Only applies when cleanup is enabled
- Minimum: 1 day, Maximum: 3650 days (10 years)

#### Cleanup Rules Summary

The interface provides real-time feedback about your cleanup configuration:
- **Cleanup Disabled**: "Files will be kept forever (no automatic cleanup)"
- **Cleanup Enabled**: "Files older than X day(s) will be automatically deleted"

### Managing Existing Configurations

#### Editing Configurations

**Double-click any row** in the storage configurations table to edit that configuration.

**Key Features**:
- All settings can be modified except the configuration name
- Authentication credentials are pre-populated for security
- Changes are validated in real-time
- Test connection functionality available

#### Removing Configurations

1. Select a configuration in the table
2. Click the "-" button
3. Confirm deletion in the dialog

**Note**: Removing a configuration does not delete files already stored in Azure Storage.

### Testing Storage Connections

Each storage configuration can be tested to verify connectivity and permissions:

1. Open the configuration for editing
2. Click "Test Connection" button
3. Review the test results

**Test Connection validates**:
- Network connectivity to Azure Storage
- Authentication credentials
- Container access permissions
- Basic read/write operations

---

## Common Tasks

### Setting Up Teams Notifications

1. **Create Teams Webhook**:
   - In Microsoft Teams, go to the channel where you want notifications
   - Click "..." → "Connectors" → "Incoming Webhook"
   - Configure and copy the webhook URL

2. **Configure in Intuneomator**:
   - Open Settings → Notifications tab
   - Check "Send Teams Notifications"
   - Paste the webhook URL
   - Select desired notification categories
   - Choose notification style
   - Click Save

### Configuring Azure Storage for Reports

1. **Prepare Azure Storage**:
   - Create an Azure Storage Account
   - Create a container (or note the name for auto-creation)
   - Obtain either a Storage Account Key or generate a SAS token

2. **Add Configuration in Intuneomator**:
   - Open Settings → Azure Storage tab
   - Click "+" to add new configuration
   - Fill in all required fields
   - Configure cleanup rules as needed
   - Test connection before saving

### Switching Authentication Methods

**From Secret to Certificate**:
1. Import certificate using "Import Certificate" button
2. Select "Certificate" radio button
3. Authentication will automatically switch

**From Certificate to Secret**:
1. Import secret using "Import Secret" button
2. Select "Secret" radio button
3. Authentication will automatically switch

---

## Troubleshooting

### Common Issues

#### Test Connection Button Not Enabled

**Cause**: Missing required authentication fields

**Solution**:
- **Certificate auth**: Ensure Tenant ID, Client ID, and Certificate Thumbprint are all filled
- **Secret auth**: Ensure Tenant ID, Client ID, and Client Secret are all filled

#### Teams Webhook URL Rejected

**Cause**: Invalid webhook URL format or unsupported domain

**Solution**:
- Verify URL starts with `https://`
- Ensure URL is from a supported domain:
  - `webhook.office.com`
  - `logic.azure.com`
  - `outlook.office.com`
  - `teams.microsoft.com`

#### Azure Storage Connection Fails

**Common Causes and Solutions**:

1. **Invalid Storage Account Name**
   - Verify account name is correct and exists
   - Check for typos in account name

2. **Authentication Failure**
   - Verify Storage Account Key or SAS token is current
   - Check SAS token permissions include read/write/list
   - Ensure SAS token has not expired

3. **Container Access Issues**
   - Verify container name is correct
   - Check that authentication method has permissions to create containers
   - For SAS tokens, ensure container permissions are included

4. **Network Connectivity**
   - Check internet connection
   - Verify corporate firewall allows access to Azure Storage endpoints
   - Test with Azure Storage Explorer as verification

### Validation Errors

#### "Configuration name already exists"
Choose a different name for your storage configuration.

#### "Invalid configuration name format"
Ensure name contains only letters, numbers, spaces, dashes, and underscores.

#### "Maximum configurations limit reached"
Remove unused configurations or contact support about increasing limits.

### Getting Help

1. **Check Logs**: Review logs in `/Library/Application Support/Intuneomator/Logs/`
2. **Test Connections**: Use built-in test functionality to verify configurations
3. **Documentation**: Refer to the complete documentation on GitHub
4. **Support**: Contact support with specific error messages and log excerpts

---

## Best Practices

### Security

- **Use Certificate Authentication** when possible for Entra ID
- **Limit SAS Token Permissions** to minimum required scope
- **Set SAS Token Expiration** for enhanced security
- **Regularly Rotate Secrets** and certificates before expiration

### Storage Management

- **Enable Cleanup Rules** to manage storage costs
- **Use Descriptive Names** for storage configurations
- **Test Configurations** before deploying to production
- **Monitor Storage Usage** through Azure Portal

### Notifications

- **Choose Appropriate Notification Style** based on environment size
- **Filter Notification Categories** to reduce noise
- **Test Webhook URLs** before deploying

---

## Version History

- **v1.1.0**: Introduced tabbed settings interface
- **v1.1.0**: Added Azure Storage configuration
- **v1.1.0**: Enhanced Entra ID authentication options
- **v1.1.0**: Improved Teams webhook validation
- **v1.1.0**: Added file cleanup automation

---

*This guide covers the Intuneomator settings interface as of version 1.1.0. For the latest updates and additional documentation, visit the [Intuneomator GitHub repository](https://github.com/user/intuneomator).*