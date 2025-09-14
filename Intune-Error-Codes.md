## <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/LOB.png" width="36"> LOB Error Codes 
macOS app installation may not be successful due to any of the following reasons provided in the table below. To resolve these errors, follow the remediation steps. If the app remains assigned, failed installations are retried at the next agent check-in.  


| Error code | Error message | Remediation steps |
|---------|-----|-----|
| 0x87D13B67 | The app state is unknown. | Intune cannot determine the install status of the app. The app was not detected after installation. Check detection rules and verify the id and version match correctly. |
| 0x87D13BA2 | One or more apps contain invalid bundle IDs. | Intune reports that included app identifiers in the package don't match what's on the device. This usually occurs when a macOS package contains multiple app bundles and Intune thinks some are missing or unrecognized. |
| 0x87D13B66 | The app is managed, but has been removed by the user. | This error means Intune installed the app, but a user or process later uninstalled it. The app is marked as Failed in Intune because it's no longer present on the device. |
| 0x87D13B64 | The app install has failed. | A generic installation failure. This can appear for many reasons (signature issues, compatibility problems, etc.) when a Mac fails to install the pushed package. |
| 0x87D13BA2 | Invalid bundleIDs. | If Intune doesn't find all of those app bundle IDs on the device post-install, it will not mark the deployment as successful. Edit the app in Intune to remove any extra bundle IDs that aren't essential. Intune only needs to track one app from the package to consider it installed. |



## <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/PKG.png" width="36"> PKG Error Codes 
macOS app installation may not be successful due to any of the following reasons provided in the table below. To resolve these errors, follow the remediation steps. If the app remains assigned, failed installations are retried at the next agent check-in.  


| Error code                                                  | Error message                                                                                         | Remediation steps                                                                                                                                                                                                                                              |     |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| 0x87D30137                                                  | The device doesn't meet the minimum OS requirement set by the admin.                                  | Update macOS to the minimum OS version required by the admin.                                                                                                                                                                                                  |     |
| 0X87D30166                                                  | The preinstall script provided by the admin failed.                                                   | This might be expected if the preinstall script is waiting for a condition to become true before the app install can proceed. The failed preinstall script will be tried again at the next device check-in. Check the preinstall script if the error persists. |     |
| 0x87D3012F, 0x87D30130, 0x87D30133, 0x87D30134, 0x87D30136, | The app couldn't be installed due to an internal error. Contact Intune support if the error persists. | Something went wrong while installing the app using Intune. Try installing the app manually or try creating a new macOS app profile containing the app. Contact Intune support if the error persists.                                                          |     |

Note that post-install script failure isn't reported. A successful app installation followed by a failed post-install script will report the app installation status as "success".  
  



## <img src="https://github.com/gilburns/Intuneomator/wiki/graphics/DMG.png" width="36"> DMG Error Codes 
macOS app installation may not be successful due to any of the following reasons provided in the table below. To resolve these errors, follow the remediation steps. If the app remains assigned, failed installations are retried at the next agent check-in.  


| Error code | Error message | Remediation steps |
|---------|-----|-----|
| 0x87D30137 | The device doesn't meet the minimum OS requirement set by the admin. | Update macOS to the minimum OS version required by the admin. |
| 0x87D3013E | The DMG file doesn't contain any supported app. It must contain at least one .app file. | Ensure that the uploaded file contains one or more .app files. |
| 0x87D30139 | The DMG file couldn't be mounted for installation. Check the DMG file if the error persists. | Try manually mounting the DMG file to verify that the volume loads successfully. |
| 0x87D3013B | The app couldn't be installed to the Applications directory. Sync the device to retry installing the app. | Ensure that the device can install apps locally to the Applications directory. |
| 0x87D3012F, 0x87D30130, 0x87D30133, 0x87D30134, 0x87D30136, | The app couldn't be installed due to an internal error. Contact Intune support if the error persists. | Something went wrong while installing the app using Intune. Try installing the app manually or try creating a new macOS app profile containing the app. Contact Intune support if the error persists. |
| 0x87D30131, 0x87D30132 | The app couldn't be downloaded. Sync the device to retry installing the app. | Something went wrong while downloading the app. This may happen if the network is poor or the app size is large. |
| 0x87D30135 | The app couldn't be installed due to a device error. Sync the device to retry installing the app. | This could be due to insufficient disk space or the app could not be written to the folder. Ensure that the device can install apps to the Applications folder. |
| 0x87D3013A | The physical resources of this disk have been exhausted. | This could be due to the hard disk running out of space or binaries of the installation files being corrupt. Fix the Hard disk space and restart the Microsoft Intune Management Extension service and try again. |
