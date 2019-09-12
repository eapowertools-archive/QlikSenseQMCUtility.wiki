Toward the end of the QMC Utilities Installer, you may receive this error when it attempts to upload content to the QMC Content Library.

![qmculoginuploadfail](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/QMCULoginUploadFailure.png)

If you do, when QMC Utilities installer completes it may not be possible to access the tool through a web browser.

To resolve the issue, perform the following steps.

1. Open a browser and go to the Qlik Management Console.
2. Click on Content Libraries.

![2](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/QMCUUploadFail2.png)

3. Click on the Default content library.

![3](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/QMCUUploadFail3.png)

4. On the right side of the screen click on Contents.

![4](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/QMCUUploadFail4.png)

5. Click the upload button at the bottom of the screen.

![5](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/QMCUUploadFail5.png)

6. Click the browse button on the upload dialog and navigate to _%programfiles%\qlik\sense\eapowertools\qmcutilities\qmculogin.html_.  Select this file and click ok.  Click the upload button to add the file to the content library.

![6](https://github.com/eapowertools/QlikSenseQMCUtility/wiki/imgs/InstallScreens/QMCUUploadFail6.png)

After uploading the file, navigate your web browser to https://localhost:9945/qmcu/ to access QMC Utilities.