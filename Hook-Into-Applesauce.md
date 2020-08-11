# Checks
Applesauce has some very import checks which can be access by `from utils.checks import is_guild_enabled` or whatever other check you want to import.

* `@is_guild_enabled` - Makes the command only usable if the guild is enabled

# Database
The framework is built around a MongoDB database, because of this you can hook into the database to store information and also grab stored information. `from utils.database.actions import connect` also going to need to `import pymongo`

* `connect()` - Connects to the main MongoDB database using credentials that are in the `config.ini`. Returns the client
* `connectC(user: str, password: str, host: str, database: str)` - Manually connect to a MongoDB database. Returns the client
* `isConnected(client: MongoClient)` - Checks if you are actually connected to database. Returns bool

For pymongo help I suggest:
* https://pymongo.readthedocs.io/
* https://www.w3schools.com/python/python_mongodb_getstarted.asp

# Config
Some quick functions for read/writing to INI/JSON/TXT files. `from utils.config import readINI`

#### INI
* `readINI(filename: str)` - Reads an INI file and returns it.
* `dumpINI(write)` - Writes to an INI file.

#### JSON
* `readJSON(filename: str)` - Reads a JSON file and returns it.
* `dumpJSON(filename: str, data)` - Dumps JSON back into file.

#### TXT
* `readTXT(filename: str)` - Returns `.read()` of TXT file.

# Logging
Applesauce has default logs, but there is also a way to hook into it and create a new custom log. `from utils.logger import setup_logger`
* `setup_logger(name, log_file, level=logging.DEBUG, logFormat=formatter)` - Returns the logger from `logging` that can then be stored in a variable and used for logging.

Default formatter is `logging.Formatter("%(asctime)s %(levelname)s %(message)s (%(pathname)s - %(funcName)s - %(lineno)d)")`