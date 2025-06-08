# Initial Setup

This guide walks you through the complete initial setup of Intuneomator, from installation to your first working automation. Follow these steps to get up and running quickly.

![Initial Setup Overview](images/initial-setup-overview.png)
*Overview of the complete setup process*

## 📋 Prerequisites

### System Requirements
- **macOS**: 14.6 (Sonoma) or later
- **Arm64**: Apple Silicon M1 or greater
- **Xcode**: 16.2+ (for development/building)
- **Memory**: 8GB RAM minimum, 16GB recommended
- **Storage**: 5GB free space for app and automation data.
	- Each app you automate requires storage space
- **Network**: Reliable internet connection for Intune API calls

### Microsoft Requirements
- **Microsoft Intune**: Active subscription
- **Azure Active Directory**: Premium P1 or P2
- **Administrative Access**: To setup an Enterprise App registration:
	- Global Administrator or Cloud Application Administrator
	- Application delegation required for Intuneomator to provide
	  continuous automation of application deployments
- **App Registration**: Azure AD app registration for API access

### Installomator
- **Automatically Downloaded**: [Latest Installomator release](https://github.com/Installomator/Installomator)
- **Installation**: Placed in `/Library/Application Support/Intuneomator/Installomator/Labels`

## 🚀 Installation

### Download and Install
1. **Download Latest Release**
   - Visit the [Releases page](https://github.com/yourusername/Intuneomator/releases)
   - Download the latest `.pkg` file
   - Verify the digital signature (Developer Team ID: G4MQ57TVLE)

2. **Install Application**
   ```bash
   # Install the PKG
   sudo installer -pkg Intuneomator-v1.0.0.pkg -target / 
   ```

3. **First Launch**
   - Open Intuneomator from Applications folder
   - Allow security permissions if prompted

### Security Permissions

**Required Permissions:**
- **Network**: Connect to Intune services
- **Files and Folders**: Access to automation directories

## 🔐 Authentication Setup

### Azure AD App Registration
Create an app registration in Azure AD for API access:

![Azure App Registration](images/azure-app-registration.png)

1. **Create App Registration**
   - Navigate to Azure Portal → Azure Active Directory → App registrations
   - Click "New registration"
   - Name: "Intuneomator API Access" (or similar)
   - Supported account types: "Accounts in this organizational directory only"
   - Redirect URI: Leave blank. Not necessary.
   - Click 'Register' to create the registration

2. **Configure API Permissions**
   - Click 'API permissions' in the lefthand navigation
   - Click "+ Add a permission" in the center panel
   - Click "Microsoft Graph"
   - Click "Application permissions"
   - Search for and add the following permissions:
   ```
   Microsoft Graph Application Permissions:
   ├── DeviceManagementApps.ReadWrite.All
   ├── DeviceManagementConfiguration.ReadWrite.All
   ├── DeviceManagementManagedDevices.Read.All
   └── Group.Read.All
   ```

3. **Grant Admin Consent**
   - Click "Grant admin consent for [Your Organization]"
   - Confirm all permissions are granted with green checkmarks

![API Permissions](images/api-permissions.png)

### Authentication Methods

Choose one of two authentication methods:

#### Option 1: Certificate-Based Authentication (Recommended)
![Certificate Auth Setup](images/certificate-auth-setup.png)

**Benefits:**
- Enhanced security
- No password rotation required
- Better audit trail
- Compliance-friendly

**Setup Steps:**
1. **Generate Certificate**
   - Use Intuneomator's built-in certificate generator
   - Or create with `openssl` or Keychain Access
   - Export as .p12 file with password

2. **Upload to Azure AD**
   - In app registration → Certificates & secrets
   - Upload the .cer (public key) portion
   - Note the thumbprint for Intuneomator configuration

3. **Configure Intuneomator**
   - Open Settings → Entra ID
   - Select "Certificate-based authentication"
   - Import the .p12 file
   - Enter certificate p12/pfx file password

#### Option 2: Client Secret Authentication
![Client Secret Auth](images/client-secret-auth.png)

**Setup Steps:**
1. **Create Client Secret**
   - In app registration → Certificates & secrets
   - Click "New client secret"
   - Set expiration (maximum 24 months)
   - Copy the secret value immediately

2. **Configure Intuneomator**
   - Open Settings → Entra ID
   - Select "Client secret authentication"
   - Enter Tenant ID, Client ID, and Client Secret
   - Optionally enter the expiration date of the Client Secret to be notified.

![Authentication Configuration](images/authentication-config.png)

## ⚙️ Configuration

### Basic Settings
Configure essential settings before creating automations:

![Basic Settings](images/basic-settings.png)

**Open Settings** (`⌘+,`)

1. **Application Tab**:
   - **Intune Versions**: Software versions to cache locally and in Intune
   - **Log Maintenance**: Automatic cleanup of log files based on age and/or size
   - **Updates**: Choose to automatically update Intuneomator or receive notifications only

2. **Notifications Tab**:
   - **Enable Teams Notifications**: Choose if you want to receive notifications of events
   - **Teams Webhook**: Optional Teams integration URL
   - **Notifications Style**: Notify once per run, or once for each item updated.
   - **Update Notifications**: Enable to receive notifications regarding Intuneomator updates
   - **Label Notifications**: Enable receive notifications regarding Installomator label updates
   - **Cleanup Notifications**: Enable receive notifications regarding maintenance tasks

1. **Entra ID Tab**:
   - **Entra ID Tenant ID**: The GUID of your Microsoft Tenant
   - **Entra App/Client ID**: Enter the ID of the App Registration you create for Intuneomator
   - **Authentication Method**: Choose between Certificate or Client Secret

### Directory Structure
Intuneomator creates the following directory structure:

```
/Library/Application Support/Intuneomator/
├── Cache/                      # Temp downloads and recent cached versions
│   └── labelname/              # Each label gets its own folder
│       └── 1.0/                # Version folder
│           └── App.dmg/pkg     # Version installation file
│
├── Installomator/              # Installomator Labels
│   ├── Custom/                 # Custom local labels
│   └── Labels/                 # Synced with the main branch GitHub repo
│
├── IntuneomatorService         # Intuneomator Service
├── IntuneomatorService.plist   # Configuration file for Intuneomator Service
├── IntuneomatorUpdater         # Update service for Intuneomator Service
│
└── ManagedTitles/              # Individual app automations
│   └── labelname_GUID/         # Each automation gets its own directory
│       ├── labelname.plist     # App configuration
│       ├── labelname.png       # App icon
│       ├── labelname.sh        # Installomator label for this automation
│       ├── assignments.json    # Deployment Entra ID group assignments
│       ├── metadata.json       # Deployment Intune metadata
│       ├── preinstall.sh       # Preinstall for PKG type deployments
│       └── postinstall.sh      # Postinstall for PKG type deployments
│
└── Stats/                      # Ongoing Download and Upload Stats
    └── Intuneomator_*.txt      # Download and Upload txt files
```

## 🧪 Test Connection

### Verify Authentication
Test your authentication setup:

![Test Connection](images/test-connection.png)

1. **Open Settings → Authentication**
2. **Click "Test Connection"**
3. **Verify Results**:
   - ✅ Authentication successful
   - ✅ API permissions validated
   - ✅ Tenant information retrieved

### Validate Permissions
Confirm all required permissions are working:
![Validate Permissions](images/validate-permissions.png)

**Permission Tests:**
- **Graph API Access**: Can connect to Microsoft Graph
- **Intune Apps**: Can read/write Intune applications
- **Device Management**: Can access device information
- **Groups**: Can read Azure AD groups
- **Users**: Can read user information

## 📱 First Automation

### Choose Your First App
Start with a simple, well-tested application:
![First App Selection](images/first-app-selection.png)
**Recommended Starter Apps:**
- **Google Chrome** (`googlechromepkg`): Widely used, reliable
- **Mozilla Firefox** (`firefoxpkg`): Good for testing
- **VLC Media Player** (`vlc`): Simple installation
- **Microsoft Teams** (`microsoftteamsnew`): Business-relevant

### Create the Automation
1. **Click the + Button** in the main window
2. **Select a Label**: Choose from 700+ available Installomator labels
![Label Selection](images/label-selection.png)

3. **Configure Basic Settings**:
   - **App Name**: Display name in Intune
   - **Description**: Brief app description
   - **Deployment Type**: Start with something simple
   - **Assignment**: Begin with "Available" assignment

![Basic Configuration](images/basic-configuration.png)

4. **Save and Validate**:
   - Items marked with `*` are mandatory for Intune apps.
   - Assignments are also required for the automation to considered ready.
   - Click "Save" to create the automation
   - Check for green validation checkmark in main window
   - Fix any validation errors shown

### Test the Automation
Run your first automation to verify everything works:
![Test Automation](images/test-automation.png)

1. **Right-click** the app in the main window
2. **Select** "Start on-demand automation run"
3. **Monitor Progress**:
   - Watch status messages at bottom of window to see it start
   - Verify successful upload to Intune

4. **Verify in Intune**:
   - Open Microsoft Intune Manager admin center
   - Navigate to Apps → macOS
   - Confirm your app appears in the list

![Intune Verification](images/intune-verification.png)

## 🔧 Advanced Setup

### Teams Integration
Configure Microsoft Teams notifications for automation updates:

![Teams Integration](images/teams-integration.png)

1. **Create Teams Webhook**:
   - In Teams channel → Workflows → Post to a channel when a webhook request is received
   - Copy the webhook URL

2. **Configure Intuneomator**:
   - Settings → Notifications → Teams Webhook URL
   - Test notification to verify connectivity

### Automation Scheduling
Set up automated execution for regular updates:

![Automation Scheduling](images/automation-scheduling.png)

1. **Open Schedule Editor** (Intuneomator menu, or click the button on the main window)
2. **Configure Schedule**:
   - **Frequency**: Daily, Weekly, or Monthly
   - **Time**: Off-hours recommended (e.g., 2:00 AM)
   - **Days**: Weekdays for business apps
   - **Enabled**: Check to activate scheduling

3. **Launch Daemon Setup**:
   Intuneomator uses macOS Launch Daemons for scheduling:
   ```bash
   # Verify launch daemon is loaded
   sudo launchctl list | grep com.gilburns.intuneomator
   
   # Manual load if needed
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.gilburns.intuneomator.service.plist
   ```

## 🚨 Troubleshooting Setup

### Common Issues

#### Authentication Failures
![Auth Troubleshooting](images/auth-troubleshooting.png)
**Symptoms**: "Authentication failed" errors
**Solutions**:
- Verify tenant ID, client ID, and secret/certificate
- Check API permissions are granted and consented
- Ensure certificate or secret hasn't expired
- Validate network connectivity to Azure

#### Permission Denied Errors
**Symptoms**: "Insufficient privileges" messages
**Solutions**:
- Check directory permissions in `/Library/Application Support/Intuneomator`

#### Network Connectivity Issues
**Symptoms**: Timeouts or connection refused errors
**Solutions**:
- Verify internet connectivity
- Check firewall settings (allow outbound HTTPS)
- Test DNS resolution for `graph.microsoft.com`
- Validate proxy settings if applicable

### Diagnostic Tools

Statistics sheet:
![Diagnostic Tools](images/diagnostic-tools.png)

**Built-in Diagnostics**:
- **Settings → Test Connection**: Verify authentication
- **Main Window → Help → Intuneomator Folders → Open Daemon Log Folder**: View detailed logs
- **Statistics Sheet**: Monitor disk usage and other metrics

**Command Line Diagnostics**:
```bash
# Check service status
sudo launchctl list | grep intuneomator

# View recent logs
tail -f "/Library/Logs/Intuneomator/automation.log"

# Test Installomator directly
/usr/local/Installomator/Installomator.sh googlechrome
```

## ✅ Setup Verification Checklist

Before proceeding to regular use, verify:

- [ ] **Authentication**: Test connection succeeds
- [ ] **Permissions**: All required macOS permissions granted
- [ ] **Installomator**: Should be installed automatically
- [ ] **First App**: Successfully created and uploaded test automation
- [ ] **Intune Verification**: App appears in Intune portal
- [ ] **Logging**: Logs are being written correctly
- [ ] **Scheduling**: Launch daemon loaded (if using scheduling)
- [ ] **Notifications**: Teams/email notifications working (if configured)

## 🔗 Next Steps

Once setup is complete:

1. **[Creating Your First Automation](Creating-Your-First-Automation.md)** - Detailed automation creation guide
2. **[Main Window](Main-Window.md)** - Learn the primary interface
3. **[App Edit Interface](App-Edit-Interface.md)** - Advanced app configuration
4. **[Settings & Configuration](Settings-Configuration.md)** - Additional configuration options

---

*Need help? Check [Common Issues](Common-Issues.md) or review the [troubleshooting section](#-troubleshooting-setup) above.*