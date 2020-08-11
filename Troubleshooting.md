# Logs
Applesauce logs everything so that it is easy to troubleshoot what and where errors are occurring. All the main logs are kept in the `logs` folder (created on first startup).

* `discord.log` logs everything from modules, discordpy, Applesauce
* `guilds.log` main log for guild related things
* `plugins.log` main log for plugin related things
* `runtime.log` logs framework and command things
* `startup.log` logs bootup of framework tasks; initial loading of plugins, checks, etc

# Args
There are a pile of useful arguments to aid in debugging Applesauce. `python run.py -h`
```
usage: run.py [-h] [-c] [-d] [-l] [-o] [-p]

Applesauce - modular Discord bot framework based on discord.py

optional arguments:
  -h, --help        show this help message and exit
  -c, -skipchecks   skips startup checks
  -d, -debug        prints more debug information in logs
  -l, -skipclear    skips clearing logs on startup
  -o, -outputlog    outputs startup.log to console
  -p, -skipplugins  skips the loading of all plugins
```


