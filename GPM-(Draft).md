# GPM

**NOTHING HERE IS FINAL**  
Game Package Manager is a CLI tool that will enable:

* Download of mod packages from stores.
* Installation of mod packages from stores or locally to the game.
* Uninstall mod packages.
* Package mods.
* Upload package mods for stores.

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
| `remote add`       |                      | Adds a store to `store list` via specifying URL.                                |
| `remote remove`    |                      | Removes a previously installed store specified by URL.                          |
| `search`           |                      | Searches packages from added remotes.                                           |
| `cache list`       |                      | Lists packages in the local package cache.                                      |
| `cache add`        |                      | Download and add a package to the local package cache.                          |
| `cache remove`     |                      | Delete's a package from the local package cache.                                |      
           
### Metadata
* JSON Format.
* Metadata should be made through CLI when triggered by `build` or `publish`.
* Specified game listed in metadata?

###  

## GUI

**Nothing confirmed**
