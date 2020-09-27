### Intro

These are notes to me for updating the JGit libraries.

### Where to get them

#### Method 1 - Install JGit in Eclipse itself

Also get the JGit Source code from the update site:

https://download.eclipse.org/egit/updates/

Then in the Eclipse installation find the various "jgit" features and look for their dependent plug-in jars.

#### Method 2 - Download the artefacts

Download from here - https://wiki.eclipse.org/EGit/FAQ#Where_can_I_find_older_releases_of_EGit.3F

Choose "download p2 repository"

Unzip. 

Unpack the relevant jars in the "features" folder to look for the dependencies in the `feature.xml` files.

The plug-in jars are in the "plugins" folder.

### Features

For JGit 5.9 the interesting Eclipse Features for us are:

```
org.eclipse.jgit_5.9.0.202009080501-r
org.eclipse.jgit.ssh.jsch_5.9.0.202009080501-r
org.eclipse.jgit.source_5.9.0.202009080501-r
```

Others are:

```
org.eclipse.jgit.gpg.bc_5.9.0.202009080501-r             -- Bouncy Castle Encryption for signed commits
org.eclipse.jgit.http.apache_5.9.0.202009080501-r        -- Apache HTTP implementation
org.eclipse.jgit.ssh.apache_5.9.0.202009080501-r         -- Apache SSHD implementation
```

This is `feature.xml` from feature `org.eclipse.jgit_5.9.0.202009080501-r`

```
   <plugin
         id="org.eclipse.jgit"
         download-size="2778"
         install-size="5748"
         version="5.9.0.202009080501-r"
         unpack="false"/>

   <plugin
         id="org.eclipse.jgit.archive"
         download-size="24"
         install-size="49"
         version="5.9.0.202009080501-r"
         unpack="false"/>

   <plugin
         id="javaewah"
         download-size="180"
         install-size="350"
         version="1.1.7.v20200107-0831"
         unpack="false"/>

   <plugin
         id="org.apache.commons.compress"
         download-size="639"
         install-size="1239"
         version="1.19.0.v20200106-2343"
         unpack="false"/>

   <plugin
         id="org.slf4j.api"
         download-size="36"
         install-size="64"
         version="1.7.2.v20121108-1250"
         unpack="false"/>
```

### coArchi requirements

These are the jars we need for coArchi:

```
com.jcraft.jsch_0.1.55.v20190404-1902.jar                     -- For SSH
com.jcraft.jzlib_1.1.1.v201205102305.jar                      -- Don't know if needed
javaewah_1.1.7.v20200107-0831.jar                             -- For JGit's Garbage Collection
org.eclipse.jgit.source_5.9.0.202009080501-r.jar              -- JGit Source code
org.eclipse.jgit.ssh.jsch.source_5.9.0.202009080501-r.jar     -- JSch Source code
org.eclipse.jgit.ssh.jsch_5.9.0.202009080501-r.jar            -- For SSH
org.eclipse.jgit_5.9.0.202009080501-r.jar                     -- JGit
org.slf4j.api_1.7.2.v20121108-1250.jar                        -- Logging
```

#### Logging Issues

But we also need the following jar to stop `slfj` logging a message to the console:

```
slf4j-simple-1.7.30.jar
```

This is the message that gets logged without it:

```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
```

But be careful when adding this jar to the `MANIFEST.MF` file's `Runtime -> Classpath`. When a jar is added to the `Classpath` section Eclipse also adds it to the compile time `.classpath` file:

`<classpathentry exported="true" kind="lib" path="lib/slf4j-simple-1.7.30.jar"/>`

Then we get this message error:

```
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [bundleresource://58.fwk1725112103:9/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [bundleresource://58.fwk1725112103:18/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.slf4j.impl.SimpleLoggerFactory]
```

So remove this entry from the `.classpath` file:

`<classpathentry exported="true" kind="lib" path="lib/slf4j-simple-1.7.30.jar"/>`

### Other jars not used

These jars from the JGit feature are not used in coArchi:

```
org.apache.commons.compress_1.19.0.v20200106-2343.jar      -- Used by org.eclipse.jgit.archive
org.eclipse.jgit.archive_5.9.0.202009080501-r.jar          -- Used for compression in JGit's `ArchiveCommand`
```

Those two are not needed unless you use JGit's `ArchiveCommand` for creating archives of the git tree ([example](https://archive.eclipse.org/jgit/site/4.8.0.201706111038-r/apidocs/org/eclipse/jgit/api/ArchiveCommand.html)).

### Links

https://www.eclipse.org/jgit/download/

https://wiki.eclipse.org/EGit/FAQ#Where_can_I_find_older_releases_of_EGit.3F