## Configuring a Remote Repository

An Archi model that has been added to the Collaboration Workspace also needs to be linked to an online Git repository so that local changes can be published (pushed) and refreshed (pulled). In order to implement this you need to create a blank online remote Git repository.

The following example uses GitHub.

1. Login to your GitHub account
2. Select "Repositories" and then "New Repository"
3. Configure the repository as required but with no additional files or commits. Don't add a README file, a .gitignore file, a licence file or similar.
> [!Important]
The repository needs to be completely bare otherwise an error publishing will occur.
4. Ensure that the default branch is named "main"
5. Copy the URL of the repository. It can be HTTPS or SSH. For example:

```
HTTPS - https://github.com/YourAccount/repo.git
SSH -   git@github.com:YourAccount/repo.git
```

## Using the Remote Repository

Once configured the remote repository location can be used when adding an existing model to the workspace and publishing it. See  [Add Model to Workspace](Add-Model-to-Workspace) for more details.

Or it can be added to a model's configuration that has already been added to the workspace but has not had an online repository set. To do this:

1. Select the repository in the Collaboration Workspace and ensure the Properties panel is open.
1. Add the URL to the URL field of the "Repository" tab in the Properties panel
1. Ensure that the correct authentication details are set in the "Authentication" tab in the Properties panel

See [Repository Properties](Repository-Properties) for more details on setting these properties.

Once the remote repository has been correctly configured you can perform actions such as "Refresh" and "Publish".

> [!Important]
When adding a remote repository URL make sure it matches the local model. A model that you created and added to the Collaboration Workspace should be set to a blank remote repository, not a remote repository containing a different model.

## Configuring a Remote Repository in a Local File Location
If you like you can create a remote repository on the local file system for testing purposes. This requires that you have Git installed.

1. From the terminal type in `git init /pathto/localrepo --bare -b main`. This will create a "bare" repository at `/pathto/localrepo`.
2. Enter the location `/pathto/localrepo` into the URL field of the "Repository" tab in the Properties panel
3. Now you can Publish your local repository to this repository 