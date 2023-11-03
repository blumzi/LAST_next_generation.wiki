The [**LAST** next generation](https://github.com/blumzi/LAST_next_generation/wiki) architecture mandates an inter-process-protocol between the _Python_ implementation of the [Unit API](the_last_unit_rest_api) and the various _MATLAB_ implementation of the **_device-driver_** processes.

This page lays down the reasons behind the choices we made.

# The transport layer
We'll use [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) over [UNIX Domain Sockets](https://en.wikipedia.org/wiki/Unix_domain_socket).  This choice presents some advantages and some challenges.
## Advantages
* [UNIX Domain Sockets](https://en.wikipedia.org/wiki/Unix_domain_socket) ([AF_UNIX](https://man7.org/linux/man-pages/man7/unix.7.html)) were chosen because
  * The communication is strictly between processes on the same Linux machine.  The **_driver-process_** doesn't need to serve requests from external machines.
  * The [AF_UNIX](https://man7.org/linux/man-pages/man7/unix.7.html) sockets do not impose a 512 bytes limit on the payload (see accepted answer [here](https://stackoverflow.com/questions/4729315/what-is-the-max-size-of-af-unix-datagram-message-in-linux)).  The 512 bytes limit derives from the 1500 MTU of [AF_INET](https://man7.org/linux/man-pages/man7/ip.7.html) imposed by Ethernet frames.  As per the answer in the above mentioned page, the enforced limit is more than **128KB**, which is more than enough for our needs.
  * This is a connection-less protocol (as oposed to [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)), so connections will not break and need not be re-established
  * Unix Domain Sockets are reliable (see [here](https://man7.org/linux/man-pages/man7/unix.7.html)), so packets are not reordered or susceptible to checksum errors.

## Challenges
* _MATLAB_ does not natively support Unix Domain Sockets.  We will use [this](https://www.mathworks.com/matlabcentral/fileexchange/62093-matlab-python-posix-socket?s_tid=mwa_osa_a) public implementation that uses _Python_

# Sequence of events
1. The Unit server process is started, either manually or as a `systemd` service.  The process:
  * Creates one _LIPP-socket_ (actually [UNIX Domain Sockets](https://en.wikipedia.org/wiki/Unix_domain_socket) in the _abstract socket namespace_ (search for _abstract_ [here](https://manpages.ubuntu.com/manpages/trusty/man7/unix.7.html))) per **_driver-process_**.
    * On the East machine `<equip-id>` is `1` and `2`, on the West machine `<equip-id>` is `3` and `4`.
    * `\0lipp-mount-socket` - the mount device-driver socket.
    * `\0lipp-camera-socket-<equip-id>` - camera device-driver sockets.
    * `\0lipp-focuser-socket-<equip-id>` - focuser device-driver sockets
  * Spawns the _MATLAB_ **_device-driver_** processes.  It gets the respective socket path as a parameter.
  * Waits for `driver-ready` packets from each of the **_device-driver_** processes on the respective _LIPP-socket_.  If no such packet is received within a reasonable timeout (TBD), the **_device-driver_** is tagged as `not-available`.
  * Starts listening for [Unit REST API](last_unit_rest_api) on a well known socket (TBD)

2. Each **_device-driver_** process
* Opens its _LIPP-socket_ (the socket path was presented as a parameter)
* Attempts to open the commnication resource to the controlled device (serial port, SDK item, etc.) as per configuration.
* Performs a probe for the controlled device (device-dependent, usually a `status` request).
* Sends a `driver-ready` packet on the _LIPP-socket_.  The `status` field will say either:
  * `not-available` - The configured device does not respond.
  * `routed` - The driver signals that it will accept LIPP requests but will route them to the peer machine via REST API (as per configuration).  This feature is useful for Unit potence simetry between the East and West machines.
    * The mount driver will provide service even if the mount controllers are hooked up to the peer machine
    * The camera and focuser drivers will provide service to the equipment on the peer machine as well (of course, if it is available)
  * `ready` - The configured device responds
* Enters a tight loop where it:
  * If a _LIPP-request_ is available on the _LIPP-socket_, it reads, parses and serves the request. The requests may:
    * Ask the **_device-driver_** to quit.  The process will close the connection to the resource and exit gracefully.
    * Get the device status (either cached or current if `cache-flush` is requested)
    * Abort or stop in-progress requests
    * Start driver API methods (with parameters)
  * At pre-defined intervals gets and caches the status from the controlled device.  The cached status (if not stale or invalidated) will be presented to the Unit upon request.