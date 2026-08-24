# Main Window

The main window is the central interface for managing all your app automations. It displays a table of configured apps and provides access to all major functions.

![Main Window Overview](images/initial-setup-overview.png)
*The main Intuneomator window showing the app management table*

## 🗂️ Interface Components

### Table View
The main table displays all configured app automations with the following columns:

| Column           | Description                 | Visual Indicator                                         |
| ---------------- | --------------------------- | -------------------------------------------------------- |
| **Icon**         | App icon from label folder  | ![App icon example](images/column-icon.png)              |
| **Validation**   | Automation readiness status | ![Validation status icons](images/column-validation.png) |
| **Cloud Status** | Upload count to Intune      | ![Cloud status with count](images/column-cloud.png)      |
| **Name**         | Application display name    | `Google Chrome`                                          |
| **Arch**         | Target architecture         | `Universal`, `arm64`, `i386`                             |
| **Delivery**     | Deployment method           | ![Delivery type icons](images/column-delivery.png)       |
| **Label**        | Installomator label name    | `googlechrome`                                           |
| **Source**       | Package source type         | `dmg`, `pkg`, `zip`                                      |
| **Team ID**      | Expected developer ID       | `EQHXZ8M8AV`                                             |

### Status Indicators

#### Validation Column
- ![Ready icon](images/status-ready.png) 
- **Green**: Ready for automation
- ![Not ready icon](images/status-not-ready.png) 
- **Yellow**: Missing required files or configuration
- ![Paused icon](images/status-paused.png)
- **Red**: Automation is paused — the title stays fully configured but won't check for or install new versions until it's resumed. See [App Edit Interface](App-Edit-Interface.md) for how to pause and resume an automation.

#### Detailed Readiness Tooltips
Hover over the Validation icon (or the app's Name or Arch columns) to see a full readiness report instead of just a status label:

- **Ready for Automation**: Confirms every requirement is met
- **Not Ready for Automation**: Lists every specific item that's missing or invalid — e.g. an empty required metadata field, a missing or empty shell script, missing or empty assignments, or a label folder that isn't named `label_GUID` — so you know exactly what to fix without having to open the [App Edit Interface](App-Edit-Interface.md) first
- **Automation Paused**: Reminds you the title is paused; paused status takes precedence over the readiness check

![Validation tooltip detail](images/validation-tooltip-missing-items.png)
*Hovering over a "Not Ready" app shows the specific missing items*

#### Cloud Status Column
- ![Upload count](images/cloud-status-count.png) 
- **Number Badge**: Shows how many times uploaded to Intune
- **Green Cloud**: Successfully uploaded
- **Gray Cloud**: Not yet uploaded

### Toolbar Controls

![Toolbar controls](images/toolbar-controls.png)

| Button   | Function                   | Keyboard Shortcut                   |
| -------- | -------------------------- | ----------------------------------- |
| **+**    | Add new app automation     | `⌘+N`                               |
| **−**    | Remove selected automation | `⌘+Delete`                          |
| **Edit** | Open edit interface        | `⌘+E or double click the table row` |


### Search and Filter

![Search functionality](images/search-filter.png)

- **Search Field**: Type to filter apps by label name
- **Label Count**: Shows "X of Y" visible vs total apps
- **Real-time Filtering**: Results update as you type

## 🖱️ Mouse Interactions

### Single Click
- **Select Row**: Enables edit/remove buttons
- **Column Headers**: Sort by that column (future feature)

### Double Click
- **Edit App**: Opens the [App Edit Interface](App-Edit-Interface.md)

### Right Click
Opens context menu with actions based on app state:

![Context menu](images/context-menu.png)

#### Always Available
- **New Label Item...**: Create new automation
- **Edit [App] Automation Details...**: Open edit interface
- **Delete [App] Automation...**: Remove automation

#### Intune Actions (when ready/uploaded)
- **Update Intune Metadata**: Sync app information
- **Update Intune Pre/Post Scripts**: Upload installation scripts (Only available for PKG type)
- **Update Intune Group Assignments**: Modify targeting
- **Start on-demand automation run**: Execute immediately
- **Delete automation items from Intune**: Remove entirely from Intune tenant

## ⌨️ Keyboard Navigation

### Quick Search
When the table is selected, type any letter to jump to apps starting with that character:
- Accumulates letters for multi-character search
- Clears buffer after 1 second of inactivity
- Case-insensitive matching

### Navigation Keys
- **↑/↓**: Move selection up/down

## 🔄 Status Updates

### Animated Status Messages
Operations show temporary status messages at the bottom:

![Status animation](images/status-animation.gif)
*Animated status updates for user feedback*

### Daemon background status updates:
Temporary messages indicating status of the system daemon:
![Daemon Status](images/daemon-processing.gif)

### Progress Indicators
During data loading:

![Loading state](images/loading-state.png)
- **Spinner**: Shows active loading
- **Status Label**: Describes current operation

## 📂 Menu Bar Actions

### File Menu
- **New Automation** (`⌘+N`): Add new app
- **Settings** (`⌘+,`): Open [Settings & Configuration](Settings-Configuration.md)

### Tools Menu
- **Certificate Generator**: Open [Certificate Management](Certificate-Generation.md)
- **Schedule Editor**: Configure [automation timing](Daemon-Scheduling.md)
- **Statistics**: View [usage analytics](Statistics-Monitoring.md)
- **Discovered Apps**: Browse Intune tenant apps

### Window Menu
- **Open Folders**: Quick access to important directories
  - Temp Folder
  - Intuneomator Folder  
  - Log Directory
  - Custom Labels Folder

## 🎯 Getting Started Workflow

1. **Add Your First App**
   - Click the **+** button
   - Select an Installomator label
   - Configure basic settings

2. **Validate Configuration**
   - Check for green validation checkmark
   - Hover over a yellow icon to see exactly which requirements are missing
   - Fix any missing requirements

3. **Test Automation**
   - Right-click → "Start on-demand automation run"
   - Monitor progress in status messages

4. **Configure Scheduling**
   - Use **Schedule Editor** for automated execution
   - Set up Teams notifications

## 🔗 Related Pages

- [Creating Your First Automation](Creating-Your-First-Automation.md) - Step-by-step setup
- [App Edit Interface](App-Edit-Interface.md) - Detailed configuration
- [Settings & Configuration](Settings-Configuration.md) - Global preferences
- [Common Issues](Common-Issues.md) - Troubleshooting validation problems

---

*Next: Learn how to configure individual apps in the [App Edit Interface](App-Edit-Interface.md)*