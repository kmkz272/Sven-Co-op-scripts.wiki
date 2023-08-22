- Author: kmkz (e-mail: al_basualdo@hotmail.com )
- Description: this entity loads its state value from a file that can be used to be passed across diferents maps. 

### Keys

``targetname``
- "Name" Name of the entity. When triggered will switch on or off.

``netname``
- "global label" this label gives a name to be stored in the file. For now this need to be prefixed with global and add a
3 digit number that will differenciate it from other global vars. Example valid labels: global004,global523,global097.
if the label is named !reset it will initialize all the values to off.

``health``
- "global state" this will store the state (on/off) of the entity. 0 means off and 1 means on. You will need something
like a trigger_condition to compare with the data_global. 

``map_series``
- "map series" is important to add a value and it needs to be the same for all the maps involved.

---------------------------------------
