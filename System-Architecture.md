# System Architecture

Intuneomator is a macOS application that automates the deployment of applications to Microsoft Intune using a secure multi-process architecture.

## High-Level Architecture

```
┌─────────────────┐    XPC    ┌──────────────────────┐
│   GUI App       │◄─────────►│  Privileged Service  │
│  (SwiftUI)      │           │   (Background)       │
└─────────────────┘           └──────────────────────┘
         │                              │
         │                              │
         ▼                              ▼
┌─────────────────┐           ┌──────────────────────┐
│   Updater       │           │  Launch Daemons     │
│   Component     │           │  (System Tasks)     │
└─────────────────┘           └──────────────────────┘
```

## Core Components

### 1. Main GUI Application (`Intuneomator/`)
- **Technology**: SwiftUI-based macOS application
- **Purpose**: User interface for configuration and monitoring
- **Key Features**:
  - Setup wizard for Microsoft Entra integration
  - Application management interface
  - Real-time status monitoring

### 2. XPC Service (`IntuneomatorService/`)
- **Technology**: Privileged background service
- **Purpose**: Handles system operations requiring elevated privileges
- **Key Operations**:
  - Microsoft Graph API communication
  - Application packaging (DMG/PKG creation)
  - Launch Daemon management
  - Secure credential storage

### 3. Updater Component (`IntuneomatorUpdater/`)
- **Technology**: Separate binary
- **Purpose**: Self-updating mechanism
- **Security**: Isolated from main application for secure updates

## Data Flow

1. **User Interaction** → GUI captures user input and configuration
2. **XPC Communication** → GUI sends requests to privileged service
3. **API Integration** → Service communicates with Microsoft Graph API
4. **Automation** → Service processes Installomator labels and packages applications
5. **Deployment** → Packaged applications uploaded to Microsoft Intune
6. **Notification** → Status updates sent via Teams webhooks (optional)

## Key Integrations

### Microsoft Graph API
- **Authentication**: Certificate-based or client secret
- **Operations**: Upload applications, manage metadata, assign to groups
- **Target**: Microsoft Intune for enterprise app deployment

### Installomator
- **Purpose**: Automated application download and packaging
- **Support**: 900+ applications with standardized labels
- **Formats**: DMG, PKG, and LOB (Line of Business) applications

### Launch Daemons
- **Scheduling**: System-level task automation
- **Tasks**: Periodic label updates, cache cleaning, on-demand processing
- **Management**: Controlled via XPC service for privilege separation

## Security Architecture

- **Privilege Separation**: GUI runs with user privileges, service with elevated privileges
- **XPC Communication**: Secure inter-process communication
- **Credential Storage**: Keychain integration for sensitive data
- **Code Signing**: All components signed for macOS security compliance
- **Hardened Runtime**: Enhanced security features enabled

## File System Layout

```
/Library/Application Support/Intuneomator/
├── Cache/             # Recent versions and temporary downloads
├── Installomator/     # Installomator label files used for automation  
└── ManagedTitles/     # Automation management data
```