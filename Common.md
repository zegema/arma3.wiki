### Common

***DOK_fnc_playSound***

Description : create a sound on an object that you can shutdown with DOK_fnc_stopSound

Args :
* Object
* Sound name
* Timeout (optional)
* Loop time (optional)

Return :
* Sound variable

Exemple :

`_sound = [player,"scuba_breath"] call DOK_fnc_playSound;`

`_sound = [player,"scuba_breath",2] call DOK_fnc_playSound;`

`_sound = [player,"scuba_breath",0,2] call DOK_fnc_playSound;`

***DOK_fnc_stopSound***

Shutdown a sound created by DOK_fnc_playSound

Args :

* Sound variable (return by DOK_fnc_playSound)
Return :

* Nothing

Exemple :

`_sound call DOK_fnc_stopSound;`