### Broken Installomator Label:
The most common issue will likely be a broken Installomator label. If your Intuneomator automation is having issues downloading a given software title, the first thing you can check is the label status in the Intuneomator GUI:

![Download Check](download-url-version-blank.png)
If the Download URL is blank then there is an issue with the Installomator label. [Testing the label](https://github.com/Installomator/Installomator/wiki/Using-Installomator) outside of Intuneomator would be a good next step.

You could try to fix it and then temporarily use a [custom label](Custom-Labels) until it is updated in the Installomator repo. If you are not able to fix the label, then you should report the issue to the [Installomator Issues](https://github.com/Installomator/Installomator/issues). Someone there might be able to help address the issue.

If you confirm that the label works outside of Intuneomator, then open an [Intuneomator issue](https://github.com/gilburns/Intuneomator/issues) here and we can see what is causing Intuneomator to fail. But if it doesn't work outside Intuneomator, it is not going just magically work inside of Intuneomator.

### Lost Graph API Connectivity after an upgrade
If you are using a Secret Key to connect to Graph/Entra/Intune in Intuneomator, there currently seems to be an issue with losing connectivity after an Intuneomator upgrade. This has to do with the access controls in the System Keychain where the secret key is saved. (trying to figure this one out.) If you experience this, the current solution is to simply [re-import](Settings-Configuration) the same existing Secret Key (no need to generate a new one) and then Intuneomator will be able to grant itself access to the key for the installed version of the daemon.

Alternatively, you can re-grant access in Keychain Access:

- Visit the Keychain Access application
- Search for **EntraIDSecret** in the System Keychain
  ![Keychain-Entra](images/keychain-access-entra.png)
- Open that item and look at the **Access Control**
  	![Keychain-Entra](images/keychain-access-add1.png)
- Click the **+** button and navigate to this location:
  '/Library/Application Support/Intuneomator/'
    	![Keychain-Entra](images/keychain-access-add2.png)
- Select the **IntuneomatorService**, then click **Add**:
    	![Keychain-Entra](images/keychain-access-add3.png)
- Click the **Save Changes** button to allow the new version of the service access to the Keychain item.