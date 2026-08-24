# Installomator Integration

Intuneomator leverages the powerful Installomator project to automate macOS software deployment to Microsoft Intune, providing enterprise-grade application management for over 900 macOS applications.
![Installomator Integration Overview](https://user-images.githubusercontent.com/3985769/203938438-f412c24d-fd5c-458c-a39e-e265dd10ad0b.png)
*How Intuneomator uses Installomator labels for automated Intune deployment*

## What is Installomator?

[Installomator](https://github.com/Installomator/Installomator) is an open-source zsh script project that automates the installation of macOS applications. It provides:

- **900+ Application Labels**: Pre-configured installation scripts for popular macOS software
- **Automatic Version Detection**: Smart version checking using various methods (GitHub API, web scraping, app bundles)
- **Universal Architecture Support**: Handles Intel, Apple Silicon, and Universal binaries automatically
- **Consistent Installation Patterns**: Standardized approach to downloading, verifying, and installing applications

### Key Installomator Resources
- **Main Repository**: [https://github.com/Installomator/Installomator](https://github.com/Installomator/Installomator)
- **Labels Directory**: [fragments/labels](https://github.com/Installomator/Installomator/tree/main/fragments/labels)
- **Documentation Wiki**: [Installomator Wiki](https://github.com/Installomator/Installomator/wiki)
- **Label List**: [Available Labels](https://github.com/Installomator/Installomator/blob/main/LABELS.md)

![Installomator Project](images/installomator-project.png)
*The Installomator GitHub repository with 900+ application labels*

## How Intuneomator Uses Installomator

Intuneomator transforms Installomator's local installation capabilities into an enterprise-scale Intune deployment system.

### Integration Workflow

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Installomator │    │   Intuneomator   │    │  Microsoft      │
│     Labels      │───►│   Processing     │───►│     Intune      │
│   (900+ apps)   │    │    Engine        │    │  (Enterprise)   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

*End-to-end workflow from Installomator labels to Intune deployment*

### 1. Intuneomator Label Acquisition and Management

**Automatic Label Updates**
- Downloads latest labels from the **main branch** [Installomator GitHub repository](https://github.com/Installomator/Installomator)
- Monitors `VERSIONDATE` in main Installomator.sh for updates
- Extracts labels from `fragments/labels` directory
- Supports both official and custom label variants

**Version Tracking**
- Compares local vs. remote Installomator versions
- Automatic updating of existing managed applications when labels change
- Preserves custom label through separate for you own local custom labels

![Label Management](images/label-management.png)
*Installomator label synchronization and version management*

### 2. Metadata Extraction

**Label Processing Engine**
- Intuneomator resolves variables in the Installomator label file
- Extracts critical application metadata:
  - Application name and description
  - Current version information
  - Download URLs and checksums
  - Architecture requirements (Intel/ARM64/Universal)
  - Installation requirements and dependencies

**Smart Architecture Detection**
- Automatically detects application architecture support
- Handles Universal binaries with platform-specific processing
- Optimizes package size based on deployment target architecture

![Metadata Extraction](images/metadata-extraction.png)
*Converting Installomator labels into structured application metadata*

### 3. Application Processing Pipeline

**Download Automation**
- Uses Installomator-provided download URLs
- Verifies checksums and digital signatures
- Handles various download formats (DMG, PKG, ZIP, etc.)
- Supports complex download scenarios (GitHub releases, direct downloads, web parsing)

**Package Creation**
- **DMG Applications**: Repackages .app bundles into deployment-ready DMGs or PKGs
- **PKG Installers**: Validates and processes existing installer packages  
- **CLI Installers**: For labels that install via a `CLIInstaller` command and `CLIArguments` instead of a DMG or PKG, Intuneomator can wrap the install into a custom PKG — see [CLI App Installation](App-Edit-Interface.md#-cli-app-installation)
- **LOB Applications**: Creates Line-of-Business packages for Intune deployment
- **Universal Binaries**: Splits or optimizes based on target architecture

![Processing Pipeline](images/processing-pipeline.png)
*Application download, processing, and packaging workflow*

### 4. Intune Integration

**Microsoft Graph API Deployment**
- Uploads processed applications to Microsoft Intune
- Creates application metadata in Intune tenant
- Configures installation and detection rules
- Manages group assignments and deployment policies

**Enterprise Management Features**
- Version tracking and update notifications
- Automated cleanup of older application versions
- Teams webhook notifications for deployment status
- Comprehensive logging and audit trails

![Intune Deployment](images/intune-deployment.png)
*Final deployment to Microsoft Intune with enterprise management features*

## Label Structure and Processing

### Installomator Label Format

Each Installomator label is a zsh script containing standardized variables:

```bash
# Application metadata
applabel)
    name="Application Name"
    type="dmg"  # or pkg, zip, etc.
    downloadURL="https://download.url"
    appNewVersion="1.0.0"
    versionKey="CFBundleShortVersionString"
    expectedTeamID="ABCDEFG123"

```

### Intuneomator Processing

**Metadata Extraction**
- Intuneomator parses label variables and extracts the necessary info
- Creates structured property lists (.plist) with application data
- Validates required fields for Intune compatibility
- Handles special cases and custom processing requirements

**Architecture Handling**
- Detects Universal binary support in labels
- Processes architecture-specific download URLs
- Optimizes package creation for target deployment platforms
- Maintains compatibility with both Intel and Apple Silicon Macs

![Label Processing](images/label-processing.png)
*How Installomator labels are processed into Intune-ready applications*

## Benefits of the Integration

### For IT Administrators

**Extensive Application Catalog**
- Access to 900+ pre-configured macOS applications
- Regular updates as Installomator community adds new applications
- No need to manually configure download URLs or version detection

**Automated Maintenance**
- Applications automatically update when new versions are released
- Consistent packaging and deployment across all managed applications
- Reduced manual effort for application lifecycle management

**Enterprise Security**
- Leverages Installomator's team ID verification
- Maintains digital signature validation
- Provides audit trails for all application deployments

*Benefits for IT administrators using the integrated solution*

### For Organizations

**Standardized Deployment**
- Consistent application packaging across entire macOS fleet
- Centralized management through Microsoft Intune
- Automated compliance and version tracking

**Scalable Architecture**
- Handles small deployments to enterprise-scale implementations
- Supports multiple architecture targets (Intel/ARM64)
- Integrates with existing Microsoft 365 and Intune infrastructure

**Cost Efficiency**
- Reduces manual packaging and deployment effort
- Leverages open-source Installomator project
- Minimizes ongoing maintenance overhead

## Getting Started

### Prerequisites
1. **Microsoft Intune License**: Enterprise Mobility + Security or Microsoft 365 subscription
2. **Entra ID Application**: Registered app with DeviceManagementApps.ReadWrite.All permissions
3. **macOS Environment**: Intel or Apple Silicon Mac for running Intuneomator

### Quick Start
1. **Install Intuneomator**: Download and install the latest release
2. **Configure Authentication**: Set up Entra ID credentials in Settings
3. **Download Labels**: Let Intuneomator fetch the latest Installomator labels
4. **Select Applications**: Choose applications from the 900+ available labels
5. **Deploy to Intune**: Process and upload selected applications to your Intune tenant

![Getting Started](images/getting-started.png)
*Quick start workflow for new users*

## Advanced Features

### Custom Labels
- Support for organization-specific application labels
- Override official labels with custom variants
- Maintain custom modifications through label updates

### Scheduled Automation
- Automatic label updates on configurable schedules
- Unattended application processing and deployment
- Integration with macOS Launch Daemons for system-level automation

### Monitoring and Notifications
- Microsoft Teams webhook integration
- CVE monitoring and security notifications
- Detailed logging and audit capabilities

## Contributing to Installomator

The strength of this integration comes from the vibrant Installomator community. Consider [contributing](https://github.com/Installomator/Installomator/wiki/Contributing-to-Installomator):

- **New Application Labels**: Submit labels for applications not yet supported
- **Label Improvements**: Enhance existing labels with better version detection
- **Bug Reports**: Help improve label reliability and compatibility
- **Documentation**: Contribute to project documentation and examples

**Contribution Resources:**
- [Installomator Contributing Guidelines](https://github.com/Installomator/Installomator/wiki/Contributing-to-Installomator)
- [Installomator Label Variable Reference](https://github.com/Installomator/Installomator/wiki/Configuration-and-Variables)
- [Issue Tracker](https://github.com/Installomator/Installomator/issues)
- [Community Discussions](https://github.com/Installomator/Installomator/discussions)

![Community](images/community-contribution.png)
*How to contribute to the Installomator project*

---

*The integration of Installomator and Intuneomator represents a powerful combination of community-driven application management and enterprise-grade deployment capabilities, bringing the best of both worlds to macOS administration.*