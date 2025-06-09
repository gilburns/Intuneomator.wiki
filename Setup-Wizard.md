# Setup Wizard
![Setup Wizard Overview](images/setup-wizard-overview.png)

The Intuneomator Setup Wizard is a guided first-run experience that appears when launching the application for the first time. This wizard walks users through the essential configuration steps required to connect Intuneomator to Microsoft Entra ID (Azure AD) and Intune services.

## When the Setup Wizard Appears

The Setup Wizard is triggered automatically when:
- Launching Intuneomator for the first time after installation
- The application detects that initial configuration has not been completed
- First-run status has not been marked as complete in the application settings

The wizard uses a clean, professional interface with a sidebar navigation showing current progress through the setup steps.

![Wizard Sidebar Navigation](images/wizard-sidebar-navigation.png)

## Wizard Steps Overview

The Setup Wizard consists of **5 main steps** that guide users through the complete configuration process:

1. **Introduction** - Welcome and license information
2. **Entra ID Setup** - App registration instructions
3. **Authentication** - Choose and configure authentication method
4. **Entra ID Settings** - Configure tenant and application IDs
5. **Notification Settings** - Optional Teams webhook configuration

## Step-by-Step Walkthrough

### Step 1: Introduction
**Purpose**: Welcome users and provide access to license information
![Step 1: Introduction Screen](images/step1-introduction.png)

- **Interface**: Simple welcome screen with application branding
- **Actions Available**:
  - **View License** button - Opens the application license in a modal sheet
  - **Next** button - Always enabled, proceeds to next step
- **Requirements**: None - this is an informational step
- **Navigation**: Can proceed immediately as no user input is required
![License Dialog](images/license-dialog.png)

### Step 2: Entra ID Setup Instructions
**Purpose**: Provide detailed documentation for Microsoft Entra ID app registration
![Step 2: Entra ID Setup Instructions](images/step2-entra-instructions.png)

- **Interface**: Web view displaying formatted markdown instructions with syntax highlighting
- **Content**: Renders the bundled `entra-app-setup.md` file with professional styling
- **Actions Available**:
  - **Save Instructions** - Exports instructions as PDF file to user-selected location
  - **Next** button - Always enabled, proceeds to next step
- **Features**:
  - Syntax-highlighted code blocks for CLI commands
  - External links open in system browser automatically
- **Requirements**: None - this is an instructional step
- **Navigation**: Can proceed immediately after reviewing instructions

![Instructions with Syntax Highlighting](images/instructions-syntax-highlighting.png)

### Step 3: Authentication Method Selection
**Purpose**: Choose and configure the authentication method for Microsoft Graph API access
![Step 3: Authentication Method Selection](images/step3-authentication.png)

- **Interface**: Radio button selection with import/configuration buttons
- **Authentication Options**:
  
  #### Certificate-Based Authentication (Recommended)
  - **Selection**: Radio button for certificate method
  - **Actions**:
    - **Import P12 Certificate** - File picker for .p12/.pfx certificate files
    - **Generate Certificate** - Opens certificate generation utility
  - **Process**:
    1. Select P12/PFX certificate file
    2. Enter certificate passphrase in secure dialog
    3. Certificate imported and stored in system keychain
  - **Validation**: Step completed when certificate successfully imported

	**Import Dialog**:
  ![Certificate Import Dialog](images/certificate-import-dialog.png)
	**Passphrase Dialog**:
  ![Certificate Passphrase Dialog](images/certificate-passphrase-dialog.png)

  #### Client Secret Authentication
  - **Selection**: Radio button for secret method  
  - **Actions**:
    - **Configure Secret** - Secure text field for client secret entry
  - **Process**:
    1. Enter client secret in secure dialog
    2. Secret validated for non-empty content
    3. Optional expiration date notification setup
  - **Validation**: Step completed when secret successfully stored

	  **Secret Key Input Dialog**:
  ![Client Secret Input Dialog](images/client-secret-input-dialog.png)
	  **Success with optional notification for expiration**:
  ![Secret Expiration Date Picker](images/secret-expiration-dialog.png)

- **Requirements**: Must configure at least one authentication method
- **Navigation**: "Next" button enabled only when authentication is configured
- **Security**: All credentials stored securely in system keychain via XPC service

### Step 4: Entra ID Settings & Validation
**Purpose**: Configure Microsoft Entra ID identifiers and validate authentication
![Step 4: Entra ID Settings](images/step4-entra-settings.png)

- **Interface**: Text fields for IDs with validation button
- **Configuration Fields**:
  - **Tenant ID** - Microsoft Entra ID tenant identifier (UUID format)
  - **Application ID** - Registered application/client identifier (UUID format)
- **Actions Available**:
  - **Validate Credentials** - Tests authentication against Microsoft Graph API
- **Validation Process**:
  1. Combines authentication method (from Step 3) with IDs (from Step 4)
  2. Attempts Microsoft Graph API authentication
  3. Verifies required permissions
  4. Displays detailed success/failure feedback
- **Requirements**: Both Tenant ID and Application ID must be provided for validation
- **Navigation**: Can proceed regardless of validation results (validation is optional)
- **Error Handling**: Detailed error messages guide users to correct common issues

**Success**:
![Validation Success Dialog](images/validation-success-dialog.png)
**Failure**:
![Validation Failure Dialog](images/validation-failure-dialog.png)

### Step 5: Teams Notification Settings
**Purpose**: Configure optional Microsoft Teams webhook notifications
![Step 5: Teams Notification Settings](images/step5-teams-notifications.png)

- **Interface**: Checkbox toggle with webhook URL field
- **Configuration Options**:
  - **Enable Teams Notifications** - Master toggle for all Teams notifications
  - **Webhook URL** - Microsoft Teams incoming webhook URL
- **Features**:
  - Webhook URL field automatically enabled/disabled based on checkbox state
  - URL validation and trimming for proper formatting
  - Settings persist immediately when changed
- **Requirements**: None - Teams notifications are completely optional
- **Navigation**: "Finish" button always enabled (this is the final step)
- **Additional Notifications**: There are additional notification options that you can configure in the settings after the base configuration is enabled during the setup process

## Wizard Completion & Transition

When the user clicks **"Finish"** on the final step:

1. **Settings Finalization**: All wizard configurations are confirmed and saved
2. **First-Run Completion**: Application marks first-run status as complete via XPC service
3. **Main Window Launch**: Primary application window is instantiated and displayed
4. **Wizard Closure**: Setup wizard window closes automatically after 1-second delay
5. **Ready for Use**: User can begin using Intuneomator with configured settings

![Wizard to Main Window Transition](images/wizard-to-main-transition.png)