# Azure Storage Setup Guide for Intuneomator

This guide provides step-by-step instructions for setting up Azure Storage with different authentication methods for use with Intuneomator's Azure Storage integration.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Creating Azure Storage Account](#creating-azure-storage-account)
3. [Authentication Method 1: Storage Account Key](#authentication-method-1-storage-account-key)
4. [Authentication Method 2: SAS Token](#authentication-method-2-sas-token)
5. [Authentication Method 3: Azure AD OAuth (Future Implementation)](#authentication-method-3-azure-ad-oauth-future-implementation)
6. [Testing Your Configuration](#testing-your-configuration)
7. [Troubleshooting](#troubleshooting)

## Prerequisites

- Azure subscription with appropriate permissions
- Access to Azure Portal (https://portal.azure.com)
- Permissions to create storage accounts and manage access keys
- For Azure AD OAuth: Global Administrator or Application Administrator role

## Creating Azure Storage Account

### Step 1: Create Storage Account

1. **Sign in to Azure Portal**
   - Navigate to https://portal.azure.com
   - Sign in with your Azure credentials

2. **Create New Storage Account**
   - Click "Create a resource" or search for "Storage accounts"
   - Click "Storage account" → "Create"

3. **Configure Basic Settings**
   ```
   Subscription: [Your subscription]
   Resource Group: [Create new or select existing]
   Storage Account Name: [unique name, e.g., "intuneomatordata"]
   Region: [Choose region closest to your location]
   Performance: Standard (sufficient for most use cases)
   Redundancy: LRS (Locally Redundant Storage) or higher as needed
   ```

4. **Advanced Settings** (optional)
   - Keep defaults unless you have specific requirements
   - Ensure "Allow Blob anonymous access" is **disabled** for security

5. **Review and Create**
   - Review settings and click "Create"
   - Wait for deployment to complete (usually 2-3 minutes)

### Step 2: Create Container

1. **Navigate to Storage Account**
   - Go to your newly created storage account
   - In the left menu, click "Containers" under "Data storage"

2. **Create Container**
   - Click "+ Container"
   - Enter container name (e.g., "intuneomator-reports")
   - Set Public access level to "Private (no anonymous access)"
   - Click "Create"

## Authentication Method 1: Storage Account Key

### Overview
Storage Account Keys provide full access to your storage account. This is the simplest method but provides the highest level of access.

### Step 1: Retrieve Storage Account Key

1. **Access Keys Section**
   - In your storage account, go to "Security + networking" → "Access keys"
   - You'll see two keys: `key1` and `key2`

2. **Copy Access Key**
   - Click "Show" next to key1
   - Copy the entire key value (long string of characters)
   - **Important**: Keep this key secure and never share it publicly

### Step 2: Configure in Intuneomator

```
Configuration Name: [Your choice, e.g., "Production Reports"]
Description: [Optional description]
Storage Account Name: [Your storage account name without .blob.core.windows.net]
Container Name: [Your container name]
Authentication Method: Storage Key
Account Key: [Paste the copied access key]
```

### Example Configuration
```
Storage Account Name: intuneomatordata
Container Name: intuneomator-reports
Account Key: abcdef123456789... (64+ character string)
```

## Authentication Method 2: SAS Token

### Overview
SAS (Shared Access Signature) tokens provide time-limited, permission-specific access to Azure Storage resources. This is more secure than account keys as you can limit permissions and set expiration dates.

### Step 1: Generate SAS Token

1. **Navigate to Shared Access Signature**
   - In your storage account, go to "Security + networking" → "Shared access signature"

2. **Configure SAS Permissions**
   ```
   Allowed services: ☑️ Blob
   Allowed resource types: ☑️ Service ☑️ Container ☑️ Object
   Allowed permissions: ☑️ Read ☑️ Write ☑️ Delete ☑️ List ☑️ Add ☑️ Create
   Start time: [Current date/time]
   Expiry time: [Future date - recommend 1 year maximum]
   Allowed IP addresses: [Optional - leave blank for any IP]
   Allowed protocols: HTTPS only
   Signing key: key1
   ```

3. **Generate SAS Token**
   - Click "Generate SAS and connection string"
   - Copy the **SAS token** (starts with `?sv=...`)
   - **Do not include the leading `?` when pasting into Intuneomator**

### Step 2: Alternative - Container-Level SAS Token

For more granular control, you can create a container-specific SAS token:

1. **Navigate to Container**
   - Go to "Containers" → select your container
   - Click "Generate SAS"

2. **Configure Container SAS**
   ```
   Permissions: ☑️ Read ☑️ Add ☑️ Create ☑️ Write ☑️ Delete ☑️ List
   Start time: [Current date/time]
   Expiry time: [Future date]
   Allowed IP addresses: [Optional]
   Allowed protocols: HTTPS only
   ```

3. **Generate and Copy**
   - Click "Generate SAS token and URL"
   - Copy the **SAS token** portion (everything after the `?`)

### Step 3: Configure in Intuneomator

```
Configuration Name: [Your choice, e.g., "SAS Token Access"]
Description: [Optional description]
Storage Account Name: [Your storage account name]
Container Name: [Your container name]
Authentication Method: SAS Token
SAS Token: [Paste the SAS token WITHOUT the leading ?]
```

### Example Configuration
```
Storage Account Name: intuneomatordata
Container Name: intuneomator-reports
SAS Token: sv=2022-11-02&ss=b&srt=sco&sp=rwdlacx&se=2025-07-23T19:36:28Z&st=2024-07-23T11:36:28Z&spr=https&sig=abc123...
```

## Testing Your Configuration

### Manual Testing with Azure CLI

You can test your configurations manually using Azure CLI:

#### Test with Storage Key
```bash
# Set environment variables
export AZURE_STORAGE_ACCOUNT="yourstorageaccount"
export AZURE_STORAGE_KEY="yourstoragekey"

# Test connection
az storage container list --output table
```

#### Test with SAS Token
```bash
# Test with SAS token
az storage container list --sas-token "your-sas-token" --account-name "yourstorageaccount" --output table
```

### Testing with PowerShell

```powershell
# Install Azure PowerShell module if not already installed
Install-Module -Name Az -AllowClobber

# Connect to Azure
Connect-AzAccount

# Test storage access
$ctx = New-AzStorageContext -StorageAccountName "yourstorageaccount" -StorageAccountKey "yourstoragekey"
Get-AzStorageContainer -Context $ctx
```

## Troubleshooting

### Common Issues and Solutions

#### 1. "Authentication failed" Error
- **Storage Key**: Verify you copied the entire key without extra spaces
- **SAS Token**: Ensure you didn't include the leading `?` character
- **Account Name**: Use only the account name, not the full URL

#### 2. "Container not found" Error
- Verify container name matches exactly (case-sensitive)
- Ensure container was created successfully
- Check that your authentication method has access to the container

#### 3. "Access denied" Error
- **Storage Key**: Should have full access - check if key is correct
- **SAS Token**: Verify permissions include required operations (Read, Write, List, etc.)
- **IP Restrictions**: If you set IP restrictions, ensure your current IP is allowed

#### 4. "Invalid account name" Error
- Account name should be just the name (e.g., "mystorageaccount")
- Do not include ".blob.core.windows.net" suffix
- Account names must be 3-24 characters, lowercase letters and numbers only

#### 5. Connection timeout
- Check your internet connection
- Verify Azure region is accessible from your location
- Try using a different Azure region if issues persist

### Validation Checklist

Before testing in Intuneomator, verify:

- ✅ Storage account is created and accessible
- ✅ Container is created with correct name
- ✅ Authentication credentials are copied correctly
- ✅ No extra spaces or characters in credentials
- ✅ Account name is just the name (not full URL)
- ✅ Container name matches exactly
- ✅ SAS token (if used) has required permissions and is not expired
- ✅ IP restrictions (if any) allow your current location

### Getting Help

If you continue to experience issues:

1. **Check Azure Service Health**: https://status.azure.com/
2. **Azure Storage Documentation**: https://docs.microsoft.com/en-us/azure/storage/
3. **Azure Support**: Create a support ticket through Azure Portal

### Security Best Practices

1. **Use SAS Tokens** instead of Account Keys when possible
2. **Set expiration dates** on SAS tokens
3. **Use minimum required permissions** for SAS tokens
4. **Rotate keys and tokens regularly**
5. **Monitor access logs** in Azure Storage Analytics
6. **Use Azure Private Endpoints** for enhanced security (enterprise environments)
7. **Never commit credentials** to source control

---

## Additional Resources

- [Azure Storage Account Overview](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-overview)
- [Shared Access Signatures (SAS)](https://docs.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Azure AD Authentication for Storage](https://docs.microsoft.com/en-us/azure/storage/common/storage-auth-aad)
- [Azure Storage Security Guide](https://docs.microsoft.com/en-us/azure/storage/blobs/security-recommendations)