# Frequently Asked Questions

### What is Intuneomator?
Intuneomator is a Swift-based tool that simplifies the process of uploading and managing macOS applications in Microsoft Intune. It streamline macOS app packaging and upload to Microsoft Intune — with a little help from Installomator (https://github.com/Installomator/Installomator) under the hood.

### What are the prerequisites?
To use Intuneomator, you need:
Apple Silicon Mac running macOS 14.5 or later
Azure App Registration with appropriate permissions

### How do I set up authentication?
Intuneomator supports two authentication methods:  

 • Certificate-based authentication using a self-signed certificate  
or  
 • Client Secret based authentication.  

Detailed setup instructions are available in our documentation.

### Do all the Installomator labels work with Intuneomator?
Probably not. There are some label files that try to do really funky things. The ones that have some embedded installer tool that runs as a command line to complete the app installation come to mind here. Those will probably not work. If it is a standard Mac app delivered in a dmg, zip, tgz, pkg or some combination of those things, it will likely work just fine.

### Have all the Installomator labels been tested with Intuneomator?
There are almost 1000 labels now. No, they have not all been tested. If there is a label that is not working for you with Intuneomator, first make sure that the label works with Installomator or as a standalone installation. If that is working but it does not work with Intuneomator, open an issue and I can look at it.

If it is not working, then you can try to fix the label and submit a PR with the fix to the Installomator project. If you are not capable of fixing it on your own, open an issue on the Installomator project and possibly someone in the community can assist with the fix.

### How can I contribute to Intuneomator?
Contributions are welcome!  

You can:
- Submit pull requests  
- Report issues and bugs  
- Request new features  
      
Additionally, contributions to the [Installomator](https://github.com/Installomator/Installomator) project for new labels, or fixing broken labels will directly impact how Intuneomator handles software with Intune.