## Command Line Interface (ACLI)

> [!Important]
coArchi2 supports some CLI options. These are experimental and are likely to change.

For general information about the ACLI please read [this](https://github.com/archimatetool/archi/wiki/Archi-Command-Line-Interface).

### Options (experimental)
The CLI options in coArchi2 are:

`--modelrepository2.cloneModel <url>`  
Clone a model from the remote `<url>` to the folder `<path>` set in option `--modelrepository2.modelFolder`

`--modelrepository2.loadModel`  
Load a model from the local repository in the `<path>` set in option `modelrepository2.modelFolder`

`--modelrepository2.pushModel`  
Push a model in the folder `<path>` set in option `modelrepository2.modelFolder` to the remote repository

`--modelrepository2.modelFolder <path>`  
Set the model repository folder at `<path>`

`--modelrepository2.passFile <password file>`  
Path to a file containing the HTTP login password or the password to the SSH identity file

`--modelrepository2.identityFile <identity file>`  
Path to SSH identity file. Used with SSH protocol.

`--modelrepository2.userName <userName>`  
Online repository login user name. Used with HTTP protocol.

| Option  | Description |
| ------------- | ------------- |
| --modelrepository2.cloneModel `<url>` | Clone a model from the remote `<url>` to the folder `<path>` set in option `modelrepository2.modelFolder` |
| --modelrepository2.loadModel | Load a model from the local repository in the `<path>` set in option `modelrepository2.modelFolder` |
| --modelrepository2.pushModel | Push a model in the folder `<path>` set in option `modelrepository2.modelFolder` to the remote repository |
| --modelrepository2.modelFolder `<path>` | Set the model repository folder at `<path>` |
| --modelrepository2.passFile `<password file>` | Path to a file containing the HTTP login password or the password to the SSH identity file |
| --modelrepository2.identityFile `<identity file>` | Path to SSH identity file. Used with SSH protocol. |
| --modelrepository2.userName `<userName>` | Online repository login user name. Used with HTTP protocol. |

### Examples (should all be on one line):

#### Clone an online coArchi2 repository
```
Archi -application com.archimatetool.commandline.app -consoleLog -nosplash
--modelrepository2.cloneModel "https://github.com/somewhere/somerepo.git"
--modelrepository2.modelFolder "pathTo/localFolder"
--modelrepository2.userName "MyName"
--modelrepository2.passFile "pathTo/password.txt"
```

#### Load a local coArchi2 repository and set the model to the Current Model
```
Archi -application com.archimatetool.commandline.app -consoleLog -nosplash
--modelrepository2.loadModel
--modelrepository2.modelFolder "pathTo/localFolder"
```

#### Push a local coArchi2 repository to its remote repository
```
Archi -application com.archimatetool.commandline.app -consoleLog -nosplash
--modelrepository2.pushModel
--modelrepository2.modelFolder "pathTo/localFolder"
--modelrepository2.userName "MyName"
--modelrepository2.passFile "pathTo/password.txt"
```

#### Combine two options - clone and load
```
Archi -application com.archimatetool.commandline.app -consoleLog -nosplash
--modelrepository2.cloneModel "https://github.com/somewhere/somerepo.git"
--modelrepository2.loadModel
--modelrepository2.modelFolder "pathTo/localFolder"
--modelrepository2.userName "MyName"
--modelrepository2.passFile "pathTo/password.txt"
```