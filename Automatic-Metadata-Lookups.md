# Automatic Metadata Lookups in Intuneomator

Intuneomator leverages an open-source metadata repository to automatically enrich application information during the deployment process. This automation significantly reduces manual data entry and ensures consistent, high-quality application metadata in Microsoft Intune.

## Overview

![Metadata Workflow Overview](images/metadata-workflow-overview.png)
*The automatic metadata lookup process enhances application data with rich information*

The metadata lookup system automatically retrieves and applies:
- **Application Icons** - High-resolution PNG icons
- **Bundle Identifiers** - Accurate CFBundleIdentifier values
- **Descriptions** - Professional application descriptions
- **Publisher Information** - Developer/company details
- **etc**...
## Metadata Repository

The metadata is maintained as a companion project to [Installomator](https://github.com/Installomator/Installomator), providing standardized application information that can be utilized by any automation tool or deployment system.

### Repository Structure

```
Installomator-Metadata/
├── Metadata/
│   ├── labelname1.plist
│   ├── labelname2.plist
│   └── ...
├── Icons/
│   ├── labelname1.png
│   ├── labelname2.png
│   └── ...
└── README.md
```

## Metadata Schema

Each application label has a corresponding `plist` metadata file with the following structure:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>AppID</key>
	<string>com.google.Chrome</string>
	<key>AppName</key>
	<string>Google Chrome</string>
	<key>Description</key>
	<string>Google Chrome is a cross-platform web browser developed by Google. It was first released in 2008 for Microsoft Windows, and was later ported to Linux, macOS, iOS, and Android. The browser is also the main component of Chrome OS, where it serves as the platform for web apps.</string>
	<key>Documentation</key>
	<string>https://support.google.com/chrome</string>
	<key>Homepage</key>
	<string>https://www.google.com/chrome/</string>
	<key>Keywords</key>
	<string>Browser,Chrome,Google Chrome,Web Browser</string>
	<key>PackageID</key>
	<string></string>
	<key>Privacy</key>
	<string>https://www.google.com/chrome/privacy/</string>
	<key>Publisher</key>
	<string>Google LLC</string>
</dict>
</plist>
```

## Automatic Lookup Process

![Metadata Lookup Flow](images/metadata-lookup-flow.png)
*Step-by-step process of automatic metadata enrichment*

### 1. Label Processing
When processing an Installomator label, the system:
- Uses the Installomator label name
- Checks for corresponding metadata in the repository
- Downloads the latest metadata if available

### 2. Icon Resolution
The system automatically selects the available icon to match the label:
- Prefers 512x512 resolution for optimal quality
- Validates icon format and dimensions

![Icon Resolution Process](images/icon-resolution.png)
*Automatic icon selection based on available file*

### 3. Metadata Merging
Retrieved metadata is intelligently merged with Installomator data:
- **Bundle ID**: Uses metadata value if Installomator doesn't provide one
- **Description**: Replaces generic descriptions with professional ones
- **Publisher**: Enhances or corrects publisher information

### 4. Quality Validation
Before applying metadata, the system validates:
- Icon file integrity and format
- Bundle ID format compliance
- Description length and content
- URL validity for information links

## Benefits for Deployment

![Before and After Comparison](images/before-after-metadata.gif)
*Comparison showing applications before and after metadata enrichment*

### Manual Process (Before)
- Generic or missing application icons
- Incomplete application descriptions
- Inconsistent publisher information
- Manual data entry required for each app

### Automated Process (After)
- Professional, high-resolution icons
- Comprehensive application descriptions
- Accurate publisher and category information
- Zero manual intervention required

## Contributing to the Metadata Repository

The metadata repository is community-driven and welcomes contributions:

### Repository Location
**[Installomator-Metadata](https://github.com/gilburns/Installomator-Metadata)**

### How to Contribute

1. **Fork the Repository**
   ```bash
   git clone https://github.com/gilburns/Installomator-Metadata.git
   ```

2. **Add Metadata for Applications**
   - Create a new plist file matching the new label name or modify the plist for an existing
   - Follow the established schema
   - Include high-quality application icons

3. **Submit Pull Requests**
   - Ensure metadata accuracy
   - Verify icon quality
   - Include source attribution where required

### Contribution Guidelines

- **Icon Requirements**: PNG format, multiple resolutions preferred
- **Metadata Accuracy**: Verify all information against official sources
- **Licensing**: Ensure icons are properly licensed for redistribution
- **Completeness**: Include all available metadata fields

## Integration for Other Projects

The metadata repository is designed to be project-agnostic and can enhance any application deployment system:

### Direct Repository Access
```bash
# Clone the metadata repository
git clone https://github.com/gilburns/Installomator-Metadata.git

# Access metadata files
cat Metadata/googlechrome.plist

# Use icons in your deployment system
cp Icons/googlechrome.png /path/to/your/project/
```

### API Integration Examples

**Reading Metadata**:
```bash
# Fetch metadata for a specific label
curl -s "https://raw.githubusercontent.com/gilburns/Installomator-Metadata/main/Metadata/googlechrome.plist"
```

**Icon Retrieval**:
```bash
# Download high-resolution icon
curl -s "https://raw.githubusercontent.com/gilburns/Installomator-Metadata/main/Icons/googlechrome.png" -o app-icon.png
```

## Quality Standards

*Metadata quality standards ensure consistent, professional results*

### Icon Standards
- **Resolution**: 512x512 pixels preferred, 256x256 minimum
- **Format**: PNG with transparency support
- **Quality**: Clean, professional appearance

### Metadata Standards
- **Accuracy**: Information verified against official sources
- **Completeness**: All available fields populated
- **Consistency**: Standardized formatting and terminology
- **Currency**: Regular updates to maintain accuracy

## Community Impact

The open-source metadata repository benefits the entire macOS deployment community:

- **Reduced Manual Work**: Eliminates repetitive metadata entry
- **Improved Consistency**: Standardized application information
- **Enhanced User Experience**: Professional appearance in management consoles
- **Community Collaboration**: Shared effort benefits all users

## Getting Started

To leverage automatic metadata lookups in your deployment workflow:

1. **Access the Repository**: Visit [Installomator-Metadata](https://github.com/gilburns/Installomator-Metadata)
2. **Review Available Metadata**: Browse the metadata and icons directories
3. **Implement Integration**: Add metadata lookup to your deployment process
4. **Contribute Back**: Help expand the repository with new applications

![Getting Started Steps](images/pull-request.png)
*Simple steps to start using automatic metadata lookups*

---

**Note**: This metadata repository is a community-driven project designed to enhance any application deployment system. The standardized format and open-source nature ensure broad compatibility and community benefit.