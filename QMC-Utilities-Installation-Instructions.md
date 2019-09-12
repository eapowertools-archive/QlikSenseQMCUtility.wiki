# Download the [latest build here](https://s3.amazonaws.com/eapowertools/qmcutilities/QMCUtilities.exe).

### Installation
![1](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/1.png)    
1. Double click on the exe to launch the installer.

***

![2](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/2.png)    
2. Click Next to move past the Welcome screen.

***

![3](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/3.png)    
3. Confirm the path for installing the QMC Utilities.  Click Next.
***

![4](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/4.png)    
4. Read through the support statement and click Next.
***

![5](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/5.png)    
5. In the configuration screen, confirm the following:    
* The port for QMC Utilities to use.
* The Qlik Sense central node hostname.
* A checkbox for using a friendly hostname for accessing Qlik Sense.  
* The friendly name is typically a fully qualified domain name.  The common hostname is entered in the text box.

***

![6](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/6.png)    
6. If the checkbox for friendly hostname is checked, a certificate will need to be supplied to secure communication using https.  Certificates may be provided in pfx (with private key attached) or pem file format.  If a pfx file is selected from the file dialog, a passphrase to access the private key in the certificate will be required in the text box.

***

![7](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/7.png)    
7. If pem files will be used to present certificates for QMC Utilities, supply the path to the server certificate file and the server key file in the provided dialog boxes.  A passphrase is not required when using pem files.

Click the Next button to continue the installation.

***

![8](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/8.png)    
8. Click the Install button to begin the installation process.

***

![10](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/10.png)    
9. After files are laid down on the system, the configuration entered earlier will be added to QMC Utilities.  Click the Next button.

***

![11a](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/11a.png)    
10. The EA Powertools Service Dispatcher is a service that runs the QMC Utilities.  If other EA Powertools are installed, it's likely the Powertools Service Dispatcher already exists.  If this is the case, the Service Dispatcher will not attempt a reinstall.  Otherwise, the service entry for the service dispatcher will be added when the Next button is clicked.  If the service fails to add, refer to the document on manually adding the service dispatcher in this wiki.

***

![13](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/13.png)    
![14](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/14.png)    
11. At this point, the service dispatcher will be stopped and restarted to launch the QMC Utilities server.

***

![14a](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/14a.png)    
12. The last step of the install is the addition of a stub page for processing Qlik Sense authentication through QMC Utilities.  When the stub page is added successfully, the message above will appear.  If there is an issue, an error may appear.  In this case, it is necessary to add the login stub page manually.  Refer to the wiki page on adding the stub page manually.  Click the Next button.

***

![15](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/15.png)    
13. The install is now complete.  Click the finish button.

***

![16](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/16.png)    
14. Launch a browser and navigate to https://localhost:9945/qmcu/.  See the last trailing slash?  It's super important.  If you don't add it, accessing QMC Utilities will fail.

***