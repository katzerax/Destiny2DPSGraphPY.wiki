The backend/settings.ini file contains all of the configurations handled by the program. 

The file is divided into three sections:
- Interface
- AutoSave
- Graph

# Interface
Interface contains the following modifiable settings:
- theme  
`Default: Dark`  
`Options: Dark, Light`   
- log_mode  
`Default: App`  
`Options: App, Console, Both`  
- debug_mode  
`Default: False`  
`Options: True, False`
- dmg_prints  
`Default: False`  
`Options: True, False`

# Autosave
Autosave contains the following modifiable settings:
- enabled  
`Default: False`  
`Options: True, False`
- path  
`Default:`   
`Options: [save location, easier to set with program]` 

# Graph
Graph contains the following modifiable settings:
- title  
`Default: DPS Over Time`  
`Options: [Any Title]`
- xlabel  
`Default: Time (seconds)`  
`Options: [Any Label]`
- xlim  
`Default: 45`  
`Options: [integer in seconds measured]`
- ylabel  
`Default: DPS`  
`Options: [Any Label]`
- ylim  
`Default: 300000`  
`Options: [integer in damage per second per second]`
- initial_slots  
`Default: 1`  
`Options: [integer in initial shots]`
- colors  
`Default: random`  
`TODO: Options:` 