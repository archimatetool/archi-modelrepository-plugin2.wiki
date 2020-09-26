### Intro

These are notes to me for updating the JGit libraries.

### Where to get them

#### Method 1 - Install JGit in Eclipse itself

Also get the JGit Source code from the update site:

https://download.eclipse.org/egit/updates/

Then in the Eclipse installation find the various "jgit" features and look for their dependent plug-ins.

#### Method 2 - Download the artefacts

Download from here - https://wiki.eclipse.org/EGit/FAQ#Where_can_I_find_older_releases_of_EGit.3F

Choose "download p2 repository"

Unzip. 

Unpack the relevant jars in "features" to look for dependencies.

The plug-in jars are in "plugins"

### Features

For JGit 5.9 the interesting Eclipse Features are:

```
org.eclipse.jgit_5.9.0.202009080501-r
org.eclipse.jgit.ssh.jsch_5.9.0.202009080501-r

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



### Links

https://www.eclipse.org/jgit/download/

https://wiki.eclipse.org/EGit/FAQ#Where_can_I_find_older_releases_of_EGit.3F