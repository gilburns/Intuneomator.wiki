# Certificate Generation

![Certificate Generation Overview](images/certificate-generation-overview.png)

The Certificate Generation feature in Intuneomator provides a simple, user-friendly way to create the certificates needed for secure authentication with Microsoft Intune. Instead of using complex command-line tools or purchasing expensive certificates, you can generate everything you need directly within the application.

## Why Use Certificate Authentication?

Certificate-based authentication is the **recommended method** for connecting Intuneomator to Microsoft Intune because it provides:

- **Enhanced Security**: No shared secrets that can be compromised
- **Better Compliance**: Meets enterprise security requirements
- **Automatic Rotation**: Easy to replace certificates before expiration
- **Audit Trail**: Clear tracking of authentication events
- **No Expiration Worries**: You control the certificate lifecycle

![Certificate vs Secret Comparison](images/certificate-vs-secret-comparison.png)

## When to Use the Certificate Generator

The built-in certificate generator is perfect for:

- **New Intuneomator Installations**: Get up and running quickly without external tools
- **Testing Environments**: Create certificates for development and testing
- **Small to Medium Organizations**: Simple certificate needs without complex PKI infrastructure
- **Self-Service Setup**: IT administrators who want to complete setup independently
- **Quick Replacements**: Generate new certificates when existing ones expire

![Certificate Use Cases](images/certificate-use-cases.png)

## Accessing the Certificate Generator

The Certificate Generator can be accessed in two ways:

### During Initial Setup
When going through the Setup Wizard for the first time:

![Setup Wizard Certificate Access](images/setup-wizard-certificate-access.png)

1. Navigate to **Step 3: Authentication Method Selection**
2. Select **Certificate-based Authentication**
3. Click **Generate Certificate** button
4. The Certificate Generator window opens automatically

### From the Main Application
For existing installations or certificate replacement:

![Main App Certificate Access](images/main-app-certificate-access.png)

1. Open Intuneomator main application
2. Go to **Settings** or **Authentication** section
3. Select **Generate New Certificate**
4. The Certificate Generator window opens

## Certificate Generator Interface

The Certificate Generator provides a clean, straightforward interface for creating your authentication certificates:

![Certificate Generator Interface](images/certificate-generator-interface.png)

### Form Fields

The generator requires several pieces of information to create your certificate:

#### **Certificate Name**
![Certificate Name Field](images/certificate-name-field.png)

- **Purpose**: Base name for all generated certificate files
- **Examples**: `IntuneomatorCert`, `MyOrgIntune`, `ProductionCert`
- **Recommendation**: Use a descriptive name that indicates the certificate's purpose

#### **Output Directory**
![Output Directory Selection](images/output-directory-selection.png)

- **Purpose**: Where certificate files will be saved
- **Default**: Desktop or Documents folder
- **Button**: Click **Select Output Path** to choose a different location
- **Recommendation**: Choose a secure location like Documents folder

#### **Common Name (CN)**
![Common Name Field](images/common-name-field.png)

- **Purpose**: Primary identifier for the certificate
- **Examples**: `Intuneomator Auth`, `MyCompany Intune Service`, `IT Department Cert`
- **Requirement**: Can be any descriptive name for your organization

#### **Organization (O)**
![Organization Field](images/organization-field.png)

- **Purpose**: Your company or organization name
- **Examples**: `Acme Corporation`, `IT Department`, `My Company LLC`
- **Requirement**: Your actual organization name for identification

#### **Country (C)**
![Country Field](images/country-field.png)

- **Purpose**: Two-letter country code where your organization is located
- **Examples**: `US`, `CA`, `UK`, `AU`, `DE`
- **Requirement**: Should be exactly 2 letters (ISO country codes)

#### **Certificate Password**
![Password Field](images/password-field.png)

- **Purpose**: Protects the certificate pfx file during import and storage
- **Requirements**: Choose a strong password you'll remember
- **Important**: You'll need this password when importing the certificate into Intuneomator
- **Security**: This password protects your private key

### Form Validation

The generator validates your input in real-time:

![Form Validation](images/form-validation.png)

- **Generate Button**: Only enabled when all fields are completed
- **Field Highlighting**: Empty required fields are clearly indicated
- **Error Messages**: Clear guidance if something needs to be corrected
- **Real-time Feedback**: Immediate validation as you type

## Generating Your Certificate

### Step-by-Step Process

Once you've filled in all the required information:

![Generation Process](images/generation-process.png)

1. **Verify Information**: Double-check all fields are correct
2. **Click Generate**: Press the **Generate Certificate** button
3. **Wait for Processing**: Certificate generation takes a few seconds
4. **Review Results**: Check the status and thumbprint information

### What Happens During Generation

The certificate generator creates several files for you:

![Generated Files](images/generated-files.png)
**Files Created** (using "MyCert" as example name):
- `MyCert_certificate.crt` - Your public certificate
- `MyCert_certificate.pfx` - Combined certificate for import (password-protected)- `MyCert_private.key` - Your private key (keep secure!)
- `MyCert_request.csr` - Certificate signing request (for reference)
- `MyCert_thumbprint.txt` - Certificate thumbprint for Azure configuration

### Success Confirmation

When generation completes successfully:

![Generation Success](images/generation-success.png)

- **Status Message**: "Certificate files generated successfully"
- **Thumbprint Display**: Shows the unique certificate identifier
- **File Location**: All files saved to your chosen output directory
- **Next Steps**: Ready to configure in Azure and import into Intuneomator

## Understanding the Certificate Thumbprint

The thumbprint is a unique identifier for your certificate:

![Thumbprint Explanation](images/thumbprint-explanation.png)

### What is a Thumbprint?
- **Unique ID**: Like a fingerprint for your certificate
- **SHA-1 Hash**: Cryptographic identifier that never changes
- **Required Match**: When you import your cert into Intuneomator and Entra ID app registration, this thumbprint should match
- **Format**: String of letters and numbers (e.g., `A1B2C3D4E5F6...`)

### Why is it Important?
- **Azure Configuration**: Tells Azure which certificate to trust
- **Security**: Ensures only your certificate can authenticate
- **Verification**: Confirms the certificate is correct and valid
- **Troubleshooting**: Helps identify certificate-related issues

## Using Your Generated Certificate

### Step 1: Configure in Azure Portal

![Azure Configuration](images/azure-configuration.png)

1. **Open Azure Portal**: Navigate to your App Registration
2. **Go to Certificates & Secrets**: Find the certificates section
3. **Upload Certificate**: Upload your `.crt` file OR enter the thumbprint
4. **Save Changes**: Azure now recognizes your certificate

### Step 2: Import into Intuneomator

![Intuneomator Import](images/intuneomator-import.png)

1. **Return to Setup Wizard**: Continue with authentication setup
2. **Choose Import Certificate**: Select the import option
3. **Select P12 File**: Choose your generated `.pfx` file
4. **Enter Password**: Provide the password you created during generation
5. **Complete Import**: Certificate is securely stored for authentication

### Step 3: Test Authentication

![Authentication Test](images/authentication-test.png)

- **Validation Step**: Proceed to the validation step in setup
- **Test Connection**: Verify authentication works with Microsoft Graph
- **Success Confirmation**: Receive confirmation that setup is complete
- **Ready to Use**: Begin using Intuneomator with secure certificate authentication

## Certificate Management Best Practices

### Security Recommendations

![Security Best Practices](images/security-best-practices.png)

#### **Protect Your Private Key**
- **Keep Secure**: Never share the `.key` or `.pfx` files
- **Backup Safely**: Store copies in secure, encrypted locations
- **Access Control**: Limit who can access certificate files
- **Delete Copies**: Remove unnecessary copies from temporary locations

#### **Strong Passwords**
- **Complexity**: Use a mix of letters, numbers, and symbols
- **Length**: At least 12 characters for good security
- **Uniqueness**: Don't reuse passwords from other systems
- **Storage**: Use a password manager if needed (I love 1Password for this.)

#### **Regular Rotation**
- **Monitor Expiration**: Generated certificates last 365 days
- **Plan Ahead**: Generate new certificates before expiration
- **Update Azure**: Upload new certificate to Azure before old one expires
- **Test First**: Verify new certificate works before removing old one

## Troubleshooting Certificate Generation

### Common Issues and Solutions

![Troubleshooting Guide](images/troubleshooting-guide.png) 
  
<a href="https://www.flaticon.com/free-icons/computer" title="computer icons">Computer icons created by Uniconlabs - Flaticon</a>

#### **Generation Fails**

**Error: "Command failed"**
- **Cause**: OpenSSL could not find the output path. Validate the folder exists
- **Solution**: Restart cert generation, try again

**Error: "Cannot write to directory"**
- **Cause**: Insufficient permissions for chosen output folder
- **Solution**: Choose a different folder (like Documents or Desktop)
- **Check**: Ensure the folder exists and is writable

#### **Form Validation Issues**

**Generate Button Disabled**
- **Check**: All fields are filled in completely
- **Common**: Forgot to enter password or country code
- **Solution**: Review each field, ensure no spaces at beginning/end

**Country Code Error**
- **Requirement**: Must be exactly 2 letters
- **Examples**: Use `US` not `USA`, `UK` not `United Kingdom`
- **Reference**: Look up ISO country codes if unsure

#### **After Generation Problems**

**Cannot Find Files**
- **Check**: Look in the exact folder you selected
- **Search**: Use Finder/Explorer to search for files with your certificate name
- **Permissions**: Ensure you have access to the chosen directory

**Thumbprint Not Showing**
- **Retry**: Try generating again with the same information
- **Check Files**: Ensure the `.crt` file was created successfully
- **Manual**: Open the `_thumbprint.txt` file to see the value

### Getting Help

![Getting Help](images/getting-help.png)

#### **Before Opening an issue**
1. **Try Again**: Simple retry often resolves temporary issues
2. **Check Permissions**: Ensure you can write to the chosen directory
3. **Verify Input**: Double-check all form fields are correct
4. **Restart Application**: Close and reopen Intuneomator

#### **Information to Provide**
- **Error Messages**: Exact text of any error messages
- **Steps Taken**: What you were doing when the problem occurred
- **Environment**: macOS version, Intuneomator version
- **Files**: Whether any certificate files were created

## Alternative Certificate Options

While the built-in generator is convenient, you may also use:

### **Commercial Certificates**
- **Purchased**: From certificate authorities like DigiCert, Let's Encrypt
- **Benefits**: Longer validity periods, external trust
- **Use Case**: Large enterprises with existing PKI infrastructure

### **Existing PKI Infrastructure**
- **Enterprise CA**: Certificates from your organization's certificate authority
- **Benefits**: Integrated with existing security policies
- **Use Case**: Organizations with established certificate management

### **Manual OpenSSL**
- **Command Line**: Generate certificates using OpenSSL directly
- **Benefits**: Full control over certificate parameters
- **Use Case**: Advanced users with specific requirements

![Certificate Options Comparison](images/certificate-options-comparison.png)

## Conclusion

The Certificate Generation feature makes it easy to create secure authentication certificates for Intuneomator without requiring external tools or complex procedures. By following this guide, you can:

- **Generate Certificates**: Create all necessary files in minutes
- **Configure Azure**: Set up authentication in your Azure app registration
- **Import Safely**: Securely store certificates in Intuneomator
- **Maintain Security**: Follow best practices for certificate management

The built-in generator provides enterprise-grade security with user-friendly simplicity, making it the ideal choice for most Intuneomator deployments.

![Certificate Generation Success](images/certificate-generation-success.png)

---
