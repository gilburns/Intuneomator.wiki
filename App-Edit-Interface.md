# App Edit Interface

The App Edit Interface is a comprehensive tabbed view for configuring every aspect of your app automation. It provides detailed control over deployment settings, metadata, scripts, and group assignments.

![App Edit Interface Overview](images/app-edit-overview.png)
*The tabbed App Edit Interface showing all configuration options*

## 📑 Tab Structure

The interface is organized into several tabs, each handling specific aspects of the automation:

### 1. Edit Tab
![Edit Tab](images/tab-edit.png)

**Basic App Information**
- **App Name**: Display name in Intune
- **Intune Display Name**: Optional override for the name shown in Intune and Company Portal. See [Custom Intune Display Name](#-custom-intune-display-name) below.
- **Description**: Detailed app description
- **Publisher**: Software vendor/developer
- **Information URL**: Link to app documentation
- **Privacy URL**: Link to privacy policy

**Icon Management**
- **Icon Preview**: Shows current app icon
- **Icon Source**: Upload custom
- **Icon Validation**: Ensures proper format and size

**Deployment Type Selection**
- **DMG**: Traditional disk image deployment
- **PKG**: Installer package deployment  
- **LOB**: Line of Business (Company Portal/MDM) deployment
- **CLI Installer PKG**: Wraps a label that installs via a command-line installer into a custom PKG. See [CLI App Installation](#-cli-app-installation) below.

**Architecture Targeting**
- **Universal**: Single binary for all architectures
- **Intel (x86_64)**: Intel-specific deployment
- **ARM64**: Apple Silicon specific
- **Dual Platform**: Separate binaries per architecture

**System Requirements**
- **Minimum OS Version**: Required macOS version
- **Architecture**: Required processor type

**Detection Configuration**
- **Bundle Identifier**: For app bundle detection
- **Ignore Version**: If ignored, any installed version satisfies the detection

**Update Behavior**
- **Single App Policy**: Reuse the same Intune app record across versions instead of creating a new one each time. See [Single App Policy](#-single-app-policy) below.

### 2. Scripts Tab (For PKG type deplyments)
![Scripts Tab](images/tab-scripts.png)

**Pre-Installation Scripts**
- **Purpose**: Environment preparation
- **Execution Context**: System
- **Script Language**: Shell, Python, etc. (You must pre-install the script runtime if not native to macOS)
- **Error Handling**: Stop on failure

**Post-Installation Scripts**  
- **Purpose**: Configuration and cleanup
- **Verification**: Ensure proper installation
- **Logging**: Capture installation results
- **Error Handling**: Errors from the post install script are currently ignored and success is determined by the pkg installation

### 3. Assignments Tab
![Assignments Tab](images/tab-assignments.png)

**Assign Entra ID groups**  
- **Purpose**: Provide group assignments for the app deployments
- **Include/Exclude**: Support for both including groups or excluding groups
- **Filters**: In addition to include and exclude of groups, the Line of Business (LOB) deployments support the use of filters.

## ⏸️ Pausing an Automation

Every automation can be paused directly from the App Edit Interface without removing or reconfiguring it.

![Pause Updates button](images/pause-updates-button.png)
*The Pause/Resume button in the App Edit Interface header*

- **Location**: Top of the App Edit Interface, next to the app name and cloud status icon
- **Green icon**: Automation is active — new versions are detected and processed normally
- **Red icon**: Automation is paused — the title keeps its configuration, but Intuneomator will not check for or install new versions until it's resumed
- **Toggle**: Click the button once to pause, click again to resume
- **Main Window Feedback**: A paused title shows a gray "Automation Paused" status in the [Validation column](Main-Window.md#validation-column) and its tooltip, taking precedence over the normal readiness check

This is useful when you want to temporarily hold a title on its current version — for example, to wait out a known-bad release, coordinate a change window, or investigate a regression — without losing the automation's settings.

## 🏷️ Custom Intune Display Name

By default, the name shown in Intune and Company Portal comes from the Installomator label's `name` variable. The **Intune Display Name** field on the Edit tab lets you override that value.

![Intune Display Name field](images/intune-display-name-field.png)
*Overriding the default label name with a custom Intune display name*

- **Optional**: Leave blank to keep using the label's default name
- **Scope**: Only changes the name shown in Intune/Company Portal — it does not rename the label or the label folder
- **Version Suffix**: The version number is still automatically appended when the app appears in Intune
- **Example**: Label value `Firefox` → override value `Mozilla Firefox`

## 🔁 Single App Policy

Enabling **Single App Policy** changes how Intuneomator handles new versions in Intune: instead of creating a brand-new app record for every release, it updates the same Intune app record in place.

![Single App Policy checkbox](images/single-app-policy-checkbox.png)
*The Single App Policy checkbox on the Edit tab*

- **Default Behavior (off)**: Every new version uploaded creates a new Intune app record; older records are cleaned up according to your "number of apps to keep" preference
- **Single App Policy (on)**: New versions update the existing Intune app record rather than creating another one, matching [Microsoft's current guidance for updating LOB apps in place](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-lob-macos#update-a-line-of-business-app)
- **Enabling with existing versions**: If the title already has more than one app record in Intune when you turn this on, Intuneomator prompts you to consolidate them down to a single record

![Consolidate confirmation dialog](images/single-app-policy-consolidate-dialog.png)
*Two-step confirmation before consolidating duplicate Intune app records*

  - Consolidation keeps only the newest record and **permanently deletes** the older ones
  - You must confirm twice before the deletion happens — this action cannot be undone
- **Turning it off**: No confirmation is required; future versions simply go back to creating a new record per release, up to your configured retention limit
- **Company Portal behavior**: For required LOB assignments, Intune attempts installation at the device's next check-in (retrying every 24 hours on failure). For available apps, users need to choose **Install** or **Reinstall** in Company Portal to pick up the update

## 💻 CLI App Installation

Some vendors don't ship a standard DMG or PKG — instead their Installomator label runs a command-line installer with custom arguments. The **CLI Installer PKG** option lets Intuneomator wrap that installer into a normal PKG that Intune can deploy.

![CLI Installer PKG checkbox](images/cli-installer-pkg-checkbox.png)
*The CLI Installer PKG checkbox, enabled only for compatible labels*

- **Availability**: The checkbox is only enabled when the selected Installomator label defines `CLIInstaller` and `CLIArguments` variables
- **What it does**: Intuneomator builds a custom PKG containing the downloaded app plus a postinstall script that runs the label's CLI installer command and arguments, so the same install method Installomator would use locally is reproduced during Intune deployment
- **When to use it**: Use this for labels where the vendor's own installer app or command-line tool performs the installation instead of a simple drag-and-drop `.app` or a standard `.pkg`

## 💾 Save and Validation

### Validation Checks
Before saving, the interface validates and highlights modified attributes:

![Validation Messages](images/validation-messages.png)

- **Required Fields**: All mandatory information present
- **File Existence**: Required files are available
- **Script Syntax**: Valid script code by length and starting #! and max length

### Save Process
1. **Validate Configuration**: Check all settings
2. **Generate Metadata**: Create deployment files
3. **Notify Main Window**: Update table display

## 🎛️ Interface Controls

### Navigation
- **Tab Selection**: Click tabs to switch fields
- **Keyboard Navigation**: `⌘+1` through `⌘+3` for tabs

### Data Entry
- **Text Fields**: Standard text input
- **Dropdown Menus**: Predefined option selection
- **File Browsers**: Select files and folders
- **Toggle Switches**: Enable/disable features

### Action Buttons
![Action Buttons](images/action-buttons.png)

| Button | Function | Location |
|--------|----------|----------|
| **Save** | Apply changes and close | Bottom right |
| **Cancel** | Discard changes | Bottom right |
| **Reset** | Restore original values | Bottom left |
| **Validate** | Check configuration | Top toolbar |
| **Preview** | Show deployment preview | Top toolbar |

## 🔄 Workflow Integration

### From Main Window
1. **Select App**: Choose app in main table
2. **Double-Click or Edit Button**: Open edit interface
3. **Configure Settings**: Use tabs to modify configuration
4. **Save Changes**: Apply configuration
5. **Return to Main**: Interface closes, table updates

### To Script Management
- **Pre/Post Scripts Tab**: Configure installation scripts
- **Advanced Scripting**: Link to [Script Management](Script-Management.md)
- **Script Testing**: Validate script functionality

### To Group Assignments
- **Deployment Tab**: Basic assignment settings
- **Advanced Targeting**: Link to [Group Assignments](Group-Assignments.md)
- **Assignment Rules**: Complex targeting logic

## 🔗 Related Features

### Certificate Integration
- **Code Signing**: Configure signing certificates
- **Authentication**: Intune service authentication
- **Certificate Management**: Link to [Certificate Management](Certificate-Generation.md)

### Scheduling Integration
- **Automation Timing**: When to run deployments
- **Schedule Configuration**: Link to [Schedule Editor](Daemon-Scheduling.md)
- **Execution Context**: Automated vs manual runs

## 🔗 Related Pages

- [Script Management](Script-Management.md) - Advanced script configuration
- [Group Assignments](Group-Assignments.md) - User and device targeting
- [Main Window](Main-Window.md) - Return to main interface
- [Common Issues](Common-Issues.md) - Troubleshooting configuration problems

---

*Next: Learn advanced script configuration in [Script Management](Script-Management.md)*