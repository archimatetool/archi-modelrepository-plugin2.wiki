## Import Remote Model to Workspace

This action imports a model from a remote server into the [Collaboration Workspace](Collaboration-Workspace). It is available from the main "Collaboration" menu or from the Collaboration Workspace.

> [!Important]
Ensure that you don't import a coArchi version 1 repository into coArchi 2. See [here](https://github.com/archimatetool/archi-modelrepository-plugin2/wiki/FAQ#are-repositories-created-with-coarchi-1-compatible-with-coarchi-2).

You need to ensure that an online repository has been configured beforehand. See [Configuring a Remote Repository](Configuring-a-Remote-Repository) for more details.

The action presents the following dialog:

<img src="https://github.com/user-attachments/assets/81dc8c4c-5b33-4bd9-a9f0-3be845cb540f" width="602" alt="Import Remote Model to Workspace" title="Import Remote Model to Workspace">

1. Enter the URL of the repository. If the URL is HTTPS you can enter the user name and password (or Personal Access Token) for the repository.
2. The "Store user name and password" checkbox can be checked if you wish to store these details. If you don't store them you will be prompted to enter them in other actions.
3. Click the "Import" button and the model will appear in the Collaboration Workspace panel if the connection was successful.

If the online repository contains an Archi model it is loaded and opened in the Models Tree.

If the online repository does not contain a model (blank repository) a new model is created locally and an initial commit is made and opened in the Models Tree.