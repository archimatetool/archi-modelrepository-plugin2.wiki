## These are some of the known issues with coArchi2

### Can't publish a new branch to the remote with error "org.eclipse.jgit.api.errors.TransportException: Remote does not have refs/heads/branch available for fetch"
This is a regression in coArchi2 1.2.0. It will be fixed in 1.2.1

#### Merge handling is not fully implemented and can lead to conflicts
Merge and conflict handling is a work in progress.

#### When performing a "Publish" action there is a REJECTED_NONFASTFORWARD error
This means that there are changes on the remote server that need to be fetched before publishing. Make sure you do a "Refresh" first before "Publish".

