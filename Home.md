This wiki accompanies a new LAST architecture design and implementation.

The following entities are recognized:
* _Unit-control_ machines: each of the **_last01[ew]_** .. **_last12[ew]_** computers
* _Last-controll_ machines: either **_last0_** or any other machine with access to the **LAST** network

The main goals for new architecture are:
* Preserve the operational parts (actual hardware control) of the existent _MATLAB_ drivers
* Define the [LAST inter process protocol (LIPP)](the_last_inter_process_protocol) between _Python_ and _MATLAB_ processes living on a _unit-control_ machine.
* Define the following processes and the APIs they serve, on each _unit-control_ machine:
  * One _Python_ process (probably using [FastAPI](https://fastapi.tiangolo.com/)) per _unit-control_ machine:
    * Is the SINGLE contact point to the **_Unit_** on each **last** machine
    * Spawns the relevant _MATLAB_ **_driver-processes_**
    * Serves the [Unit REST Api](the_unit_rest_api) over the network
    * Dispatches [LIPP](the_last_inter_process_protocol) API requests to the **_driver-processes_**
    * Serves the [PSwitch REST API](the_last_power_switch_api) over the network and talks directly to the power switches
  * One or two _MATLAB_ **_driver-processes_** per each device:
    * Have _exclusive_ control to the device (via serial port or SDK), thus obsoleting the need for locks.
    * Get device-specific API requests over [LIPP](the_last_inter_process_protocol) from the **_Unit_** process, as follows
      * Two camera **_driver-processes_** serving the [Camera LIPP API](the_last_camera_lipp_api)
      * Two focuser **_driver-processes_** serving the [Focuser LIPP API](the_last_focuser_lipp_api)
      * One mount **_driver-processes_** serving the [Mount LIPP API](the_last_mount_lipp_api).
        * **_NOTE_**: The mount axis controllers are connected either to the Eastern or Western last computers.  The mount driver process on the machine without direct access to the mount controllers will forward the [Mount LIPP API](the_last_mount_lipp_api) requests via the [Mount REST API](the_last_mount_rest_api) to the peer machine.
 
* On the central control machine **last0** (actually on any machine with network access to the **LAST** network)
  * One _Python_ RESTfull **_UnitGroup_** process that implements the [UnitGroup REST API](the_unit_group_rest_api) and communicates with any number of **_Units_** via the [Unit REST API](the_unit_rest_api)

