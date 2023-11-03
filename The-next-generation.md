This wiki accompanies a new **LAST **device control architecture design and implementation.

# Entities
* _Unit-control_ machines: each of the **_last01[ew]_** .. **_last12[ew]_** computers
* _Last-controll_ machines: either **_last0_** or any other machine with access to the **LAST** network
* _Unit-API_ process: One _Python_ process per _unit-control_ machine serving [Unit REST Api](the_unit_rest_api) over the network
* _UnitGroup_ process: A _Python_ process on a machine that remotely controls a set of _unit-control_ machines by serving [UnitGroup REST Api](the_unitgroup_rest_api) over the network.
* _Device-driver_ process: One _MATLAB_ process per each equipment item on a _unit-control_ machine.

# Goals
* Preserve the operational parts (actual hardware control) of the existent _MATLAB_ drivers
* Define the [LAST inter process protocol (LIPP)](https://github.com/blumzi/LAST_next_generation/wiki/The-LAST-Inter-Process-Protocol) between _Python_ and _MATLAB_ processes living on a _unit-control_ machine.

# Processes and APIs
## On the _unit-control_ machines
  * One _Python_ process (probably using [FastAPI](https://fastapi.tiangolo.com/)) per _unit-control_ machine:
    * Is the SINGLE contact point to the **_Unit_** on each **last** machine
    * Spawns the relevant _MATLAB_ **_driver-processes_**
    * Serves the [Unit REST Api](the_unit_rest_api) over the network
    * Dispatches [LIPP](https://github.com/blumzi/LAST_next_generation/wiki/The-LAST-Inter-Process-Protocol) API requests to the **_driver-processes_**
    * Serves the [PSwitch REST API](the_last_power_switch_api) over the network and talks directly to the power switches
  * One or two _MATLAB_ **_driver-processes_** per each device:
    * Have _exclusive_ control to the device (via serial port or SDK), thus obsoleting the need for locks.
    * Get device-specific API requests over [LIPP](https://github.com/blumzi/LAST_next_generation/wiki/The-LAST-Inter-Process-Protocol) from the **_Unit_** process, as follows
      * Two camera **_driver-processes_** serving the [Camera LIPP API](the_last_camera_lipp_api)
      * Two focuser **_driver-processes_** serving the [Focuser LIPP API](the_last_focuser_lipp_api)
      * One mount **_driver-processes_** serving the [Mount LIPP API](the_last_mount_lipp_api).
        * **_NOTE_**: The mount axis controllers are connected either to the Eastern or Western last computers.  The mount driver process on the machine without direct access to the mount controllers will forward the [Mount LIPP API](the_last_mount_lipp_api) requests via the [Mount REST API](the_last_mount_rest_api) to the peer machine.
 
## On the _central-control_ machine(s)
  * One _Python_ RESTfull **_UnitGroup_** process that implements the [UnitGroup REST API](the_unit_group_rest_api) and communicates with any number of **_Units_** via the [Unit REST API](the_unit_rest_api)

