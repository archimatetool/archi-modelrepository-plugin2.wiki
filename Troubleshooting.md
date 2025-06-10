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

## Error Messages

### "git-upload-pack not permitted on..."

This error message can occur for a number of reasons. Unfortunately, this message is not very helpful and is a general purpose message from JGit the Java Git library.

Some things to check:

* Proxy configuration (if in use) - are the settings correct?
* Git server uses a self-signed certificate or one from a custom PKI (in such case the certificate must be manually added to the JVM's trust store)
* Access rights on the remote Git repository - check the user has access to the repository, branch or action
* Git platform access management based on user/password on the web frontend but requiring a token for repositories
* Git platform access management based on SSO on the web frontend but requiring a user/password or a token for repositories
* Possible issues related to MTU (Maximum Transmission Unit) when connecting via a VPN
* Enable SSO on my token (with a company account) - did you authorise the token against your SSO provider after you created it?
