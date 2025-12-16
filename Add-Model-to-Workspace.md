This action adds an Archi model to the [Collaboration Workspace](Collaboration-Workspace). The action is disabled if the model is already set up for collaboration.

This action is used when the Archi model has not yet been published to an online repository. You may need to configure an online repository beforehand. See [Configuring a Remote Repository](Configuring-a-Remote-Repository) for more details.

### Add a model to the Collaboration Workspace

1. Select a model in the Models Tree so it has the focus
2. From the main or right-click context "Collaboration" menu select "Add Model to Workspace..."
3. A dialog will open:

<img src="https://github.com/user-attachments/assets/861093c6-4391-4182-9780-7752062288a1" width="602" alt="Archi Dialog" title="Archi Dialog">

4. If an online repository has already been configured enter its URL here. IMPORTANT - the online repository must be an empty repository! If it isn't empty you will get an error.
5. If the URL is HTTPS you can enter the user name and password (or Personal Access Token) for the repository. If not, leave these fields blank and you can set them later. The "Store user name and password" checkbox can be checked if you wish to store these details. If you don't store them you will be prompted to enter them in other actions.
6. Click the "Add" button
7. The model will now appear in the Collaboration Workspace panel

<img src="https://github.com/user-attachments/assets/9d22128c-ad3d-4d93-bde8-db4b1ae0a299" width="250" alt="Workspace" title="Workspace">

8. An initial commit is made and visible in the Change History panel:

<img src="https://github.com/user-attachments/assets/fc597898-cf38-4d96-9163-77332b82e7cc" width="774" alt="Change History 2" title="Change History 2">

## Details

When a model is added to the Collaboration Workspace the model file (`*.archimate`) is copied to a newly created repository folder which contains all of the necessary Git files required for version tracking and collaboration. Note that a *copy* is made of the original file. The folder location is as follows, where "XXXXXXXXXXXX" is a unique number:

`<user home>/Documents/Archi/repositories/XXXXXXXXXXXX`

Inside this folder is the model file renamed to `model.archimate` and a `.git` folder (which will be hidden unless you have hidden files visible).

At the same time an initial commit is made with the message "First Commit". This is the starting point for the model's history of changes.

> [!IMPORTANT] 
As a copy is made of the original file be sure to now work on the `model.archimate` version in the Collaboration Workspace rather than the original file.

