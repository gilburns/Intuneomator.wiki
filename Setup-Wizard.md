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
  - **Print Instructions** - Creates PDF and opens system print dialog
  - **Save Instructions** - Exports instructions as PDF file to user-selected location
  - **Next** button - Always enabled, proceeds to next step
- **Features**:
  - Syntax-highlighted code blocks for PowerShell/CLI commands
  - External links open in system browser automatically
  - Apple system fonts for native macOS appearance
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

  ![Certificate Import Dialog](images/certificate-import-dialog.png)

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

  ![Client Secret Input Dialog](images/client-secret-input-dialog.png)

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
  3. Verifies required permissions (`DeviceManagementApps.ReadWrite.All`)
  4. Displays detailed success/failure feedback
- **Requirements**: Both Tenant ID and Application ID must be provided for validation
- **Navigation**: Can proceed regardless of validation results (validation is optional)
- **Error Handling**: Detailed error messages guide users to correct common issues

![Validation Success Dialog](images/validation-success-dialog.png)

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

## Wizard Completion & Transition

When the user clicks **"Finish"** on the final step:

1. **Settings Finalization**: All wizard configurations are confirmed and saved
2. **First-Run Completion**: Application marks first-run status as complete via XPC service
3. **Main Window Launch**: Primary application window is instantiated and displayed
4. **Wizard Closure**: Setup wizard window closes automatically after 1-second delay
5. **Ready for Use**: User can begin using Intuneomator with configured settings

![Wizard to Main Window Transition](images/wizard-to-main-transition.png)

## Technical Architecture

### Wizard Controller
- **Primary Class**: `WelcomeWizardViewController`
- **Protocol**: All step controllers implement `WizardStepProtocol`
- **Navigation**: Sidebar with visual progress indication and step completion status
- **Validation**: Real-time step completion tracking with dynamic "Next" button state

![Wizard Architecture Diagram](images/wizard-architecture-diagram.png)

### Step Management
- **Factory Pattern**: Each step controller provides static `create()` method for instantiation
- **Protocol Compliance**: Standardized interface for completion status and validation
- **Animation**: Smooth crossfade transitions between wizard steps
- **State Persistence**: Settings saved immediately to XPC service as configured

### Security Integration
- **XPC Communication**: All sensitive operations performed through privileged XPC service
- **Keychain Storage**: Certificates and secrets stored securely in system keychain
- **Validation Testing**: Authentication validated against live Microsoft Graph API
- **Privilege Separation**: GUI application separate from privileged operations

## User Experience Considerations

### Accessibility
- **Keyboard Navigation**: Full keyboard navigation support throughout wizard
- **Screen Reader**: Proper accessibility labels and descriptions
- **Visual Indicators**: Clear progress indication and step completion status

### Error Handling
- **Validation Feedback**: Immediate feedback on configuration errors
- **Recovery Guidance**: Detailed error messages with resolution steps
- **Retry Logic**: Automatic retry prompts for temporary failures

### Professional Appearance
- **Native Design**: Uses standard macOS interface elements and styling
- **Consistent Branding**: Application icon and professional color scheme
- **Documentation Quality**: High-quality formatted instructions with syntax highlighting

The Setup Wizard ensures users can quickly and confidently configure Intuneomator for their Microsoft Entra ID environment while maintaining security best practices and providing comprehensive guidance throughout the process.

---

## Image Placeholders Summary

The following images need to be captured and added to enhance this documentation:

### Overview & Navigation
- `images/setup-wizard-overview.png` - Full wizard window showing all 5 steps in sidebar
- `images/wizard-sidebar-navigation.png` - Close-up of sidebar with step progression
- `images/wizard-to-main-transition.png` - Before/after showing wizard closing and main window opening

### Step Screenshots
- `images/step1-introduction.png` - Introduction step with welcome message and branding
- `images/step2-entra-instructions.png` - Instructions step with web view content
- `images/step3-authentication.png` - Authentication method selection with radio buttons
- `images/step4-entra-settings.png` - Tenant/Application ID fields with validation button
- `images/step5-teams-notifications.png` - Teams notification toggle and webhook URL field

### Dialog & Modal Screenshots
- `images/license-dialog.png` - License sheet modal from Step 1
- `images/instructions-syntax-highlighting.png` - Close-up of syntax-highlighted code in Step 2
- `images/certificate-import-dialog.png` - File picker for P12/PFX certificates
- `images/certificate-passphrase-dialog.png` - Secure password dialog for certificate import
- `images/client-secret-input-dialog.png` - Secure text field for client secret entry
- `images/secret-expiration-dialog.png` - Date picker for secret expiration notification
- `images/validation-success-dialog.png` - Success alert after credential validation
- `images/validation-failure-dialog.png` - Error alert with detailed failure information

### Technical Diagrams
- `images/wizard-architecture-diagram.png` - Flow diagram showing WizardStepProtocol implementation and XPC communication

### Recommended Image Specifications
- **Format**: PNG for screenshots, SVG for diagrams
- **Resolution**: High-DPI (Retina) screenshots at 2x resolution
- **Annotations**: Add callouts, highlights, or arrows where helpful
- **Consistency**: Use consistent window styling and macOS appearance