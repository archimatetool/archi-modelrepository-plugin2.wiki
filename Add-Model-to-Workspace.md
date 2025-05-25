This action adds an Archi model to the [Collaboration Workspace](Collaboration-Workspace).

When a model is added to the Collaboration Workspace the model file (`*.archimate`) is copied to a newly created repository folder which contains all of the necessary Git files required for version tracking and collaboration. Note that a *copy* is made of the original file. The folder location is as follows, where "XXXXXXXXXXXX" is a unique number:

`<user home>/Documents/Archi/repositories/XXXXXXXXXXXX`

Inside this folder is the model file renamed to `model.archimate` and a `.git` folder (which will be hidden unless you have hidden files visible).

At the same time an initial commit is made with the message "First Commit". This is the starting point for the model's history of changes.

> [!IMPORTANT] 
As a copy is made of the original file be sure to now work on the `model.archimate` version in the Collaboration Workspace rather than the original file.

