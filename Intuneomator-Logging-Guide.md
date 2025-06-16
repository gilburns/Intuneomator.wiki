# Intuneomator Logging Guide

This guide explains how Intuneomator's logging system works and how to access logs for troubleshooting and monitoring your application deployments.

## Overview

Intuneomator uses a centralized logging system that organizes logs into different categories and locations based on the type of activity and whether you're using the GUI application or background services.

## Log Categories

Intuneomator organizes logs into five main categories:

### 🔧 **Core Logs**
- **Purpose**: Essential application operations, errors, authentication, and XPC communication
- **Contains**: Startup/shutdown events, configuration changes, authentication results, critical errors
- **When to check**: When troubleshooting app crashes, login issues, or general functionality problems

### ⚙️ **Automation Logs** 
- **Purpose**: Label processing, Microsoft Graph API operations, and metadata management
- **Contains**: Installomator label execution, Graph API responses, app upload status, metadata processing
- **When to check**: When apps aren't uploading correctly, Graph API errors, or label processing issues

### ⬇️ **Download Logs**
- **Purpose**: Tracking all file downloads during app processing
- **Contains**: Download URLs, file sizes, download completion times, download errors
- **When to check**: When downloads are failing, slow, or to verify what was downloaded
- **Format**: Tab-separated values for easy analysis

### ⬆️ **Upload Logs**
- **Purpose**: Tracking all uploads to Microsoft Intune
- **Contains**: Upload destinations, file sizes, upload completion times, upload errors  
- **When to check**: When uploads are failing or to track transfer statistics
- **Format**: Tab-separated values for easy analysis

### 🐛 **Debug Logs**
- **Purpose**: Detailed diagnostic information for development and troubleshooting
- **Contains**: Verbose operation details, temporary file paths, internal state information
- **When to check**: When working with support or doing deep troubleshooting
- **Note**: Can be disabled in production mode to reduce log volume

## Log Locations

### System Logs (Background Services)
**Location**: `/Library/Application Support/Intuneomator/Logs/`

These logs are written by the background daemon services and contain:
- Scheduled automation runs
- Background processing
- System-level operations
- Service startup/shutdown events

**Files you'll find**:
- `Intuneomator_Core_YYYY-MM-DD.log` - Daily core operation logs
- `Intuneomator_Automation_YYYY-MM-DD.log` - Daily automation logs  
- `Intuneomator_Debug_YYYY-MM-DD.log` - Daily debug logs (if enabled)

### User Logs (GUI Application)
**Location**: `~/Library/Application Support/Intuneomator/Logs/`

These logs are written by the GUI application and contain:
- User interactions
- GUI-specific errors
- Manual operations
- Settings changes

**Files you'll find**:
- `Intuneomator_Core_YYYY-MM-DD.log` - Daily GUI operation logs
- `Intuneomator_Automation_YYYY-MM-DD.log` - Daily manual automation logs
- `Intuneomator_Debug_YYYY-MM-DD.log` - Daily debug logs (if enabled)

### Transfer Statistics
**Location**: `/Library/Application Support/Intuneomator/Stats/`

Special continuous logs that track file transfers:
- `Intuneomator_Download.txt` - All download activity (no date rotation)
- `Intuneomator_Upload.txt` - All upload activity (no date rotation)

## Accessing Logs

### Through the GUI (Recommended)
1. Open Intuneomator
2. Go to **Window** → **Statistics**
3. Use the buttons to:
   - **View Download Log** - Opens download transfer log
   - **View Upload Log** - Opens upload transfer log  
   - **Open System Logs Folder** - Opens system logs directory in Finder
   - **Open User Logs Folder** - Opens user logs directory in Finder
   - **Open Cache Folder** - Opens temporary file cache

### Through Finder
Navigate directly to the log directories:
- **System logs**: `/Library/Application Support/Intuneomator/Logs/`
- **User logs**: `~/Library/Application Support/Intuneomator/Logs/`
- **Transfer stats**: `/Library/Application Support/Intuneomator/Stats/`

### Through Terminal
```bash
# View recent system logs
tail -f /Library/Application\ Support/Intuneomator/Logs/Intuneomator_Core_$(date +%Y-%m-%d).log

# View recent user logs  
tail -f ~/Library/Application\ Support/Intuneomator/Logs/Intuneomator_Core_$(date +%Y-%m-%d).log

# View download statistics
cat /Library/Application\ Support/Intuneomator/Stats/Intuneomator_Download.txt

# View upload statistics
cat /Library/Application\ Support/Intuneomator/Stats/Intuneomator_Upload.txt
```

## Log Format

### Standard Log Entries
```
[2025-01-14 10:30:45.123] [INFO] Application started successfully
[2025-01-14 10:30:46.456] [ERROR] Failed to connect to Microsoft Graph API: Authentication failed
[2025-01-14 10:30:47.789] [WARNING] Certificate expires in 30 days
```

**Format**: `[Timestamp] [Level] Message`
- **Timestamp**: Date and time with milliseconds
- **Level**: DEBUG, INFO, WARNING, ERROR, or CRITICAL
- **Message**: Human-readable description of the event

### Transfer Log Entries (Download/Upload)
```
firefox	firefox-132.0.1.dmg	245.67 MB	/Library/Application Support/Intuneomator/Cache/firefox/132.0.1/firefox-132.0.1.dmg
chrome	googlechrome-130.0.6723.116.dmg	180.23 MB	/Library/Application Support/Intuneomator/Cache/chrome/130.0.6723.116/googlechrome-130.0.6723.116.dmg
```

**Format**: `Label	Filename	Size	Full Path` (tab-separated)
- **Label**: Installomator label name
- **Filename**: Original or processed filename
- **Size**: File size in human-readable format
- **Full Path**: Complete file system path

## Troubleshooting Common Issues

### Application Won't Start
**Check**: User Core logs
**Look for**: Authentication errors, missing dependencies, configuration issues
**Location**: `~/Library/Application Support/Intuneomator/Logs/Intuneomator_Core_YYYY-MM-DD.log`

### Scheduled Tasks Not Running
**Check**: System Core and Automation logs
**Look for**: Launch daemon errors, scheduling conflicts, permission issues
**Location**: `/Library/Application Support/Intuneomator/Logs/`

### Apps Not Downloading
**Check**: Download logs and Automation logs
**Look for**: Network errors, authentication failures, invalid URLs
**Locations**: 
- `/Library/Application Support/Intuneomator/Stats/Intuneomator_Download.txt`
- `/Library/Application Support/Intuneomator/Logs/Intuneomator_Automation_YYYY-MM-DD.log`

### Apps Not Uploading to Intune
**Check**: Upload logs and Automation logs  
**Look for**: Graph API errors, file corruption, permission issues
**Locations**:
- `/Library/Application Support/Intuneomator/Stats/Intuneomator_Upload.txt`
- `/Library/Application Support/Intuneomator/Logs/Intuneomator_Automation_YYYY-MM-DD.log`

### High Disk Usage
**Check**: Transfer statistics for large downloads
**Action**: Review cache folder and download patterns
**Commands**:
```bash
# Check total download volume
awk -F'\t' '{sum += $3} END {print sum " MB total downloaded"}' /Library/Application\ Support/Intuneomator/Stats/Intuneomator_Download.txt

# Check cache folder size
du -sh /Library/Application\ Support/Intuneomator/Cache/
```

## Log Maintenance

### Automatic Cleanup
- **Daily logs**: Automatically rotated with date-based filenames
- **Transfer logs**: Continuous files that grow over time
- **Cache files**: Managed separately from logs

### Manual Cleanup
```bash
# Remove logs older than 30 days
find /Library/Application\ Support/Intuneomator/Logs/ -name "*.log" -mtime +30 -delete
find ~/Library/Application\ Support/Intuneomator/Logs/ -name "*.log" -mtime +30 -delete

# Archive transfer statistics (backup before clearing)
cp /Library/Application\ Support/Intuneomator/Stats/Intuneomator_Download.txt ~/Desktop/download_backup.txt
cp /Library/Application\ Support/Intuneomator/Stats/Intuneomator_Upload.txt ~/Desktop/upload_backup.txt
# Then manually clear or truncate the files if needed
```

## Production Mode

In production environments, you can reduce log verbosity:

1. **Debug logging**: Automatically disabled in production builds
2. **Log levels**: Only INFO, WARNING, ERROR, and CRITICAL messages are recorded
3. **Performance**: Reduced I/O overhead from logging operations

This helps maintain system performance while still capturing essential operational information.

## Getting Support

When contacting support, please include:

1. **Relevant log files** from the timeframe when issues occurred
2. **Application version** (available in About dialog)
3. **System information** (macOS version, hardware details)
4. **Transfer statistics** if the issue is related to downloads/uploads

**Tip**: Use the Statistics window in the GUI to quickly access and share the most relevant log files.