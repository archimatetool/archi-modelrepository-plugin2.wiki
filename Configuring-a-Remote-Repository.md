## Configuring a Remote Repository

An Archi model that has been added to the Collaboration Workspace also needs to be linked to an online Git repository so that local changes can be published (pushed) and refreshed (pulled). In order to implement this you need to create a blank online remote Git repository.

The following example uses GitHub.

1. Login to your GitHub account
2. Select "Repositories" and then "New Repository"
3. Configure the repository as required but with minimal extras. It doesn't need a license, a README file or a .gitignore file. It should probably be private.

Note the URL of the repository it can be HTTPS or SSH

https://github.com/Phillipus/testing.git
git@github.com:Phillipus/testing.git