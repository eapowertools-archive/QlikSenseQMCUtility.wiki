#Installing QMC Utilities

To install QMC Utilities follow the instructions below.

1. Double click on the QMCUtilities.exe file you downloaded before reading this file.  Oh, you haven't downloaded the installer yet?  Get the file **[HERE](https://s3.amazonaws.com/eapowertools/qmcutilities/QMCUtilities.exe)**.

	![1](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/1.png)

2. The installer splash screen appears.  Click the Next button to continue.

	![2](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/2.png)

3. The QMC Utilities installer will search for the Qlik Sense installation folder.  If it finds the folder, it will automatically populate the path to the EAPowertools folder that will be created to store the program files for QMC Utilities.  If the Qlik Sense server path is not found, the install will prompt for a path to install files to.  Once a proper path is supplied, click the Next button.

	![3](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/3.png)

4. The QMC Utilities support statement is a good read.  It describes what EA Power Tools are, how they are provided, and who supports them.  In addition, there are some links to copy and paste to get more information.  Click Next to continue.

	![4](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/4.png)

5. If QMC Utilities is being installed for the first time, the configuration screen needs to be filled out.  **_Note: If QMC Utilities 1.0.0.3 or later is installed, this screen will be populated with a checkbox that will be marked indicating the existing configuration will be used.  This document assumes a fresh installation of QMC Utilities is being performed._**

	![5](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/5.png)

	-**QMC Utilities port**: The tcp port for which QMC Utilities will run.
    
	-**Qlik Sense Central Node hostname**: This is the hostname entered during Qlik Sense installation.  If the hostname cannot be found, it will need to be added manually into this field.    
	_Note: QMC Utilities is intended to be installed on a Qlik Sense server.  If QMC Utilities is not installed on a Qlik Sense server, it may not work properly because the Qlik Sense generated certificates are required for many of the operations performed in the power tool._

	-**Different hostname checkbox**: Check this box if users will access QMC Utilities with a different hostname than the one supplied during Qlik Sense server installation.  For example if QMC Utilities will be accessed externally (not remote desktop, but through a browser on another machine), check this box and supply the common hostname users will access QMC Utilities with.  Commonly, this will be a fully qualified domain hostname used to connect to the Qlik Sense server as well.

	-**Common hostname**: if the different hostname checkbox is checked, enter the common hostname that will be used to connect to QMC Utilities from outside the local server.    
	_Note: Use of a common hostname requires a certificate to run QMC Utilities because QMC Utilities uses https only._

	After filling out the appropriate information, click the Next button to continue.  

6. If the different hostname checkbox is checked and the common hostname textbox is filled out, the certificates screen will appear prompting for the certificate to use to secure the QMC Utilities web server.

	#####Using a pfx file
	![6](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/6.png)

	The certificate file location screen accepts pfx or pem file certificates.  PFX files have a private key attached to them, and typically have a passphrase to unlock the private key in the file.  

	If using a pfx file, browse for the file and then add the passphrase. Click the Next button to continue.

	#####Using pem files
	![7](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/7.png)

	If a pem file is selected for the certificate, a second file browser will appear to supply the private key file for the certificate.  Once both files are supplied, click the Next button to continue.

	**_Note: Before supplying the paths to certificate files, place them in a safe file location (not the desktop).  The installer does not copy the files to another location, it takes their file location and applies that to a configuration file used by the QMC Utilities web server._**

7. Now that all of the configuration is out of the way, it's time to install QMC Utilities!  Click the Next button to begin the install.

	![8](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/8.png)

8. When installing the QMC Utilities program files completes, the Create config.js file dialog appears.  This window communicates where all the configuration information supplied earlier is going.  Click the Next button to continue.

	![10](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/10.png)

9. The next screen is for the EA Powertools Service Dispatcher.  This is the Windows service that launches all EA Powertools.  If the EA Powertools Service Dispatcher is not installed, the installer will request an account and password to be supplied to run the service.

	![11](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/11.png)

	Please enter a user name in **domain\userid** format and a valid password.  Click Next to continue.

	![12](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/12.png)

10. The EA Powertools Service Dispatcher will be installed and started.  Click the Ok button to confirm the message box.

	![14](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/14.png)

11. The installer is finished.  Click the Finish button to close the installer.

	![15](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/15.png)

###Time to Launch!
To launch QMC Utilities, open a browser and enter **https://localhost:9945/qmcu/** if on the local server, or **https://server.example.com:9945/qmcu/** (where server.example.com is a fully qualified domain hostname).  Click on Hello World to review the version of QMC Utilities.  Click the other utilities for supreme awesome!


![16](https://s3.amazonaws.com/eapowertools/qmcutilities/InstallScreens/16.png)
