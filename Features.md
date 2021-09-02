### [Faults for each module](https://github.com/cs321-fm/wiki/wiki/Faults)
- detection: how do we know a fault occured?
- respond: how to manage these faults?
- report: do these need to be reported? What is reported? To who?
- functions: what functions do we need?
- facilitation: what will other teams need to do to enable functionality?

### Reporting faults
- how do we let other modules know about issues?
- what information need to be send with each report?
- need to discuss program structure with other flight groups to determine
- if flight command & telem is the parent, can raise signals
  - enumerate signals as offset from SIGRTMIN(which is probly ~36)
    - SIGRTMIN is 32 on linux, 3 signals reserved (usually)
  - need to ensure signal count < SIGRTMAX(64 on linux)
  - leaves us with ~28 signals to work with
  - note **posix** or superset **os** library can be used in python for this functionality