# A next-generation control scheme for the **LAST** project

The **LAST** project includes 24 computers that control 12 astronomical **LAST** **_Units_** deployed at Neot Smadar in the Southern Negev.

## The **LAST** components
Each **LAST** **_Unit_** includes:
* A mount control unit with one motor controller per mount axis
* Two IP-controlled power switching units
* Two computers, each controlling:
  * Two astronomical cameras
  * Two motorized focusers

There is one control computer (**_last0_**) in charge of:
* The enclosure
* The weather stations **Change: we need a single weather computer for site - until its ready it will be physically on last0**
* Central database

## What's all this about?
This wiki suggests a distributed control scheme where software either on **_last0_** (or any machine with access to the **LAST** network) will have RESTful API control of the various components.
