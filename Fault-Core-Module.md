### Overview
- The Fault Core (core.py) is spawned on boot by the OS
  - The system watchdog restarts the Fault Core if it fails
- Fault Core spawns other modules as Plugins (plugins.py)
  - It manages these plugins, capturing their error code, reporting the issue, and restarting them on failure
  - Plugins are spawned using a command line argument
    - Module may specify additional arguments to use based on previous failure to alter startup state
  - Any number of plugins may be spawned at a time

### core.py
- __init__ - initializes core, starting logger and registering all plugins
- debug - log passed debug message
- info - log passed info
- async report_status - send a message with data to communications, informing them of an issue (a plugin crashed)
- register_plugin - register an initialized plugin for monitoring
- async run_plugin - start a plugin, wait till it crashes, and then report the crash
- async start - starts all registered plugins
- stop - shutdown the core, stopping all running plugins

### plugin.py
