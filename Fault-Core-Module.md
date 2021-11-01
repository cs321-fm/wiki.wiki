### Overview
- The Fault Core (core.py) is spawned on boot by the OS
  - The system watchdog restarts the Fault Core if it fails
- Fault Core spawns other modules as Plugins (plugins.py)
  - It manages these plugins, capturing their error code, reporting the issue, and restarting them on failure
  - Plugins are spawned using a command line argument
    - Module may specify additional arguments to use based on previous failure to alter startup state
  - Any number of plugins may be managed at a time
  - State of plugins is logged to file (default /.state/state_log.json)
    - This is used to recover the system state if the fault core crashes

### core.py
- __init__ - initializes core, starting logger and registering all plugins
- debug - log passed debug message
- info - log passed info message
- async report_status - send a message with data to communications, informing them of an issue (a plugin crashed)
- register_plugin - register an initialized plugin for monitoring
- async run_plugin - start a plugin, wait till it crashes, and then report the crash
- async start - starts all registered plugins
- stop - shutdown the core, stopping all running plugins
- **program state:**
  - log_state - saves a json file with info on the plugins including which ones are currently running
  - clear_logs - deletes any files saved by 'log_state()' (for when program closes normally)
  - get_log - Returns a dict obtained from opening the last json log file created by log_state(), returns None if no logs exist

### plugin.py
- __init__ - initialize plugin, starting logger
- bool initialized - check if this plugin is ready to run, returns true if so
- debug - log passed debug message
- info - log passed info message
- int pid - get this PID of this plugin, returns PID if job exists and has not exited, -1 otherwise
- bool crashed - check if this plugin has crashed/exited
- async wait - wait for this plugin's job to end
- async int start - start/run this plugin as specified program and arguments, returns PID of existing or started process, -1 on failure to run
- async stop - stop this plugin

### plugins_loader.py
- load_plugins
  - load plugin data from plugins.json or file specified with command line argument 'plugin-path'
  - returns a list with this plugin data, which can be loaded by FaultCore