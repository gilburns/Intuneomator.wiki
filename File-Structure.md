# File Structure

### Directory Structure
Intuneomator creates the following directory structure:

```
/Library/Application Support/Intuneomator/
├── Cache/                      # Temp downloads and recent cached versions
│   └── labelname/              # Each label gets its own folder
│       └── 1.0/                # Version folder
│           └── App.dmg/pkg     # Version installation file
│
├── Installomator/              # Installomator Labels
│   ├── Custom/                 # Custom local labels
│   └── Labels/                 # Synced with the main branch GitHub repo
│
├── IntuneomatorService         # Intuneomator Service
├── IntuneomatorService.plist   # Configuration file for Intuneomator Service
├── IntuneomatorUpdater         # Update service for Intuneomator Service
│
└── ManagedTitles/              # Individual app automations
│   └── labelname_GUID/         # Each automation gets its own directory
│       ├── labelname.plist     # App configuration
│       ├── labelname.png       # App icon
│       ├── labelname.sh        # Installomator label for this automation
│       ├── assignments.json    # Deployment Entra ID group assignments
│       ├── metadata.json       # Deployment Intune metadata
│       ├── preinstall.sh       # Preinstall for PKG type deployments
│       └── postinstall.sh      # Postinstall for PKG type deployments
│
└── Stats/                      # Ongoing Download and Upload Stats
    └── Intuneomator_*.txt      # Download and Upload txt files
```
