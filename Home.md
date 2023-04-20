Welcome to the mm-plugins wiki!

# About
This repository is for the custom Modmail plugins for `Seele Bot` in Seele Mains Honkai Star Rail.

## Branches
There are two branches for this repository, one is `main` to install the plugins and the other `playground` for testing purposes.
## Folder Structure
The repository follows this folder structure in order for the plugin commands to work:
```
root:
    plugin_name:
        ..
        plugin_name.py
        requirements.txt [optional]
    plugin_name:
        ..
        plugin_name.py
        requirements.txt [optional]
```

Current Example:
```
root:
    createcmd:
        ..
        createcmd.py
    welcome:
        ..
        welcome.py
```
# Plugin Installation
```
?plugin add Meliodas245/mm-plugins/<plugin name>
```
## Update
```
?plugin update Meliodas245/mm-plugins/<plugin name>
```
## Remove
```
?plugin remove Meliodas245/mm-plugins/<plugin name>
```

