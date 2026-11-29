DS.Iridium9603.Uxs.Control README
=================================

Overview
--------

DS.Iridium9603.Uxs.Control is a custom Comm Link integration for
QGroundControl that provides bidirectional MAVLink communication with
DS.Iridium9603.Uxs.Vehicle over an Iridium Short Burst Data (SBD) datalink.

DS.Iridium9603.Uxs.Control enables bidirectional MAVLink communication
between QGroundControl and ArduPilot using RockBLOCK9603-to-RockBLOCK9603
direct messaging.

-------------------------------------------------------------------------------

Features
--------

- Custom QGroundControl Comm Link integration.
- Bidirectional MAVLink communication.
- Iridium Short Burst Data (SBD) communication.
- MAVLink message and command filtering.
- Message transfer status reporting.

-------------------------------------------------------------------------------

Supported MAVLink Messages
--------------------------

- COMMAND_LONG
- COMMAND_INT
- MISSION_ITEM_INT
- MISSION_SET_CURRENT

-------------------------------------------------------------------------------

Supported MAVLink Commands
--------------------------

- MAV_CMD_NAV_RETURN_TO_LAUNCH
- MAV_CMD_NAV_LAND
- MAV_CMD_NAV_TAKEOFF
- MAV_CMD_NAV_VTOL_TAKEOFF
- MAV_CMD_NAV_VTOL_LAND
- MAV_CMD_DO_SET_MODE
- MAV_CMD_DO_CHANGE_SPEED
- MAV_CMD_DO_SET_SERVO
- MAV_CMD_DO_PARACHUTE
- MAV_CMD_MISSION_START
- MAV_CMD_COMPONENT_ARM_DISARM
- MAV_CMD_DO_REPOSITION
- MAV_CMD_CONTROL_HIGH_LATENCY

-------------------------------------------------------------------------------

Communication Flow
------------------

    QGroundControl
          |
          v
    DS.Iridium9603.Uxs.Control
          |
          v
    Iridium Short Burst Data (SBD)
          |
          v
    DS.Iridium9603.Uxs.Vehicle
          |
          v
    ArduPilot

Communication is bidirectional. QGroundControl sends MAVLink commands
to ArduPilot, while ArduPilot transmits MAVLink messages to QGroundControl.

-------------------------------------------------------------------------------

Documentation
-------------

Additional documentation is available in the following files:

- Architecture.md

-------------------------------------------------------------------------------

License
-------

Proprietary software.

All rights reserved.