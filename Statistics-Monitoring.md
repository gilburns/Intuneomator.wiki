# Statistics & Monitoring

The Statistics view provides comprehensive monitoring of Intuneomator's storage usage and data transfer metrics.

![Statistics Overview](images/stats-overview.png)
*Main statistics dashboard showing all monitoring metrics*

## Storage Monitoring

### Cache Size
- **Purpose**: Displays total size of application cache folder
- **Location**: `/Library/Application Support/Intuneomator/Cache/`
- **Action**: Click to open cache folder in Finder

### System Logs
- **Purpose**: Shows size of system-level log files
- **Location**: System logs directory
- **Action**: Click to open system logs folder in Finder

![Storage Metrics](images/storage-metrics.png)
*Storage usage breakdown for cache and log files*

### User Logs  
- **Purpose**: Displays size of user-level application logs
- **Location**: User logs directory
- **Action**: Click to open user logs folder in Finder

## Transfer Monitoring

### Download Statistics
- **Purpose**: Total size of all downloaded applications
- **Source**: Parsed from `Intuneomator_Download.txt` log file
- **Action**: Click to open download log file in text editor

### Upload Statistics
- **Purpose**: Total size of all uploaded applications to Intune
- **Source**: Parsed from `Intuneomator_Upload.txt` log file  
- **Action**: Click to open upload log file in text editor

![Transfer Statistics](images/transfer-stats.png)
*Download and upload volume metrics*

## Features

- **Real-time Updates**: Statistics refresh when view loads
- **Automatic Formatting**: Sizes displayed in MB or GB as appropriate
- **Direct Access**: Click any metric to open relevant files/folders
- **Resizable Window**: Adjustable view size with saved preferences

![Statistics Actions](images/stats-actions.png)
*Available actions for each statistic type*