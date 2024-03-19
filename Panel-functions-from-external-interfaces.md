## I. Overview
Panel functions are accessible from LCD panel buttons on the system. In some cases where physical access to the system is not feasible (or)  in cases where LCD panel is not present on the system, there is a secondary way to access limited set of panel functions from external interfaces like GUI.

**D-bus methods exposed by Panel deamon for external interfaces (like GUI):**

    * 1.1 getEnabledFunctions
    * 1.2 ExecuteFunction

## II What are the limited set of panel functions accessible from external interfaces?

    * Function 21 - Service tool initiation
    * Function 22 - Partition dump
    * Function 34 - Retry Partition dump
    * Function 65 - Deactivate remote service
    * Function 66 - Activate remote service
    * Function 67 - Disk unit IOP reset/reload
    * Function 68 - Concurrent maintenance - power off
    * Function 69 - Concurrent maintenance - power on
    * Function 70 - IOP dump

## III. Purpose of getEnabledFunctions D-bus method

getEnabledFunctions method can be used to get the list of functions that are enabled on the system and which can be executed using ExecuteFunction method.

## IV. Purpose of ExecuteFunction D-bus method

ExecuteFunction method can be used to execute the function returned by getEnabledFunctions() method.

## V. How to execute the d-bus methods using busctl command?

busctl call com.ibm.PanelApp /com/ibm/panel_app com.ibm.panel getEnabledFunctions

busctl call com.ibm.PanelApp /com/ibm/panel_app com.ibm.panel ExecuteFunction y <function_number>


## VI. What are the conditions required for the limited set of panel functions(mentioned in II) to be available for use? 

These are the pre-conditions required to execute the panel functions (mentioned in II), **if the call is from external interface** **(like GUI)**

    * Panel Function has to be enabled by PHYP
    * PHYP has to be at Runtime state
    * IBMi OS installed and OS should be at Running state



