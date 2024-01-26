# **Accenture SFMC DevTools** | Visual Studio Code Extension

Accenture SFMC DevTools VS Code Extension was built to simplify the command execution for [Accenture SFMC DevTools](https://github.com/Accenture/sfmc-devtools-vscode), offering a more intuitive interface that streamlines the process of retrieving and deploying Marketing Cloud assets, configuration and code across various Business Units and instances. This tool eliminates the necessity of manual command line input (CLI), making your workflow more efficient and user-friendly.



### How to use the sfmc devtools vscode extension ?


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
