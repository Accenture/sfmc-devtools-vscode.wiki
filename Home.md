# SFMC DevTools VSCODE Extension

Accenture SFMC (Salesforce Marketing Cloud) DevTools vscode extension was created in order to support the user interaction with [SFMC DevTools](https://github.com/Accenture/sfmc-devtools).

**In Testing phase**

## How to install the testing version of sfmc devtools vscode extension ?

* Get the [sfmc-devtools-vscode-0.0.1.vsix](https://github.com/Accenture/sfmc-devtools-vscode/blob/418dff4f0f81bc5899f0860304465b4103474014/sfmc-devtools-vscode-0.0.1.vsix) file

* In Vscode go to Extensions section:

![image](https://user-images.githubusercontent.com/66126240/235625640-0d2d0a82-ab59-4591-bc9a-ab267452e561.png)


* Click on the three dots "..." (Views and More Actions) at the top right of the Extensions bar

![image](https://user-images.githubusercontent.com/66126240/235628490-4c67e752-5ef5-4f34-a557-e8ea8a99adaa.png)


* Click on Install from VSIX and select the sfmc-devtools-vscode-extension-0.0.1.vsix file that should be stored in your laptop

![image](https://user-images.githubusercontent.com/66126240/235629037-dcce283f-1964-45b0-80da-7340593c9c3b.png)


* Wait until the extension completes its installation. After the extension is installed reopen vscode in a project where devtools is initiated. 
To initiate DevTools Extension click on `Ctrl+Shift+P` at type at the box on top "SFMC DevTools: Initialize Extension". Hit Enter.

![image](https://github.com/Accenture/sfmc-devtools-vscode/assets/66126240/9b7db165-04c8-4923-84c2-15be7814aa04)


* Check if the options DT:Credentials/BU and DT:Commands show up in the status bar and when right clicking on the retrieve/deploy folder you should be able to see  "DT:Retrieve" or "DT:Deploy"

![image](https://user-images.githubusercontent.com/66126240/235632722-ad52c928-0a7a-454a-87a2-545174d4ab92.png)

![image](https://user-images.githubusercontent.com/66126240/235632913-db9fe2f1-a8aa-4d7a-8341-3939017677ca.png)

## How to use the sfmc devtools vscode extension ?


Currently the extension only allows two mcdev commands: **Retrieve** and **Deploy**.

You can retrieve or deploy from your MC instance using DevTools in your VScode using two ways, via status bar command or right click menu.

### Retrieve / Deploy using Right Click Menu

When you mouse right click on the retrieve/deploy folder as well as and their subfolders an option called DT:Retrieve/DT:Deploy should be visible.

Depending on the folder you select the retrieve/deploy command will consider different parameters: For example, if you retrieve (DT:Retrieve) by clicling on:
* retrieve folder: A prompt to select one or more metadata types should show up. The extension will retrieve the metadata types selected for all the credentials configured and all the business units. Error message will be displayed for the business unit without access.
* retrieve > credential folder: A prompt to select one or more metadata types should show up. The extension will retrieve the metadata types selected for all the business units in the credential. Error message will be displayed for the business unit without access.
* retrieve > credential > business unit folder: A prompt to select one or more metadata types should show up. The extension will retrieve the metadata types selected for that business unit.
* retrieve > credential > business unit > metadata type folder: The extension will automatically call the command for the metadata type selected for the specific business unit/credential
* retrieve > credential > business unit > metadata type > file: The extension will automatically call the command for the selected file.

### Retrieve / Deploy using Status Bar Command:

It is also possible to Retrieve/Deploy using the commands DT:Credential/BU DT:Command at the vscode status bar. In order to do it you should:

* First select the credential and business unit you want to retrieve/deploy by click on DT:Credential/BU
* Click on DT:Command and select the command type (** only available: Standard **) and select the devtools command Retrieve or Deploy. It will next prompt you to select all the metadata types you wish to retrieve/deploy.