# List of functions

## Focuser

### Configuration

* config.\<Mount\>.\<Telescope\>.Focuser.Computer - Computer name.
* config.\<Mount\>.\<Telescope\>.Focuser.Address - USB address
* config.\<Mount\>.\<Telescope\>.Focuser.PosAfterCalibrate - Starting position after calibrate
* config.\<Mount\>.\<Telescope\>.Focuser.PosAt20deg - Estimated position at 20deg.
* config.\<Mount\>.\<Telescope\>.Focuser.DPosDt - dPos/dt (ticks/deg)
* config.\<Mount\>.\<Telescope\>.Focuser.TickPerSec - expected time it  takes the focuser to move [Ticks per second]
* config.\<Mount\>.\<Telescope\>.Focuser.QueryTime - Query the focuser every X [s]. The default is 10.
* config.\<Mount\>.\<Telescope\>.Focuser.LogLevel - Log file level


### Driver

The focus driver is responsible for the focuser on each computer.

Typically two focus drivers are present on each computer.

The physical address (USB) of each focuser is stated in the configuration (config.<Mount>.<Telescope>.Focuser.Address)

Focuser status:
* idle
* NotReached - idle, but last position request was not finalized.
* moving
* stuck
* notconnected
* unknown 

The status is tagged with a time stamp.

The focuser driver keeps the FocuserStateMachine [? _Is this a state machine or a status vector?_ Status =/= State].
The state machine holds the following parameters:
* [Status, StatusTimeTag]
* [LastCommand, LastCommandTimeTag]
* [Limits, LimitsTimeTag]
* [Position, PositionTimeTag]
* [PrevPosition, PrevPositionTimeTag] - a previous position that is different than the current position.


If connected the _??_

When state is not notconnected, query the focuser state every config.<Mount>.<Telescope>.Focuser.QueryTime [s].
During the query, if state==idle then, query also Position.

If abs(Position-PrevPosition)>0 and LastCommandTimeTag<PrevPositionTimeTag: Focuser moved without request.


<table border=1>
<th> Driver/process <th> Name     <th> Inputs      <th> Outputs          <th> description/theory<tr>
<td> Focus          <td> getPos   <td> null        <td> CurrentPosition  <td> If alive and known return CurrentPosition, else return NaN<tr>
<td>                <td> Limits   <td> null        <td> LowerLimit, UpperLimit <td>  <tr>
<td>                <td> setPos   <td> Position, Type <td> Sucess          <td> Type=simple, set and forget; Type=set and check internally that focus reached the position <tr>
</table>

Is Calibrate an exported command?