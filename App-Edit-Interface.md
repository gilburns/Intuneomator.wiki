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
- **Ignore Version**: If ignored, then any installed version satisfies the detection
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
- **Error Handling**: Errors from the post install script are currently ignored and success is determined by the pkg installation.

### 3. Assignments Tab
![Assignments Tab](images/tab-assignments.png)

**Assign Entra ID groups**  
- **Purpose**: Provide group assignments for the app deployments
- **Include/Exclude**: Support for both including groups or excluding groups
- **Filters**: In addition to include and exclude of groups, the Line of Business (LOB) deployments support the use of filters.


## 💾 Save and Validation

### Validation Checks
Before saving, the interface validates:

![Validation Messages](images/validation-messages.png)

- **Required Fields**: All mandatory information present
- **File Existence**: Required files are available
- **Script Syntax**: Valid script code by length and starting #!

### Save Process
1. **Validate Configuration**: Check all settings
2. **Generate Metadata**: Create deployment files
3. **Notify Main Window**: Update table display

### Error Handling
![Error Handling](images/error-handling.png)

- **Field-Level Errors**: Highlight specific issues
- **Tab Indicators**: Show which tabs have problems
- **Error Messages**: Clear descriptions of issues
- **Suggested Fixes**: Actionable resolution steps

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
- **Certificate Management**: Link to [Certificate Management](Certificate-Management.md)

### Scheduling Integration
- **Automation Timing**: When to run deployments
- **Schedule Configuration**: Link to [Schedule Editor](Schedule-Editor.md)
- **Execution Context**: Automated vs manual runs

## 🔗 Related Pages

- [Script Management](Script-Management.md) - Advanced script configuration
- [Group Assignments](Group-Assignments.md) - User and device targeting
- [Main Window](Main-Window.md) - Return to main interface
- [Common Issues](Common-Issues.md) - Troubleshooting configuration problems

---

*Next: Learn advanced script configuration in [Script Management](Script-Management.md)*