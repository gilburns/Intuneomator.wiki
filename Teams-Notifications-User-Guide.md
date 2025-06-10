# Teams Notifications User Guide

Intuneomator provides comprehensive Microsoft Teams notifications to keep administrators informed about application deployments, system updates, and maintenance activities. All notifications are sent as rich Adaptive Cards to a configured Teams webhook.

## Notification Types

### Application Deployment Success

When an application is successfully deployed to Microsoft Intune, users receive a detailed success notification.

**What you'll see:**
- Green "SUCCESS" status indicator
- Application icon, name, and version
- File size and deployment timestamp
- Deployment type (LOB, MSI, etc.) and architecture (Universal, ARM64, x86_64)
- Direct link to the app in Intune console

![Application Success Notification](images/teams-notification-success.png)

**Optional Information (when enabled):**
- **Group Assignments**: Shows which groups the app was assigned to and assignment types (Required, Available, Uninstall)
- **Security Vulnerabilities**: Displays CVE count with severity breakdown and links to vulnerability details
- **Release Notes**: Links to vendor release notes when available

### Application Deployment Failure

When an application deployment fails, administrators receive immediate notification with troubleshooting information.

**What you'll see:**
- Red "FAILED" status indicator
- Application details (name, version, size)
- Detailed error message in a highlighted attention box
- Deployment timestamp and configuration details

![Application Failure Notification](images/teams-notification-failure.png)

### Batch Summary

If you are overloaded by multiple notifications for every application that is updated and just want a simple summary, you can choose the option for a single notification per automation run. You'll receive a consolidated summary noting all success or failures.

**What you'll see:**
- Overall success status with completion timestamp
- **Successful Deployments**: List with ✅ checkmarks and clickable Intune console links
- **Failed Deployments**: List with ⚠️ warning icons and error descriptions
- Total count of processed applications

![Batch Deployment Summary](images/teams-notification-batch.png)

### System Service Updates

When the Intuneomator service itself is updated, administrators are notified of the maintenance activity.

**What you'll see:**
- Service update status (success/failure)
- Version comparison (before → after)
- System daemon status for all Intuneomator services
- Any error details if the update encountered issues

![Service Update Notification](images/teams-notification-service-update.png)

### Update Available Alerts

Proactive notifications when new Intuneomator versions are detected but not yet installed.

**What you'll see:**
- Green "UPDATE AVAILABLE" status
- Current version vs. available version comparison
- Automatic detection timestamp

![Update Available Notification](images/teams-notification-update-available.png)

### Installomator Label Updates

When the Installomator label database is updated with new application definitions.

**What you'll see:**
- Update status and version comparison
- Count of updated label files
- List of specific labels that were updated
- Error details if the update process failed

![Label Update Notification](images/teams-notification-label-update.png)

### Certificate Expiration Warnings

Critical alerts when authentication certificates are approaching expiration.

**What you'll see:**
- Red "Expiring" status indicator
- Certificate expiration date and import date
- Certificate thumbprint and DNS names
- Warning about potential service disruption

![Certificate Expiration Warning](images/teams-notification-cert-expiring.png)

### Client Secret Expiration Warnings

Alerts when client secrets used for authentication are approaching expiration.

**What you'll see:**
- Red "Expiring" status indicator
- Secret expiration date and import date
- Warning about authentication impact
- No sensitive secret data is displayed

![Client Secret Expiration Warning](images/teams-notification-secret-expiring.png)

## Security Information Features

### CVE Vulnerability Reporting

When enabled (`TeamsNotificationsForCVEs = true`), success notifications include security vulnerability information:

- **Vulnerability Count**: Total number of known CVEs for the application
- **Severity Breakdown**: Color-coded indicators (🔴 Critical/High, 🟡 Medium, 🔵 Low)
- **CVE Links**: Direct links to National Vulnerability Database entries
- **Descriptions**: Truncated vulnerability descriptions with "Read more" links

![CVE Information Example](images/teams-notification-cve-details.png)

### Group Assignment Details

When enabled (`TeamsNotificationsForGroups = true`), deployment notifications show:

- **Assignment Count**: Total number of group assignments
- **Assignment Types**: Organized by Required, Available, and Uninstall
- **Group Information**: Group names, modes, and virtual group indicators
- **Filters**: Any assignment filters applied to groups

![Group Assignment Details](images/teams-notification-group-details.png)

## Configuration Requirements

To receive Teams notifications, ensure the following settings are configured:

1. **Enable Notifications**: `TeamsNotificationsEnabled = true`
2. **Webhook URL**: Configure your Teams channel's incoming webhook URL
3. **Notification Style**: Choose between individual notifications or batch summaries
4. **Optional Features**: Enable CVE reporting and group assignment details as needed

## Visual Design

All notifications feature:
- **Consistent Branding**: Intuneomator logo and professional color scheme
- **Status Indicators**: Color-coded success (green) and failure (red) indicators
- **Rich Formatting**: Structured data presentation with facts, lists, and attention boxes
- **Clickable Links**: Direct navigation to Intune console, CVE databases, and release notes
- **Mobile-Friendly**: Responsive design that works on desktop and mobile Teams clients

## Troubleshooting

If you're not receiving expected notifications:

1. Verify the Teams webhook URL is correctly configured
2. Check that `TeamsNotificationsEnabled` is set to `true`
3. Ensure the Teams channel has the incoming webhook connector configured
4. Check Intuneomator logs for webhook delivery errors
5. Verify network connectivity to Microsoft Teams services

## Best Practices

- **Monitor regularly**: Teams notifications provide real-time insight into your automation
- **Act on failures**: Failure notifications include detailed error information for quick resolution
- **Plan for expirations**: Certificate and secret expiration warnings provide advance notice
- **Use summary mode**: For high-volume environments, batch notifications reduce noise while maintaining visibility

Teams notifications transform Intuneomator from a silent automation tool into a transparent, communicative system that keeps your team informed and enables proactive management of your Intune environment.