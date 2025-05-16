# macOS Management with Microsoft Intune - Comprehensive Resource Guide

## Table of Contents
- [Introduction](#introduction)
- [Prerequisites and Setup](#prerequisites-and-setup)
  - [Apple Business Manager (ABM)](#apple-business-manager-abm)
  - [Apple MDM Push Certificate](#apple-mdm-push-certificate)
  - [Automated Device Enrollment (ADE)](#automated-device-enrollment-ade)
  - [Volume Purchase Program (VPP)](#volume-purchase-program-vpp)
- [Device Enrollment](#device-enrollment)
  - [Enrollment Methods](#enrollment-methods)
  - [Enrollment Profiles](#enrollment-profiles)
  - [User Experience](#user-experience)
  - [Troubleshooting Enrollment](#troubleshooting-enrollment)
- [Device Configuration](#device-configuration)
  - [Configuration Profiles](#configuration-profiles)
  - [Settings Catalog](#settings-catalog)
  - [Custom Profiles (.mobileconfig)](#custom-profiles-mobileconfig)
  - [Preference Files (PLIST)](#preference-files-plist)
  - [Declarative Device Management (DDM)](#declarative-device-management-ddm)
- [Security and Compliance](#security-and-compliance)
  - [Compliance Policies](#compliance-policies)
  - [Conditional Access](#conditional-access)
  - [Endpoint Security](#endpoint-security)
  - [Microsoft Defender for Endpoint](#microsoft-defender-for-endpoint)
  - [Security Hardening](#security-hardening)
- [Application Management](#application-management)
  - [App Store Apps](#app-store-apps)
  - [Microsoft 365 Apps](#microsoft-365-apps)
  - [Line-of-Business (LOB) Apps](#line-of-business-lob-apps)
  - [DMG and PKG Apps](#dmg-and-pkg-apps)
  - [App Protection Policies](#app-protection-policies)
- [Scripting and Advanced Management](#scripting-and-advanced-management)
  - [Intune Management Agent](#intune-management-agent)
  - [Shell Scripts](#shell-scripts)
  - [Custom Attributes](#custom-attributes)
  - [Application Deployment via Scripting](#application-deployment-via-scripting)
- [Identity and Authentication](#identity-and-authentication)
  - [Microsoft Entra ID Integration](#microsoft-entra-id-integration)
  - [Single Sign-On (SSO)](#single-sign-on-sso)
  - [Platform SSO](#platform-sso)
  - [Certificates](#certificates)
- [Remote Management](#remote-management)
  - [Remote Actions](#remote-actions)
  - [Remote Help](#remote-help)
  - [Device Inventory](#device-inventory)
- [Community Resources](#community-resources)
  - [GitHub Repositories](#github-repositories)
  - [Blogs and Forums](#blogs-and-forums)
  - [Tools and Utilities](#tools-and-utilities)
- [Troubleshooting](#troubleshooting)
  - [Common Issues](#common-issues)
  - [Logs and Diagnostics](#logs-and-diagnostics)
  - [Support Resources](#support-resources)

## Introduction

Microsoft Intune provides comprehensive management capabilities for macOS devices, allowing organizations to secure and manage Apple computers alongside Windows PCs and mobile devices from a single management console. This guide compiles resources for IT administrators looking to implement and optimize macOS management through Microsoft Intune.

## Prerequisites and Setup

### Apple Business Manager (ABM)

* [Apple Business Manager official site](https://business.apple.com/)
* [Apple Business Manager User Guide](https://support.apple.com/guide/apple-business-manager/welcome/web)
* [Integrate Apple Business Manager with Intune](https://www.intunemacadmins.com/complete-guide-macos-deployment/integrate_apple_business_manager_with_intune/)
* [Brilliantly Manage MacOS with Intune & Apple Business Manager](https://intunestuff.com/2024/10/09/manage-macos-with-intune-including-apple-business-manager-including-platform-sso-the-complete-guide/)
* [Tutorial - Use Apple Business Manager to enroll iOS/iPadOS devices in Intune](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/tutorial-use-device-enrollment-program-enroll-ios)

### Apple MDM Push Certificate

* [Get an Apple MDM push certificate](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/apple-mdm-push-certificate-get)
* [Renew Apple MDM push certificate](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/apple-mdm-push-certificate-renew)
* [Troubleshoot MDM push certificate](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/troubleshoot-apple-mdm-push-certificate)

### Automated Device Enrollment (ADE)

* [Apple Automated Device Enrollment overview](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/device-enrollment-program-enroll-ios)
* [Set up Apple automated device enrollment](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/device-enrollment-program-enroll-macos)
* [Create and assign automated device enrollment profiles](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/device-enrollment-program-create-profile)

### Volume Purchase Program (VPP)

* [Manage volume-purchased apps and books](https://learn.microsoft.com/en-us/intune/intune-service/apps/vpp-apps)
* [Add Apple Volume Purchase Program tokens](https://learn.microsoft.com/en-us/intune/intune-service/apps/vpp-apps-ios)
* [Troubleshoot Apple Volume Purchase Program](https://learn.microsoft.com/en-us/intune/intune-service/apps/vpp-apps-ios-troubleshoot)

## Device Enrollment

### Enrollment Methods

* [Set up enrollment for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/macos-enroll)
* [BYOD enrollment for macOS](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/macos-enroll-byod)
* [How to enroll and manage Mac devices with Intune MDM](https://www.techtarget.com/searchenterprisedesktop/tip/How-to-enroll-and-manage-Mac-devices-with-Intune-MDM)
* [Kickstart macOS management with Intune](https://www.oceanleaf.ch/kickstart-macos-management/)

### Enrollment Profiles

* [Create an enrollment profile for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/enrollment-profiles-create-macos)
* [Assign enrollment profiles to macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/enrollment-profiles-assign-macos)
* [Customize the enrollment experience](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/macos-enrollment-customize)

### User Experience

* [Enroll your macOS device in Intune (end-user guide)](https://learn.microsoft.com/en-us/intune-user-help/enroll-your-device-in-intune-macos-cp)
* [Company Portal app experience for macOS](https://learn.microsoft.com/en-us/intune/intune-service/apps/company-portal-app-macos)
* [What happens when you enroll a macOS device](https://learn.microsoft.com/en-us/intune-user-help/what-happens-when-you-enroll-device-macos)

### Troubleshooting Enrollment

* [Troubleshoot macOS device enrollment in Intune](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/troubleshoot-macos-enrollment)
* [Common enrollment issues for macOS](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/troubleshoot-common-issues-enrollment-macos)
* [Check enrollment status](https://learn.microsoft.com/en-us/intune/intune-service/enrollment/check-enrollment-status-macos)

## Device Configuration

### Configuration Profiles

* [Use configuration profiles for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/configuration/macos-device-features-overview)
* [macOS device settings in Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/configuration/device-restrictions-macos)
* [MacOS Intune Policies: A Simple Guide to Get Started](https://intunestuff.com/2024/10/31/macos-intune-policies-guide-to-start/)

### Settings Catalog

* [Use the settings catalog to configure settings on macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/configuration/settings-catalog)
* [Available settings for macOS in the settings catalog](https://learn.microsoft.com/en-us/intune/intune-service/configuration/settings-catalog-macos)
* [Compare templates and the settings catalog](https://learn.microsoft.com/en-us/intune/intune-service/configuration/settings-catalog-templates-compare)

### Custom Profiles (.mobileconfig)

* [Use custom settings for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/configuration/custom-settings-macos)
* [Deploy custom macOS profiles with Intune](https://learn.microsoft.com/en-us/intune/intune-service/configuration/custom-profile-deployment-macos)
* [Create and deploy custom profiles for macOS](https://learn.microsoft.com/en-us/intune/intune-service/configuration/custom-profile-create-macos)

### Preference Files (PLIST)

* [Use preference files on macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/configuration/preference-file-settings-macos)
* [Managing macOS with Intune: Into the belly of PLIST files](https://allthingscloud.blog/managing-macos-devices-with-microsoft-intune/)
* [Intune + macOS: why and how to get started](https://www.oceanleaf.ch/intune-macos/)

### Declarative Device Management (DDM)

* [Declarative Device Management for macOS](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/declarative-management-overview)
* [Complete Guide to Managing MacOS with Intune - Part 2 (DDM)](https://intunestuff.com/2024/06/04/manage-macos-with-intune-including-apple-business-manager-defender-enrollment-platform-sso-and-much-more-the-complete-guide-part-2/)
* [Apple's Declarative Device Management](https://developer.apple.com/documentation/devicemanagement/declarative_device_management)

## Security and Compliance

### Compliance Policies

* [Create a compliance policy for macOS](https://learn.microsoft.com/en-us/intune/intune-service/compliance/create-compliance-policy-macos)
* [Add actions for noncompliant devices](https://learn.microsoft.com/en-us/intune/intune-service/compliance/actions-for-noncompliance)
* [Monitor compliance policies](https://learn.microsoft.com/en-us/intune/intune-service/compliance/compliance-policy-monitor)

### Conditional Access

* [Conditional Access with Intune](https://learn.microsoft.com/en-us/intune/intune-service/compliance/conditional-access)
* [Require macOS devices to be marked as compliant](https://learn.microsoft.com/en-us/intune/intune-service/compliance/conditional-access-require-devices-compliant-macos)
* [Common Conditional Access policies for macOS](https://learn.microsoft.com/en-us/intune/intune-service/compliance/conditional-access-common-policies-macos)

### Endpoint Security

* [Endpoint security configuration profiles](https://learn.microsoft.com/en-us/intune/intune-service/endpoint-security/endpoint-security-macos-configuration)
* [Disk encryption for macOS](https://learn.microsoft.com/en-us/intune/intune-service/endpoint-security/disk-encryption-macos)
* [Firewall settings for macOS](https://learn.microsoft.com/en-us/intune/intune-service/endpoint-security/firewall-settings-macos)

### Microsoft Defender for Endpoint

* [Deploy Microsoft Defender for macOS](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-defender-deploy-macos)
* [macOS Management with Intune – Part II (Defender setup)](https://intuneirl.com/macos-management-with-intune-part-ii/)
* [Configure Microsoft Defender for Endpoint on macOS](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/microsoft-defender-endpoint-mac)

### Security Hardening

* [macOS security hardening with Microsoft Intune](https://github.com/microsoft/macOS-Intune-Security-Hardening)
* [CIS Benchmarks for macOS](https://www.cisecurity.org/benchmark/apple_os)
* [NIST macOS Security Technical Implementation Guide](https://ncp.nist.gov/checklist/979)

## Application Management

### App Store Apps

* [Add iOS/iPadOS/macOS Store apps to Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/store-apps-macos)
* [Assign apps to macOS groups](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-deploy-macos)
* [Update macOS apps](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-update-macos)

### Microsoft 365 Apps

* [Deploy Microsoft 365 Apps for Mac with Intune](https://techcommunity.microsoft.com/t5/intune-customer-success/deploying-microsoft-365-apps-for-mac-with-microsoft-intune-a-deep/ba-p/2218505)
* [Microsoft 365 Apps management for Mac](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-m365-macos-manage)
* [Troubleshoot Microsoft 365 Apps deployment](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-m365-macos-troubleshoot)

### Line-of-Business (LOB) Apps

* [Add macOS line-of-business (LOB) apps to Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/lob-apps-macos)
* [Understanding Microsoft Intune management agent for macOS](https://learn.microsoft.com/en-us/intune/intune-service/apps/lob-apps-macos-agent)
* [Manage app assignment and lifecycle](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-lifecycle-management-macos)

### DMG and PKG Apps

* [Add a macOS DMG app to Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-mac-app-dmg-deploy)
* [Add a macOS PKG app to Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-mac-app-pkg-deploy)
* [Requirements for macOS PKG files](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-mac-app-pkg-requirements)

### App Protection Policies

* [App protection policies for macOS](https://learn.microsoft.com/en-us/intune/intune-service/apps/app-protection-policies-macos)
* [Create app protection policies for macOS](https://learn.microsoft.com/en-us/intune/intune-service/apps/app-protection-policies-create-macos)
* [Add app protection policy exclusions](https://learn.microsoft.com/en-us/intune/intune-service/apps/app-protection-policies-exclusion-macos)

## Scripting and Advanced Management

### Intune Management Agent

* [Understanding Microsoft Intune management agent for macOS](https://learn.microsoft.com/en-us/intune/intune-service/apps/lob-apps-macos-agent)
* [Intune Management Agent overview](https://techcommunity.microsoft.com/t5/intune-customer-success/intune-management-agent-for-macos-overview/ba-p/1172046)
* [Troubleshooting the Intune Management Agent](https://learn.microsoft.com/en-us/intune/intune-service/apps/lob-apps-macos-agent-troubleshoot)

### Shell Scripts

* [Use shell scripts on macOS devices in Intune](https://learn.microsoft.com/en-us/intune/intune-service/apps/macos-shell-scripts)
* [Deploying macOS apps with the Microsoft Intune scripting agent](https://techcommunity.microsoft.com/t5/intune-customer-success/deploying-macos-apps-with-the-microsoft-intune-scripting-agent/ba-p/2298072)
* [Microsoft shell-intune-samples GitHub repository](https://github.com/microsoft/shell-intune-samples)

### Custom Attributes

* [Use custom attributes for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/configuration/custom-attributes-macos)
* [Create and assign custom attributes](https://learn.microsoft.com/en-us/intune/intune-service/configuration/custom-attributes-create-macos)
* [View and monitor custom attributes](https://learn.microsoft.com/en-us/intune/intune-service/configuration/custom-attributes-monitor-macos)

### Application Deployment via Scripting

* [Advanced app deployment using scripting](https://techcommunity.microsoft.com/t5/intune-customer-success/advanced-application-deployment-to-macos-with-intune/ba-p/1912013)
* [Script examples for app deployment](https://github.com/microsoft/shell-intune-samples/tree/master/Apps)
* [Troubleshoot script deployment issues](https://learn.microsoft.com/en-us/intune/intune-service/apps/macos-shell-scripts-troubleshoot)

## Identity and Authentication

### Microsoft Entra ID Integration

* [Integrate macOS with Microsoft Entra ID](https://learn.microsoft.com/en-us/intune/intune-service/identity/entra-integration-macos)
* [Configure automatic enrollment for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/identity/automatic-enrollment-macos)
* [Microsoft Entra hybrid join for macOS](https://learn.microsoft.com/en-us/intune/intune-service/identity/hybrid-join-macos)

### Single Sign-On (SSO)

* [Configure single sign-on for macOS](https://learn.microsoft.com/en-us/intune/intune-service/identity/single-sign-on-macos)
* [Kerberos-based single sign-on extension](https://learn.microsoft.com/en-us/intune/intune-service/identity/kerberos-sso-extension-macos)
* [Troubleshoot single sign-on issues](https://learn.microsoft.com/en-us/intune/intune-service/identity/single-sign-on-troubleshoot-macos)

### Platform SSO

* [Configure Platform SSO for macOS](https://learn.microsoft.com/en-us/intune/intune-service/identity/platform-sso-macos)
* [Platform SSO in macOS Sonoma and later](https://developer.apple.com/documentation/macos-release-notes/macos-14-release-notes)
* [macOS Management with Intune: Platform SSO Guide](https://intunestuff.com/2024/10/09/manage-macos-with-intune-including-apple-business-manager-including-platform-sso-the-complete-guide/)

### Certificates

* [Configure and use certificates in Intune](https://learn.microsoft.com/en-us/intune/intune-service/identity/certificates-configure)
* [PKCS and SCEP certificates for macOS](https://learn.microsoft.com/en-us/intune/intune-service/identity/certificates-pkcs-scep-configure-macos)
* [Troubleshoot certificate issues](https://learn.microsoft.com/en-us/intune/intune-service/identity/certificates-troubleshoot-macos)

## Remote Management

### Remote Actions

* [Available remote actions for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/remote-actions/device-management-macos)
* [Wipe, retire, and delete devices](https://learn.microsoft.com/en-us/intune/intune-service/remote-actions/device-management-wipe-retire-delete)
* [Remote lock and passcode reset](https://learn.microsoft.com/en-us/intune/intune-service/remote-actions/device-management-remote-lock-passcode-reset)

### Remote Help

* [Remote Help for macOS](https://learn.microsoft.com/en-us/intune/intune-service/remote-help/remote-help-macos)
* [Configure Remote Help settings](https://learn.microsoft.com/en-us/intune/intune-service/remote-help/remote-help-settings-macos)
* [Troubleshoot Remote Help issues](https://learn.microsoft.com/en-us/intune/intune-service/remote-help/remote-help-troubleshoot-macos)

### Device Inventory

* [View device details in Intune](https://learn.microsoft.com/en-us/intune/intune-service/monitor-audit/device-inventory)
* [Hardware inventory for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/monitor-audit/device-inventory-hardware-macos)
* [Software inventory for macOS devices](https://learn.microsoft.com/en-us/intune/intune-service/monitor-audit/device-inventory-software-macos)

## Community Resources

### GitHub Repositories

* [Microsoft shell-intune-samples](https://github.com/microsoft/shell-intune-samples)
* [macOS-Intune-Security-Hardening](https://github.com/microsoft/macOS-Intune-Security-Hardening)
* [Intune Mac Admins Community Tools](https://www.intunemacadmins.com/community/community_tools/)

### Blogs and Forums

* [Intune Mac Admins](https://www.intunemacadmins.com/)
* [Intune Stuff Blog](https://intunestuff.com/)
* [Mac Admin Resources](https://www.oceanleaf.ch/macos-resources/)
* [MacAdmins Slack](https://www.macadmins.org/)
* [Mac Lovin'](https://maclovin.org/)
* [Microsoft Intune Blog](https://techcommunity.microsoft.com/t5/microsoft-intune-blog/bg-p/MicrosoftIntuneBlog)

### Tools and Utilities

* [iMazing Profile Editor](https://imazing.com/profile-editor)
* [MISA (macOS Intune Support Assistant)](https://github.com/microsoft/shell-intune-samples/tree/master/Tools/MISA)
* [Privileges for macOS](https://github.com/SAP/macOS-enterprise-privileges)
* [Support Companion](https://github.com/root3nl/SupportApp)
* [Apple Configurator](https://apps.apple.com/us/app/apple-configurator/id1037126344)

## Troubleshooting

### Common Issues

* [Common macOS management issues and resolutions](https://learn.microsoft.com/en-us/intune/intune-service/troubleshooting/device-management-macos-issues)
* [App installation failures](https://learn.microsoft.com/en-us/intune/intune-service/troubleshooting/app-installation-failures-macos)
* [Configuration profile application issues](https://learn.microsoft.com/en-us/intune/intune-service/troubleshooting/configuration-profile-issues-macos)

### Logs and Diagnostics

* [Collect and view macOS logs](https://learn.microsoft.com/en-us/intune/intune-service/troubleshooting/collect-logs-macos)
* [Using macOS Console app for troubleshooting](https://learn.microsoft.com/en-us/intune/intune-service/troubleshooting/use-console-app-macos)
* [Intune Management Extension logs](https://learn.microsoft.com/en-us/intune/intune-service/troubleshooting/intune-management-extension-logs-macos)

### Support Resources

* [Microsoft Intune support options](https://learn.microsoft.com/en-us/intune/intune-service/get-support)
* [Apple Enterprise Support](https://support.apple.com/business)
* [Intune Community support forums](https://techcommunity.microsoft.com/t5/microsoft-intune/bd-p/Microsoft-Intune)