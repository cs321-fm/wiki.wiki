# Fault Management User Docs
TLDR; this is a watchdog, point it to a json file describing your part of the project (see below)
## How to use this
This `.whl` is something you pip install and it automagically restarts your code. To accomplish this you only need to provide it a `json` file with a couple pieces of information.

### Things you need for this to actually work:
- python3 & python3-pip
- run on *nix (WSL works more than fine, so will macos or docker etc.), don't be weird and try to use windows

### What goes in the `plugin.json`
an array of dicts that contain a `name` and a `command` tag, both of which are strings
```json
[
    {
        "name": "machine learning",
        "command": "./detect <args>"
    }
]
```

### HOWTO
```bash
$ pip3 install fm*.whl
$ echo "[{\"name\": \"command and telemetry\", \"command\": \"python3 sample.py\"}]" | tee plugin.json # this just one lines a simple version of above
[{"name": "command and telemetry", "command": "python3 sample.py"}]
$ python3 -m fm --plugin-path=plugin.json
2021-10-18 20:37:56 lockbox-nb PluginsLoader[4849] INFO Loading Plugin - Name: command and telemetry Command: python3 sample.py
2021-10-18 20:37:56 lockbox-nb fm-plugin: command and telemetry[4849] DEBUG Initialized plugin command and telemetry
2021-10-18 20:37:56 lockbox-nb FaultCore[4849] DEBUG registered plugin command and telemetry
2021-10-18 20:37:56 lockbox-nb FaultCore[4849] DEBUG Initialized FaultCore
2021-10-18 20:37:56 lockbox-nb FaultCore[4849] INFO Starting all subsystems
2021-10-18 20:37:56 lockbox-nb fm-plugin: command and telemetry[4849] DEBUG starting prog: python3, args: ['sample.py']
```

### How do I stop it?
Ctrl+C