# Creating Your First Automation

This comprehensive guide walks you through creating your first app automation in Intuneomator, from selecting an app to deploying it successfully in your Intune tenant.

![Creating First Automation](images/creating-first-automation-overview.png)
*Step-by-step process for creating your first automation*

## 🎯 Before You Begin

### Prerequisites Checklist
Ensure you've completed the [Initial Setup](Initial-Setup.md):

- [ ] **Intuneomator Installed**: Application is installed and permissions granted
- [ ] **Authentication Configured**: Azure AD app registration and credentials set up
- [ ] **Connection Tested**: Successfully connected to Microsoft Graph API
- [ ] **Installomator Installed**: This should happen automatically
- [ ] **Installomator**: You are hopefully familiar with the project and a have basic understanding
- [ ] **Intune Access**: Can access Microsoft Endpoint Manager admin center

### Choose Your First App
For your first automation, select an app that is:

![App Selection Criteria](images/app-selection-criteria.png)

**✅ Good First Choices:**
- **Google Chrome** (`googlechromepkg`): Reliable, frequently updated
- **Mozilla Firefox** (`firefoxpkg`): Well-tested Installomator label
- **VLC Media Player** (`vlc`): Simple installation, minimal configuration
- **Microsoft Teams** (`microsoftteamsnew`): Business-relevant, popular choice

**❌ Avoid for First Automation:**
- Apps requiring complex scripts
- Apps with licensing complications
- Beta or development versions

## 🚀 Step-by-Step Creation

### Step 1: Access Label Creation
![Access Label Creation](images/step1-access-creation.png)

1. **Open Intuneomator** main window
2. **Click the + button** in the toolbar, or **Command+N** to open the label choice panel
3. **Label Selection Dialog** appears

### Step 2: Select Installomator Label
![Label Selection](images/step2-label-selection.png)
The label selection dialog shows all available Installomator labels:

**Search and Filter:**
- **Search Box**: Type app name to filter results
- **Custom Labels Only**: If you create any custom labels, check the box to view only those
- **Select a label**: Will preview the Installomator label contents in the right pane.
- **Typing with a label selected**: Will jump alphabetically to the labels that start with those letters.

**Label Information:**
- **Label Name**: Technical identifier (e.g., `googlechromepkg.sh`)
- **Name**: Human-readable name (e.g., "Google Chrome")
- **Type**: Package type (dmg, pkg, zip, tbz, etc.)
- **Other fields**: might not make much sense in this context, but once resolved, things like appNewVersion and downloadURL will become very important.

**Selection Process:**
1. **Search** for "googlechromepkg" (Or some other label you want to automate.)
2. **Select** "Google Chrome" (`googlechromepkg.sh`)
3. **Click "Add Label"** to proceed
4. **Main Window**: You will end up back at the main window. At which point, you could add additional labels to the automation, or open Google Chrome to add the other metadata required for automation. (Deployment Type, Categories, Entra ID Group Assignments, etc…)

### Step 3: Basic Configuration
![Basic Configuration](images/step3-basic-config.png)
**Double click** the row, or click it once, then the **Edit button** to open the Edit pane.

The App Edit Interface opens with the Edit tab active:

**Required Fields:** (Marked with an `*`. Some labels the info might auto-populate)
- **Description**: `Fast, secure web browser by Google`
- **Publisher**: `Google LLC`
- **Minimum OS**: Select the minimum supported OS version
- **Bundle ID**: Used by Intune for installation detection

**Optional Fields:**
- **Categories**: Choose available categories to assign the app
- **Optional Data**: Click the button to add data to the optional fields
	- **Developer**: Additional developer information
	- **Owner**: Owner group or person
	- **Information URL**: `https://www.google.com/chrome/`
	- **Privacy URL**: Privacy policy link
	- **Notes**: Internal notes for your team

**Icon Configuration:**
- **Automatic**: Uses icon from available Installomator label
- **Generic Icon**: If no icon is available, a generic one is supplied.
- **Custom**: Upload your own icon file
- **Preview**: Shows how icon will appear in Intune

**Installomator Label:**
- **Resolved**: The Installomator label that had zsh variables when you selected it, has been fully resolved to current real world values.
- **Download**: You can download the install file to manually inspect it by clicking the download button to the right of the Download URL field. Your default browser will open.
- **Download and Inspect**: You can have Intuneomator download and run a full inspection of the file by clicking this button. (Verify the developer team ID, app bundle id and minimum supported OS, as well as icon extraction.)
	![Deployment Settings](images/download-inspect.png)
### Step 4: Deployment Settings
![Deployment Settings](images/step4-deployment-settings.png)

Select the **Deployment** type:

**Deployment Types:**
If you chose the `googlechromepkg.sh` for your first automation, then you will see the choice of either **PKG** or **LOB** for the types. If you chose something else, you might see **DMG** or **PKG**.

**LOB vs PKG**: Line of Business (LOB) is a PKG delivered and installed by MDM commands. While PKG is also a PKG file, but it is delivered and installed by the Intune Agent. The two delivery options have pluses and minuses. The choice depends on how you need to manage the application lifecycle. So, any installation that starts life as a vendor supplied signed and notarized PKG can be deployed via either of these two options.

**DMG vs PKG**: Software titles that come from the vendor as just a signed application that is wrapped in a DMG, ZIP, TBZ, or some combination of those delivery types can be delivered by Intune as a DMG type. Intuneomator does have the ability to generate an unsigned PKG file for you and then it could be delivered to Macs via PKG type deployment if you want to use the script functionality.

- **DMG**: Traditional disk image, user drags to install
- **PKG**: Installer package, silent installation
- **LOB**: Line of Business app via Company Portal

**Architecture:** (If the item comes as Universal, then that's the only thing you will see.)
- **Universal**: Works on both Intel and Apple Silicon (recommended)
- **Intel**: Intel Macs only
- **ARM64**: Apple Silicon only
- **Architecture Specific**: Applications that come as architecture specific files, will allow you to pick the type that you want to deliver to machines.
- **Universal PKG**: If the item is available as separate app architecture deliveries, then Intuneomator has the ability to wrap both architectures into a custom PKG and then the appropriate one is installed at delivery time.
### Step 5: Assignment Configuration
![Assignment Configuration](images/step5-assignment-config.png)

**Assignment Type (for first automation):**
- **Available**: Users can install from Company Portal ✅ Recommended
- **Required**: Automatically installs for all assigned users or devices
- **Uninstall**: Removes app from assigned users (Supported by DMG and managed LOB deployments only)

**Target Groups:**
1. **Click "Select Groups"**
2. **Choose a small test group** (not "All Users" for first test)
3. **Add your user account** to the test group

![Group Selection](images/group-selection.png)

**Recommended Test Approach:**
- Create a "Pilot Users" group in Azure AD
- Add 2-3 test users including yourself
- Use this group for initial testing

### Step 6: Requirements and Detection
![Requirements Detection](images/step6-requirements-detection.png)

**Requirements:**
Most defaults are fine for first automation:
- **Minimum OS Version**: `13.0` (macOS Ventura)
	- or use the Download and Inspect to find the real version that your selected label supports

**Detection Rules:**
Many labels include automatic detection rules configured for you:
- **Method**: Application bundle detection
- **Bundle ID**: `com.google.Chrome`
- **Version**: Automatic version detection (Based on the current release)
- **Ignore App Version**: You need to intelligently decide this. If Intune will be providing future updates, then you likely want this set to **No**. If you will be using a built in update process for the given label, you likely want to set this to **Yes**.

### Step 7: Save and Validate
![Save and Validate](images/step7-save-validate.png)

1. **Click "Save"** to write the configuration to disk and get it ready for automation
2. **Validation Process** begins automatically:
   - Validates configuration
   - Prepares for deployment

3. **Check Validation Status** in main window:
   - **🟢 Green**: Ready for automation
   - **🟡 Yellow**: Not ready for automation

![Validation Results](images/validation-results.png)

**Common Validation Issues:**
- **Network Error**: Check internet connectivity
- **Missing Configuration**: Review settings in edit interface

## 🧪 Testing Your Automation

### Manual Test Run
![Manual Test Run](images/manual-test-run.png)

Test your automation manually:

1. **Right-click** your app in the main window
2. **Select** "Start on-demand automation run for [App Name]"
3. **Confirm** the action in the dialog
4. **Monitor Progress**:
   - Status messages appear at bottom of window notifying you that it started
   - Check the Intune portal in a few minutes to see the app uploaded and assigned with all the metadata you picked in the Intuneomator GUI

### Confirm the action
![Monitoring Progress](images/confirm-automation-run.png)
**Log Monitoring:**
```bash
# Watch real-time logs
tail -f "/Library/Application Support/Intuneomator/Logs/automation.log"

# View recent application logs
open "/Library/Application Support/Intuneomator/Logs/"
```

### Verify in Intune Portal
![Verify in Intune](images/verify-in-intune.png)

1. **Open** [Microsoft Intune admin center](https://intune.microsoft.com)
2. **Navigate** to Apps → macOS
3. **Search** for your app name
4. **Verify Properties**:
   - Name matches your configuration
   - Publisher information is correct
   - Icon displays properly
   - Assignment shows correct groups

![Intune App Details](images/intune-app-details.png)

**Check Assignment Status:**
1. **Click** on your app in Intune
2. **Select** "Device install status"
3. **Review** deployment status for test devices

## 🎉 First Installation Test

### Company Portal Verification
![Company Portal Test](images/company-portal-test.png)

Test the end-user experience:

1. **Open Company Portal** on a test Mac
2. **Sign in** with test user account
3. **Navigate** to "Available Apps"
4. **Find** your app in the list
5. **Click "Install"** to test installation

**Expected Behavior:**
- App appears in available apps list
- Installation proceeds without errors
- App launches successfully after installation
- Detection rules confirm installation

### Troubleshooting First Installation
![Installation Troubleshooting](images/installation-troubleshooting.png)

**Common Issues:**

| Issue                  | Symptoms                                  | Solution                                                                                                             |
| ---------------------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **App Not Visible**    | App doesn't appear in Company Portal      | Check group assignments, wait for sync. Available assignment requires groups of Users. Do not use groups of devices. |
| **Download Fails**     | Installation starts but fails to download | Check network connectivity, firewall settings                                                                        |
| **Installation Fails** | Download succeeds but installation fails  | Review app requirements, check permissions                                                                           |
| **Detection Fails**    | App installs but shows as "Not Installed" | Verify detection rules, check bundle ID                                                                              |

## 📊 Monitor and Validate Success

### Success Indicators
![Success Indicators](images/success-indicators.png)

**✅ Automation Success:**
- Cloud status shows upload count (1 or higher)
- App appears in Intune portal
- Test installation completes successfully
- Detection rules confirm proper installation

## 🔄 Next Steps

### Expand Your Automation
Once your first automation succeeds:

![Expand Automation](images/expand-automation.png)

1. **Add More Apps**: Create automations for other essential apps
2. **Refine Assignments**: Move from pilot to broader groups
3. **Configure Notifications**: Set up Teams alerts

### Best Practices to Implement
**Gradual Rollout:**
- Start with small pilot groups
- Monitor success rates closely
- Expand gradually to larger populations
- Always have a rollback plan

**Testing Strategy:**
- Test each automation before broad deployment
- Use non-production groups initially
- Validate in multiple environments
- Document issues and solutions

**Monitoring and Maintenance:**
- Review automation status regularly
- Update apps as new versions become available
- Monitor for deprecated Installomator labels
- Keep authentication certificates current

## 🎓 Advanced Features Preview

### Features to Explore Next
![Advanced Features](images/advanced-features-preview.png)
Once comfortable with basic automations:

1. **[Script Management](Script-Management.md)**: Add pre/post installation scripts
2. **[Group Assignments](Group-Assignments.md)**: Advanced targeting strategies
3. **Multi-Architecture**: Deploy different versions for Intel vs Apple Silicon or create a Universal PKG from two separate architecture apps
4. **Custom Labels**: Create your own Installomator labels

### Integration Opportunities
- **Teams Notifications**: Automated deployment reports
- **Custom Scripts**: Advanced configuration and customization for PKG type deployments

## 🔗 Related Resources

### Documentation
- [Main Window](Main-Window.md) - Master the primary interface
- [App Edit Interface](App-Edit-Interface.md) - Advanced configuration options
- [Settings & Configuration](Settings-Configuration.md) - Global application settings
- [Common Issues](Common-Issues.md) - Troubleshooting guide

### External Resources
- [Installomator Documentation](https://github.com/Installomator/Installomator)
- [Microsoft Intune Documentation](https://docs.microsoft.com/en-us/mem/intune/)
- [Microsoft Graph API Reference](https://docs.microsoft.com/en-us/graph/)

## 🎉 Congratulations!

You've successfully created your first Intuneomator automation! 

**What You've Accomplished:**
- ✅ Created a complete app automation
- ✅ Deployed an app to Microsoft Intune
- ✅ Configured group assignments
- ✅ Tested the end-to-end process
- ✅ Verified successful installation

**You're Now Ready To:**
- Create additional app automations
- Explore advanced features and configurations
- Scale your deployment to larger user groups
- Implement automated scheduling and monitoring

---

*Ready for more? Learn about the [Main Window](Main-Window.md) interface or explore [advanced configuration options](App-Edit-Interface.md).*