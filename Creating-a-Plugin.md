# Creating the Plugin

In order for Applesauce to be able to import a plugin, it must be laid out in the following way.

Each plugin must be stored in its own folder within the main plugins folder. This main plugins folder is by default `plugins` (can be changed in the `config.ini`). The name of your folder is what is going to be used as the main ID for the plugin, so make sure it is a _simple_ yet _descriptive_ and _unique_ name.

Inside your plugins folder you will need three things; `__init__.py`, `plugininfo.py`, and a third file containing a cog for the plugin (using `firstcog.py` as example).

This will look like:
```
plugins
    descriptivepluginname
        __init__.py
        firstcog.py
        plugininfo.py
```

### `plugininfo.py`
This contains the main information about the plugin. Paste the following in it and than edit it for your specific plugin.

```
### PLUGIN INFO ###
PLUGIN_NAME = "Plugin Name"
COG_NAMES = ["ListOfCogs"]
VERSION = 0.1
AUTHOR = "My Name"
DESCRIPTION = "This is a plugin that does useful things"
LOAD_ON_START = True
REQUIRED = False
HIDDEN = False
```

* `COG_NAMES` - List the mains of each cog that is contained in this plugin. (i.e. `COG_NAMES = ["MyFirstCog", "MySecondCog"]`)
* `LOAD_ON_START` - Weather the plugin is to be loaded on bot startup or not
* `REQUIRED` - If the plugin is required in order for the bot to run. If this is `True` and the plugin fails to load, then the bot will not start.
* `HIDDEN` - This hides the plugin from non-owners. Useful for background task or owner only plugins.

### `__init__.py`
When your plugin is loaded, this is the file it looks to for how to add the cogs for the plugin and set it up. In our single cog example, it should look like:
```
from .firstcog import FirstCog

def setup(bot):
    """
    Setup when registering plugin
    """

    bot.add_cog(FirstCog(bot))
```
The `setup(bot)` can be modified to add more cogs or other steps needed to initially setup the plugin.

### `firstcog.py`
This contains a cog which will be used for the plugin. This is just a standard discord.py cog.
```
import discord
from discord.ext import commands

class FirstCog(commands.Cog):
    """
    My first cog
    """
    def __init__(self, bot):
        self.bot = bot
```

# Hook Into Applesauce
## Checks
Applesauce has some very import checks which can be access by `from utils.checks import is_guild_enabled` or whatever other check you want to import.

* `@is_guild_enabled` - Makes the command only usable if the guild is enabled

## Database
The framework is built around a MongoDB database, because of this you can hook into the database to store information and also grab stored information. `from utils.database.actions import connect`

* `connect()` - Connects to the main MongoDB database using credentials that are in the `config.ini`. Returns the client
* `connectC(user: str, password: str, host: str, database: str)` - Manually connect to a MongoDB database. Returns the client

## Read Configs
Some quick functions for read/writing to INI/JSON/TXT files. `from utils.config import readINI`

#### INI
* `readINI(filename: str)` - Reads an INI file and returns it.
* `dumpINI(write)` - Writes to an INI file.

#### JSON
* `readJSON(filename: str)` - Reads a JSON file and returns it.
* `dumpJSON(filename: str, data)` - Dumps JSON back into file.

#### TXT
* `readTXT(filename: str)` - Returns `.read()` of TXT file.

## Logging
Applesauce has default logs, but there is also a way to hook into it and create a new custom log.