# Intune Application Distribution Targeting for macOS

## Overview

This guide focuses on the strategic targeting of macOS applications within Microsoft Intune, specifically for Line of Business (LOB) applications, PKG, and DMG deployment types. Proper targeting ensures that applications are deployed to the right devices and users while optimizing network resources and user experience.

## Assignment Types in Intune

When targeting macOS applications, you'll work with the following assignment types:

| Assignment Type | Description | Availability by Deployment Type |
|----------------|-------------|--------------------------------|
| **Required** | Applications are automatically installed on targeted devices/users | All deployment types (LOB, PKG, DMG) |
| **Available** | Applications appear in Company Portal for users to install as needed | All deployment types (LOB, PKG, DMG). You can only target groups of Users. Do not target Device groups. |
| **Uninstall** | Removes the application from targeted devices | Available for DMG apps and Managed LOB apps (with "Install as managed" set to "Yes"). Not available for unmanaged PKG apps. |

## Group-Based Targeting

### Microsoft Entra ID Groups

Intune leverages Microsoft Entra ID groups (formerly Azure AD) as the foundation for targeting. These groups can be:

- **Security Groups**: Recommended for application deployment
- **Dynamic Groups**: Automatically update based on properties/attributes
- **Nested Groups**: Groups within groups (use cautiously due to processing overhead)

### Creating Effective Groups for macOS Deployment

```
Microsoft Entra admin center > Identity > Groups > New group
```

**Best Practices for Group Structure:**
- Create dedicated groups for macOS devices
- Use naming conventions that clearly indicate purpose (e.g., `SG-MAC-DEPT-CREATIVE-APPS`)
- Document group purposes and membership criteria

## Filter-Based Targeting

Filters provide granular control when combined with groups, allowing for precise targeting based on device or user properties.

### Creating Filters for macOS

1. Navigate to `Intune > Apps > Filters`
2. Select `Create`
3. Configure:
   - **Name**: Descriptive name for your filter
   - **Platform**: Select "macOS"
   - **Rule**: Define conditions based on device properties

### Key macOS Filter Properties

| Property | Example Values | Notes |
|----------|---------------|-------|
| `osVersion` | `>=13.0.0` | Target specific macOS versions |
| `deviceModel` | `MacBookPro18,1` | Target specific Mac hardware |
| `deviceManufacturer` | `Apple` | Typically static for macOS |
| `managementType` | `MDM` | Ensure proper management |

### Filter Operators

- **Equals**: Exact match
- **Not equals**: Exclude specific values
- **Greater than/Less than**: Version comparison
- **Contains/Not contains**: String pattern matching

**Example Filter:**
```
osVersion >= 12.0 AND deviceModel CONTAINS "MacBookPro"
```

## Include vs. Exclude Targeting

Intune uses a specific evaluation logic for determining application deployment eligibility:

### Include Targeting

- **Primary Method**: Default approach for specifying who should receive applications
- **Logic**: "Deploy to these specific groups/filters"
- **Example**: `SG-MAC-FINANCE` + `Filter: osVersion >= 13.0`

### Exclude Targeting

- **Override Method**: Prevents deployment even if included in another group
- **Logic**: "Deploy to everyone except these specific groups/filters"
- **Priority**: Exclusions always override inclusions
- **Example**: Exclude `SG-MAC-TESTING` group from general deployment

### Targeting Best Practices

```mermaid
graph TD
    A[Start with broad groups] --> B[Refine with filters]
    B --> C[Apply exclusions last]
    C --> D[Test with pilot groups]
```

- **Layer your approach**: Start broad, then refine
- **Test thoroughly**: Deploy to test groups before production
- **Document your strategy**: Keep records of targeting decisions

## macOS-Specific Deployment Considerations

### Line of Business (LOB) Applications

LOB applications in Intune for macOS typically refer to:
- Custom in-house applications
- Commercial applications that install into /Applications

**Targeting Considerations:**
- Often require specific macOS versions
- Consider hardware requirements (CPU architecture, RAM)

**Installation Management Options:**
- Can be deployed as "managed" or "unmanaged"
- Managed LOB apps require:
  - The app distributable contains a single app without nested packages
  - Installs to the /Applications directory
  - "Install as managed" option set to "Yes"
  - Supports macOS 11 and higher
- Managed LOB apps can be removed using the "Uninstall" assignment type
- Removing the MDM profile will automatically remove all managed apps


### PKG Deployments

PKG files are standard macOS installer packages:

**Targeting Considerations:**
- System extension requirements? (Do you need additional MDM configuration applied to support this software?)
- Compatibility with MDM deployment

**Installation Management Options:**
- Unmanaged PKG apps only support "Required" or "Available" deployment (Target 'User' groups for Available.)
- Do not support "Uninstall" assignment type
- Must be manually uninstalled before retiring a device

**Example Group + Filter Configuration:**
- Group: `SG-MAC-DEPT-ENGINEERING`
- Filter: `osVersion >= 13.0 AND managementType EQUALS MDM`

### DMG Deployments

DMG files are disk images that may contain applications:

**Targeting Considerations:**
- Disk space requirements
- Extraction and installation needs
- Non-standard application paths are not supported

**Installation Management Options:**
- Support both "Required", "Available" and "Uninstall" assignment types
- The DMG file must contain one or more files with .app extensions
- Files are installed to the /Applications directory

**Example Exclude Configuration:**
- Include: `SG-ALL-MAC-USERS`
- Exclude: `SG-MAC-LOW-STORAGE` (for large DMG files)

## Advanced Targeting Scenarios

### Combined Group and Filter Strategy

For optimal targeting, combine groups and filters:

1. Create base groups for organizational units (departments, roles)
2. Apply filters for technical requirements
3. Use exclusions for exceptions or testing

**Example:**
- Include: `SG-MAC-MARKETING` + `Filter: osVersion >= 14.0`
- Exclude: `SG-MAC-PILOT-TESTING`

### Phased Rollout Strategy

For critical applications, use multiple assignment groups:

1. **Phase 1**: IT Department (`SG-MAC-IT-DEPT`)
2. **Phase 2**: Early Adopters (`SG-MAC-EARLY-ADOPTERS`)
3. **Phase 3**: Department-specific groups
4. **Phase 4**: All remaining macOS devices

### Uninstall Strategy

When planning application removals:

1. **For Managed LOB Apps**:
   - Ensure "Install as managed" was set to "Yes" during deployment
   - Target specific groups with the "Uninstall" assignment type
   - Requires macOS 11 or higher

2. **For DMG Apps**:
   - Create a dedicated group for devices requiring app removal
   - Assign with the "Uninstall" assignment type
   - Apps are removed from the /Applications directory

3. **For Unmanaged PKG/Apps**:
   - Consider deploying a shell script to handle uninstallation
   - For retirement scenarios, uninstall apps before removing MDM profiles

## Troubleshooting Targeting Issues

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| App not appearing for user | Group membership issue | Check group membership |
| App installing on wrong devices | Filter logic error | Review filter syntax |
| Inconsistent deployment | Group processing delay | Allow for sync time (up to 8 hours) |
| App deployed despite exclusion | Targeting conflict | Check for nested group conflicts |
| Uninstall option unavailable | Deployment type limitation | Verify deployment type support for uninstall (DMG or Managed LOB only) |
| Uninstall not working for LOB app | Not deployed as managed | Ensure "Install as managed" is set to "Yes" for LOB apps |

## References

- [Microsoft Intune Admin Center](https://intune.microsoft.com/)
- [Microsoft Intune Documentation](https://docs.microsoft.com/en-us/mem/intune/)
- [Apple Deployment Reference](https://support.apple.com/guide/deployment/welcome/web)
- [Microsoft Entra ID Groups Documentation](https://docs.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups)

## Additional Resources

- [Intune Filters Overview](https://docs.microsoft.com/en-us/mem/intune/fundamentals/filters)
- [macOS Management with Intune](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/deployment-guide-platform-macos)
- [Troubleshooting App Installation](https://docs.microsoft.com/en-us/mem/intune/apps/troubleshoot-app-install)
- [Intune app installation error reference](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/app-management/app-install-error-codes)
