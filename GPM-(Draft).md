# GPM

**NOTHING HERE IS FINAL**  
Game Package Manager is a CLI tool that will enable:

* Download of mod packages from stores.
* Installation of mod packages from stores or locally to a game.
* Uninstall mod packages.
* Package mods.
* Upload package mods for stores.
* Required dependencies will be handled by GPM

## CLI
| Command            | Usage                | Description                                                                     |
|--------------------|----------------------|---------------------------------------------------------------------------------|
| `add`              |                      | For downloading dependency from a repository or by providing a path locally.    |
| `remove`           |                      | Removes locally installed dependency.                                           |
| `list`             |                      | Lists available dependency.                                                     |
| `init`             |                      | Initialises a project for creating dependency.                                  |
| `start`            |                      | Starts the currently active project's game with selected dependencies installed.|
| `build`            |                      | Builds a project with metadata into a package.                                  |
| `publish`          |                      | Builds a project with metadata into a package then publishes to a store.        |
| `enable`           |                      | Enables a locally installed dependency.                                         |
| `disable`          |                      | Disables a currently enabled dependency locally.                                |
| `remote list`      |                      | Lists stores that are already installed.                                        |
| `remote add`       |                      | Adds a store to `remote list` via specifying URL.                               |
| `remote remove`    |                      | Removes a previously installed store specified by URL.                          |
| `search`           |                      | Queries packages from added remotes.                                           |
| `cache list`       |                      | Lists packages in the local package cache.                                      |
| `cache add`        |                      | Download and add a package to the local package cache.                          |
| `cache remove`     |                      | Delete's a package from the local package cache.                                |      
           
### Metadata
* TOML --> JSON.
* License will have a SPDX Expression 
* Basic metadata should be made through CLI when triggered by `build` or `publish`.
* Contains title and small description up to 250 Characters.
* Specified game listed in metadata?

### Remotes
* There will be a default source 
* Adding insecure remote connections could prove a security concern.
* allowlists and denylists will be implemented.
* Mods will be encrypted.
* Identifiers or priority for stores to address duplicate mods across repositories.

### Installation Strategies
* VFS 3 Categories.

### Nightly Releases
**Todo**

## GUI

**Nothing confirmed**
