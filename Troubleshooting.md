Connecting to Git repositories is not always straightforward. There can be many factors involved - authentication, proxy settings, tokens, and so on. This page attempts to document some of the issues and offers some suggestions to solve them.

## Logging

coArchi maintains a dedicated log file of all coArchi related actions and errors. Log files are named `log-0.txt`, `log-1.txt` in ascending order with the most recent log file having the latest number. The log files are located in the `<user home>/Documents/Archi/repositories` folder. If you are reporting a bug or issue with coArchi please attach the latest log file (or the relevant parts of the log file).

## When using HTTPS a Personal Access Token may be required

Some Git hosting providers such as GitHub require the use of a Personal Access Token (PAT) for HTTPS authentication.

Here are some examples on how to create a PAT:

* https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token
* https://confluence.atlassian.com/bitbucketserver/http-access-tokens-939515499.html
* https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html

Make sure you use your username and your PAT as your password.

## TLS (SSL) Troubleshooting

Some Git repositories are hosted by servers that have certificates that the JRE (Java Runtime) used by Archi cannot verify. This is because the JRE certificate store does not have a complete certificate chain for these servers. This is the case when companies have issued their own certificates.

A temporary work around to see whether this might be the case is to disable certificate verification by editing the git config file, either globally or just for the local repository.  The global location is `<user home>/.gitconfig`, and the following settings will disable SSL verification:

```
[https]
    sslVerify = false
[http]
    sslVerify = false
```

## Error - "git-upload-pack not permitted on..."

This error message can occur for a number of reasons. Unfortunately, this message is not very helpful and is a general purpose message from JGit the Java Git library.

The error **"git-upload-pack not permitted on..."** typically occurs when using Git to access a remote repository, and it indicates that the server hosting the repository does not allow the `git-upload-pack` command to be executed. This command is essential for Git operations like `git clone`, `git fetch`, or `git pull`, as it enables the client to retrieve objects and references from the remote repository.

### Common Causes and Solutions
1. **Authentication/Authorization Issues**
   - **Cause**: You lack the necessary permissions to access the repository, or your credentials are incorrect.
   - **Solution**:
     - Verify your credentials (username, password, or SSH key) are correct.
     - Ensure you have read access to the repository. If it’s hosted on platforms like GitHub, GitLab, or Bitbucket, check your role (e.g., collaborator, member).
     - For SSH, confirm your public key is added to the hosting service.
     - If using HTTPS, try re-authenticating or generating a new personal access token (PAT) with appropriate scopes (e.g., `repo` for GitHub).

2. **Incorrect Repository URL**
   - **Cause**: The repository URL might be incorrect or point to a non-Git endpoint.
   - **Solution**:
     - Double-check the URL. For example, ensure it ends with `.git` (e.g., `https://github.com/user/repo.git`).
     - If using SSH, verify the format (e.g., `git@github.com:user/repo.git`).
     - Test the URL with `git ls-remote <repository-url>` to see if the server responds.

3. **Server-Side Restrictions**
   - **Cause**: Some Git servers (e.g., those behind proxies or custom setups) explicitly disable `git-upload-pack` for security or access control reasons.
   - **Solution**:
     - If you manage the server, check the Git configuration or proxy settings. For example, in Gitolite or custom Git servers, ensure `git-upload-pack` is enabled for the repository and user.
     - Contact the server administrator to confirm if there are restrictions or misconfigurations.
     - If using a service like Gerrit, ensure the repository is properly configured for Git protocol access.

4. **Firewall or Network Issues**
   - **Cause**: A firewall or network policy might be blocking Git commands.
   - **Solution**:
     - Verify network connectivity to the server using `ping` or `telnet` to the Git server’s port (e.g., 22 for SSH, 443 for HTTPS).
     - If on a corporate network, check with your IT team for proxy or firewall rules affecting Git operations.
     - Try switching between HTTPS and SSH protocols to bypass potential network blocks.

5. **Specific Hosting Service Issues**
   - **GitHub**: Ensure your PAT has the correct scopes and hasn’t expired. For private repositories, confirm you’re invited as a collaborator.
   - **GitLab**: Check project visibility (private, internal, public) and your access level (e.g., Developer, Maintainer).
   - **Bitbucket**: Verify app passwords or SSH keys are set up correctly.
   - **Custom Servers**: If using tools like Gitolite, ensure the repository is listed in the configuration file (e.g., `gitolite.conf`) with appropriate permissions (e.g., `R` for read).

6. **Client-Side Misconfiguration**
   - **Cause**: Your local Git configuration might be incorrect, such as a mismatched remote URL or proxy settings.
   - **Solution**:
     - Run `git remote -v` to check the configured remote URL and update it with `git remote set-url origin <correct-url>`.
     - Check for proxy settings with `git config --global --get-regexp http.*proxy`. Remove unnecessary proxies with `git config --global --unset http.proxy`.

### Some things to check

* Proxy configuration (if in use) - are the settings correct?
* Git server uses a self-signed certificate or one from a custom PKI (in such case the certificate must be manually added to the JVM's trust store)
* Access rights on the remote Git repository - check the user has access to the repository, branch or action
* Git platform access management based on user/password on the web frontend but requiring a token for repositories
* Git platform access management based on SSO on the web frontend but requiring a user/password or a token for repositories
* Possible issues related to MTU (Maximum Transmission Unit) when connecting via a VPN
* Enable SSO on my token (with a company account) - did you authorise the token against your SSO provider after you created it?
