## Publish Changes

This action allows you to share your changes with your colleagues by uploading them to the remote model repository. You need to ensure that a remote repository has been configured first. See [Configuring a Remote Repository](Configuring-a-Remote-Repository) for more details.

Technically the Publish process corresponds to a Git "push" operation.

The action performs these steps:

1. Checks that a remote repository has been set
2. Asks for a user name and password if the online repository is configured as HTTPS and these credentials are not stored
3. Publishes (pushes) updates for the current branch to the remote server

Note that if you have more than one branch you will need to switch to the branch and then publish it. Note that all tags are published to the remote regardless of the current branch.

> [!IMPORTANT]
You need to manually perform a [Refresh Model](Refresh-Model) action before a Publish action. The workflow of automatically refreshing before publishing was implemented in coArchi 1 but this hasn't yet been implemented in coArchi 2.