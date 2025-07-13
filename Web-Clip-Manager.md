# Web Clip Manager

## Overview

The Web Clip Manager provides a comprehensive interface for creating, managing, and deploying web-based applications (web clips) to macOS devices through Microsoft Intune. Web clips are essentially web bookmarks that appear as app icons on macOS devices, providing quick access to web applications, internal portals, and online resources.

## Accessing Web Clip Manager

To access the Web Clip Manager:

1. Open Intuneomator
2. From the menu bar, select **Window** → **Web Clip Manager...**
3. The Web Clip Manager window will open, displaying all web clips in your Intune tenant
![Web Clip Manager Menu Item](images/web-clip-manager-menu-item.png)
## Web Clip Manager (Main View)

The main Web Clip Manager window displays a comprehensive list of all web clips in your Intune tenant with full management capabilities.
![Web Clip Manager Main Window](images/web-clip-manager-main-window.png)
### Key Features

#### Web Clip List
The main table displays your web clips with the following information:
- **Display Name**: The name that appears to users on their devices
- **URL**: The web address the clip will open
- **Assignment Status**: 
  - ✅ **Assigned**: Web clip is assigned to one or more Entra ID groups
  - ☑️ **Not Assigned**: Web clip exists but is not deployed to any groups

#### Management Actions

**Create New Web Clip**
- Click the **"Add"** button to create a new web clip
- Opens the comprehensive Web Clip Editor for configuration

**Edit Existing Web Clip**
- Double-click any web clip in the list, or
- Select a web clip and click the **"Edit"** button
- Opens the Web Clip Editor pre-populated with existing settings

**Delete Web Clip**
- Select a web clip and click the **"Delete"** button
- Confirmation dialog warns that deletion is permanent
- Removes the web clip from Intune and all assigned devices

**Refresh Data**
- Click the **"Refresh"** button to reload the latest data from Intune
- Automatically refreshes after create, edit, or delete operations
- Uses intelligent polling to wait for changes to appear in Intune

## Web Clip Editor

The Web Clip Editor provides a comprehensive tabbed interface for creating and configuring web clips with all available options.
![Web Clip Editor Main View](images/web-clip-editor-main-view.png)
### Basic Information Tab

**Required Fields**
- **Display Name**: The name users will see on their devices (required)
- **App URL**: The web address to open (required, must start with http:// or https://)

**Optional Fields**
- **Description**: Detailed description of the web clip's purpose
- **Publisher**: Organization or company name
- **Owner**: Primary contact or owner information
- **Developer**: Developer or technical contact
- **Information URL**: Link to more information about the web application
- **Privacy URL**: Link to privacy policy
- **Notes**: Internal notes for administrators

**Display Options**
- ☑️ **Full Screen Mode**: Opens the web application in full screen
- ☑️ **Pre-composed Icon**: Uses the provided icon without system effects
- ☑️ **Feature in Company Portal**: Makes the web clip prominent in Company Portal

**System Information** (Read-only for existing web clips)
- **Web Clip ID**: Unique identifier in Intune
- **Creation Date**: When the web clip was first created
- **Last Modified**: Most recent modification timestamp

### Icon Management

**Custom Icon Upload**
- Click **"Choose Icon"** to select a custom icon
- Supported formats: PNG, JPEG, TIFF, BMP, GIF
- Automatic resizing to 512x512 pixels for optimal display
- Preview shows how the icon will appear to users

**Default Icon**
- If no custom icon is provided, uses the default web browser icon
- Automatically applied when creating new web clips
![Web Clip Editor Icon Select](images/web-clip-editor-icon-select.png)
### Categories PopOver

**Category Selection**
- Click **"Categories"** button to open the category popover interface
- Multi-select interface with checkboxes for all available mobile app categories
- Categories help organize apps in Company Portal and improve discoverability

**Category Display**
- Shows selected category count (e.g., "3 categories selected")
- If only one category is selected, displays the category name
- Categories are loaded from your Intune tenant's mobile app categories

![Web Clip Editor Categories](images/web-clip-editor-categories-popover.png)

### Assignments Tab

**Group Assignment Management**
- Assign web clips to specific Azure AD groups
- Choose assignment types:
  - **Required**: Automatically installs on assigned devices
  - **Available**: Appears in Company Portal for user installation
  - **Uninstall**: Removes the web clip from devices

**Assignment Targets**
- Select specific Azure AD groups
- Support for device groups and user groups
- Integration with Intune assignment filters if configured
![Web Clip Editor Group Selection](images/web-clip-editor-groups-view.png)
### Advanced Features

#### Change Tracking
- **Visual Indicators**: Modified fields are highlighted in yellow
- **Real-time Validation**: 
  - URL format checking (must include http:// or https://)
  - Required field validation with error messages
  - Display name uniqueness checking

**Unsaved Changes Detection**
- Tracks modifications across all tabs
- Prompts before closing if unsaved changes exist
- Prevents accidental data loss

#### Intelligent Updates
For existing web clips, the editor uses smart update logic:
- **Partial Updates**: Only sends changed fields to reduce API calls
- **Change Detection**: Compares current values with original data
- **Efficient Processing**: Minimizes network traffic and update time

## Workflow Examples

### Creating a New Web Clip

1. **Access Manager**: Window → Web Clip Manager...
2. **Start Creation**: Click "Add" button
3. **Basic Setup**: 
   - Enter display name (e.g., "Company Intranet")
   - Enter URL (e.g., "https://intranet.company.com")
   - Add description and publisher information
4. **Custom Icon**: Upload company logo or branded icon
5. **Categorize**: Select appropriate categories (e.g., "Business", "Productivity")
6. **Assign**: Choose target Azure AD groups and assignment type
7. **Save**: Click "Save" to create and deploy the web clip

### Updating an Existing Web Clip

1. **Select Web Clip**: Double-click the web clip in the manager
2. **Make Changes**: Modify any fields (changes highlighted in yellow)
3. **Review**: Check all tabs for completeness
4. **Save Updates**: Click "Save" to apply changes
5. **Automatic Refresh**: Manager automatically updates to show changes

### Managing Assignments

1. **Edit Web Clip**: Open the web clip in the editor
2. **Assignments Tab**: Navigate to the assignments configuration
3. **Add/Remove Groups**: Modify group assignments as needed
4. **Assignment Type**: Change between Required, Available, or Uninstall
5. **Apply Changes**: Save to update device deployments

## Best Practices

### Web Clip Design
1. **Clear Naming**: Use descriptive names that users will recognize
2. **Appropriate URLs**: Ensure URLs are mobile-friendly and load quickly
3. **Custom Icons**: Use recognizable icons that represent the service
4. **Full Screen**: Enable full screen mode for app-like experiences

### Deployment Strategy
1. **Pilot Groups**: Test with small groups before broad deployment
2. **Category Organization**: Use categories to help users find relevant web clips
3. **Assignment Types**: Use "Available" for optional resources, "Required" for essential tools
4. **Regular Review**: Periodically audit and remove unused web clips

### Security Considerations
1. **HTTPS Only**: Always use secure HTTPS URLs
2. **Internal Resources**: Ensure internal URLs are accessible from managed devices
3. **Privacy URLs**: Provide privacy policy links for external services
4. **Access Control**: Use appropriate Azure AD group assignments

## Troubleshooting

### Common Issues

**Web Clip Not Appearing on Devices**
- Verify the web clip is assigned to the correct Azure AD groups
- Check that target devices are properly enrolled in Intune
- Confirm assignment type is set correctly (Required vs Available)
- Allow time for deployment (can take up to 8 hours)

**URL Not Loading**
- Verify the URL is accessible from the target network
- Ensure HTTPS is used for secure connections
- Check for any corporate firewall or proxy restrictions
- Test the URL in a browser from a similar network

**Icon Not Displaying**
- Confirm the icon file is in a supported format (PNG, JPEG, TIFF, BMP, GIF)
- Check that the icon file size is reasonable (under 1MB recommended)
- Verify the icon uploaded successfully (preview should show in editor)

**Assignment Changes Not Taking Effect**
- Use the Refresh button to check for updated assignment status
- Allow time for Intune policy synchronization
- Check Azure AD group membership for target users/devices
- Verify assignment filters are not blocking deployment

### Getting Help
If you encounter issues with Web Clip management:
1. Check your Intune permissions for mobile app management
2. Verify Azure AD group access and assignments
3. Review the application logs for detailed error information
4. Test web clip URLs independently before deployment
5. Contact your system administrator for Intune configuration issues

---
Requires Intuneomator 1.0.2.x or later for this feature