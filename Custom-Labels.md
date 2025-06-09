# Custom Labels in Intuneomator

Custom Labels provide a powerful way to extend Intuneomator's capabilities beyond the standard 900+ Installomator labels. They allow you to create user-specific installation scripts for applications that aren't covered by the standard Installomator repository, or to override existing Installomator labels with custom behavior.

## What Are Custom Labels?

Custom Labels are user-created or modified Installomator-compatible labels that can take precedence over the standard labels when enabled. They're particularly useful for:

- **Fixing broken labels** that haven't been addressed in the main Installomator repository yet
- **Company-specific installations** that require custom configuration
- **Internal applications** not available in public repositories
- **Modified installation workflows** for standard applications

## File System Organization

### Directory Structure
```
/Library/Application Support/Intuneomator/
├── Installomator/
│   ├── Labels/           # Standard Installomator labels (~991 files)
│   ├── Custom/           # Your custom labels directory
│   └── Version.txt       # Installomator version tracking
│
└── ManagedTitles/        # Active app configurations
    └── labelname_GUID/   # Individual app folders
        ├── labelname.sh  # Active label script (standard or custom)
        ├── .custom       # Marker file indicating custom label usage
        └── ...           # Other app configuration files
```

### Key Locations
- **Standard Labels**: `/Library/Application Support/Intuneomator/Installomator/Labels/`
- **Custom Labels**: `/Library/Application Support/Intuneomator/Installomator/Custom/`
- **Active Automations**: `/Library/Application Support/Intuneomator/ManagedTitles/`

## How Custom Labels Work

### Labels Matching or not Matching Installomator
1. When a custom label has the EXACT same file name as the Installomator equivalent, you can toggle between them in the Edit panel in Intuneomator
![](images/custom-label.gif)

2. Labels that do not match any Installomator labels and only exist as Custom can also be used. You cannot toggle these
![](images/custom-only-label.png)

## Creating Custom Labels

### 1. Label Script Format
Custom labels follow the same format as standard Installomator labels: 
[Installomator Label Reference](https://github.com/Installomator/Installomator/wiki/Label-Variables-Reference):

```bash
#!/bin/zsh

# Label name must match filename (without .sh extension)
labelname)
    name="Application Name"
    type="dmg"  # or "pkg", "zip", "app", etc.
    downloadURL="https://example.com/download/app.dmg"
    appNewVersion="$(curl -fs "https://api.example.com/version")"
    expectedTeamID="TEAM123456"  # Developer Team ID for verification
    versionKey="CFBundleShortVersionString"  # Info.plist key for version
    appName="Application Name.app"  # Expected app name in Applications
    ;;
```

### 2. Required Components
- **Label identifier**: Must match the filename (without .sh)
- **name**: Display name of the application
- **type**: Installation package type (dmg, pkg, zip, app, etc.)
- **downloadURL**: Direct download link or API endpoint
- **expectedTeamID**: Apple Developer Team ID for code signature verification

### 3. Optional Components
- **appNewVersion**: Script to check latest version (HIGHLY RECOMMENDED!!!!)
- **versionKey**: Info.plist key for version comparison
- **appName**: Expected application name in /Applications
- **blockingProcesses**: Processes to quit before installation
- **installationScript**: Custom installation commands

## Managing Custom Labels

### Through the Intuneomator Interface

1. **Adding Custom Labels**:
   - Place your `.sh` script in `/Library/Application Support/Intuneomator/Installomator/Custom/`
   - The label will appear in the Label View with a custom indicator

2. **Toggling Custom Mode**:
   - For labels that match an existing Installomator label, you can toggle it on or off
   - Use the toggle switch in the Tab View to enable custom label mode
   - Visual indicator: Red = custom active, Gray = standard active
   - Labels that don't match existing can be added from the label add panel.

1. **Identifying Custom Labels in the Label Panel**:
   - Icon for "custom" vs "installomator"
	![](images/label-panel-custom-vs-standard.png)

Icon for custom only label
	![](images/label-panel-custom-only-label.png)

### Via Command Line

```bash
# Add a custom label file
sudo cp my-custom-label.sh "/Library/Application Support/Intuneomator/Installomator/Custom/"

# Enable custom mode for a managed title
sudo touch "/Library/Application Support/Intuneomator/ManagedTitles/labelname_GUID/.custom"

# Disable custom mode (revert to standard)
sudo rm "/Library/Application Support/Intuneomator/ManagedTitles/labelname_GUID/.custom"
```

## Use Cases and Examples

### 1. Fixing a Broken Standard Label
If the standard Chrome label is broken, create a custom version:

```bash
# File: /Library/Application Support/Intuneomator/Installomator/Custom/googlechrome.sh
googlechrome)
    name="Google Chrome"
    type="dmg"
    downloadURL="https://dl.google.com/chrome/mac/stable/GGRO/googlechrome.dmg"
    appNewVersion="$(curl -fs "https://someurl.google.com/all.json" | grep -A 4 '"os":"mac"' | grep '"version"' | head -1 | cut -d'"' -f4)"
    expectedTeamID="EQHXZ8M8AV"
    ;;
```

### 2. Company-Specific Application
For internal company software:

```bash
# File: /Library/Application Support/Intuneomator/Installomator/Custom/mycompanyapp.sh
mycompanyapp)
    name="Company Internal Tool"
    type="pkg"
    downloadURL="https://internal.company.com/downloads/tool.pkg"
    appNewVersion="2.1.0"  # Static version for internal apps
    expectedTeamID="ABC123XYZ"
    versionKey="CFBundleVersion"
    ;;
```

### 3. Local Files on the Intuneomator server 
For internal company software:

```bash
# File: /Library/Application Support/Intuneomator/Installomator/Custom/mycompanyvpn.sh
mycompanyvpn)
    name="Company VPN Client"
    type="pkg"
    downloadURL="file:///Users/Shared/Intuneomator/VPN/tool.pkg"
    appNewVersion=$(curl -fsL "file:///Users/Shared/Intuneomator/VPN/version.txt")
    expectedTeamID="ABC123XYZ"
    ;;
```

## Best Practices

### 1. Naming Conventions
- Use lowercase filenames matching standard Installomator conventions
- Avoid spaces and special characters in label names
- label file name and label case should match (labelname.sh and in the file `labelname)` as the first line)
- Use descriptive but concise identifiers
- If you are overriding an existing Installomator label, the file name and case match should be exactly the same as the original label.
- Company specific labels should NOT match any existing Installomator label file name or case.

### 2. Version Management
- Implement reliable version checking when possible
- You can use static versions for internal applications that you will update manually
- Test version comparison logic thoroughly
- All the same rules apply to custom label format as do the public Installomator label files

### 3. Security Considerations
- Always verify `expectedTeamID` for code signature validation. Intuneomator enforces this check
- Use HTTPS URLs for downloads
- Validate downloaded packages before setting up the automations

### 4. Maintenance
- Document custom labels and their purpose
- Regularly review and update custom labels
- Test labels after Intuneomator updates

## Troubleshooting

### Common Issues

1. **Label Not Appearing**: Ensure the `.sh` file has proper permissions and syntax
2. **Custom Mode Not Working**: Check for the `.custom` marker file in the managed title folder
3. **Installation Failures**: Verify download URLs, Team IDs, and package integrity
4. **Version Detection Issues**: Test version checking scripts independently

### Debug Steps

1. Check Intuneomator logs for error messages
2. Manually test label scripts using the Installomator framework
3. Verify file permissions and locations
4. Use the Label Preview feature to inspect script contents

## Integration with Automation

Custom labels integrate seamlessly with Intuneomator's automation features:

- **Scheduled Updates**: Custom labels participate in automated checking and deployment
- **Group Assignments**: Apply to security groups like standard labels
- **Notifications**: Teams webhook notifications include custom label status
- **Bulk Operations**: Process multiple custom labels in batch operations

Custom Labels provide the flexibility to extend Intuneomator's capabilities while maintaining the same robust automation and management features available for standard Installomator labels.