## Sensor Collection
- invalid data
  - recovery: correcting -> replace data with error indicator?
    - ex. constant value which will always represent an error
  - reporting: let the sensor module know a sensor recorded bad data
    - this will have to be facilitated through command module?
  - functions: need to detect error, report error, and ~correct data
    - is_data_invalid(Data) #check if this data is valid
    - report_data(Data) #report that this piece of data is invalid
    - correct_data(Data) #"correct" this data
  - facilitation: 
## Machine Learning
## Flight Command & Telemetry
- communication loss
## Unsorted
- power loss (effects all modules)
