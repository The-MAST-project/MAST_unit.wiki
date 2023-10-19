# The **`UnitApi`**

This is the [REST](https://en.wikipedia.org/wiki/REST)-ful interface presented by the **`unit-pc`** to the external world.

It is implemented by the **`UnitServer`** software component that runs as a service on each-and-every **`unit-pc`**.

# Guidelines
The **`UnitServer`**, running on **`mast01`** to **`mast20`** always listens and never initiates communications.

<i>**Sagi:** We should had here explanation about security. We are located behind a firewall, etc.</i>

**Arie:** See below!

The **`UnitServer`** exposes the **_`http://<address>:8000/mast/api/v1/<subsystem>/<method>/<parameters>`_** **URL**, where:
* **_`<address>`_** is the computer's IP address or hostname (**`mast01`** to **`mast20`**)
* The IP port is always **`8000`**
* **_`<subsystem>`_** is one of `unit`, `mount`, `power`, `stage`, `camera`, `covers` and `planewave`
* **_`<method>`_** is one of the methods exposed by the subsystem
* **_`<parameters>`_** are the parameters required by the respective method

# Security
The whole **MAST** project is running behind the Institute's VPN.  Only persons or software within the Institute may access the project's server(s).

# **`UnitApi`** URLs
Here are some examples.

Instruct **MAST** unit #17 to run its startup procedure
```
wget -O - -o /dev/null http://mast17:8000/mast/api/v1/unit/startup
```
Instruct **MAST** unit #2 to slew the mount to RightAscension `11.1234` and Declination `10.1234`
```
wget -O - -o /dev/null http://mast02:8000/mast/api/v1/unit/slewtoradec?ra=11.1234&dec=10.1234
```
Get the status of **MAST** unit #11
```
wget -O - -o /dev/null http://mast02:8000/mast/api/v1/unit/status
```
Get a list of all the methods and parameters exposed by the **`UnitApi`**
```
wget -O - -o /dev/null http://mast02:8000/mast/api/v1/unit/methods
```

# **`UnitApi`** responses
All **`UnitApi`** method calls will respond with a `JSON` formatted structure, as follows
```javascript
{
  "Result": null | scallar | structure
  "Error": null | "error string"
  "Status": structure
}
```
* The `Result` field can be either empty (`null`) or contain the method's result formatted as a `JSON` structure or scallar. It should be ignored when the `Error` field (see below) is not empty.
* The `Error` field will usually be empty (`null`) on method success.  On method failure it will contain a string detailing the error that occured.
* The `Status` field will always contain a `JSON` formatted structure that details the unit's and its subsystems' status.  For further details and examples see [here](unitapi-status).

## Theory of operation
<i>**Sagi:** I am not sure I agree. If I sent a command such as acquireTarget, and the unit is not operational, I do not want the system to automatically try and become operational. Is this what you have in mind ? </i>

**Arie**: Is it clearer now?

Any controlling software that wants to operate a **MAST** unit via its **`UnitApi`** interface should adhere to the following scenario:

**Start of observing-session**:
* Make the unit operational
  * If the unit is not already operational (check `Status.is_operational`), try to make it operational by calling the `unit.startup` method
  * Repeatedly get the unit's status until it becomes operational (`Status.is_operational` is **`true`**) or times out
  * If the unit does not become operational, use the list of `Status.reasons` to report what's wrong

**During observing-session** (after `Status.is_operational` is **`true`**)
* Do your thing, step-by-step
  * Call the relevant unit method and check the returned `Error` field.
    * If `Error` is empty, the method succeeded
    * If `Error` is not empty, decide whether to try again or give up
  * If the method succeeded, it may have triggered-up one or more activities within the unit
    * Periodically get the unit's status and check that the activities ended (`Status.activities` is zero).
    * If an activity takes too long (e.g. `startup` takes more than 5 minutes), call the unit's `abort` method and wait for the unit to become Idle.
  * Perform the next step
  * At any given time get the unit's `status` to see what's going on

**End of observing-session**
* At end-of-observing-session (e.g. due to dawn or bad weather), call the `unit.shutdown` method.