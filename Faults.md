## Sensor Collection
- invalid data
  - detection: read data as it's written, checking validity
  - recovery: correcting -> replace data with error indicator?
    - ex. constant value which will always represent an error
  - reporting: let the sensor module know a sensor recorded bad data
    - this will have to be facilitated through command module?
  - functions: need to detect error, report error, and ~correct data
    - is_data_invalid(Data) #check if this data is valid
    - report_data(Data) #report that this piece of data is invalid
    - correct_data(Data) #"correct" this data
  - facilitation: 
    - sensors: data must be accessible somehow
      - write to file for each sensor?
        - very easy to read lines of data from file
        - can never have data loss due to power loss, stored in NVM
## Machine Learning
## Flight Command & Telemetry
- communication loss
  - detection: send pings to base station, check is response exceeds timeout
  - recovery:
  - reporting:
  - functions: 
  - facilitation:
## Unsorted
- power loss (effects all modules)
  - recovery: external, hardware should boot when power is regained
    - store timestamp in NVM of last instance with power
  - reporting: command should be made aware on fault module start
  - functions: 
  - facilitation:
    - command will determine significance of power loss 
      - ex. missed communications(send/recieve)

<br><br><br>

##### _Template_
- fault name
  - detection:
  - recovery:
  - reporting:
  - functions:
  - facilitation: