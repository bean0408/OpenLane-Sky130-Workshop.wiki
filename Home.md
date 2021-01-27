Welcome to the OpenLane-Sky130-Workshop wiki!
#OpenLane-Sky130-Workshop

## Introduction to Physical Design Flow by VSD
5 Day Workshop Comprising of the Following\

Intro on Tool Used for each of the flow\

Intro On Physical Design Flow Commands\

Tool installation scripts for OpenLane and Sky130 PDK, courtesy of Nickson Jose can be found in the following link:\
https://github.com/nickson-jose/openlane_build_script

Further information on the OpenLane flow can be found at:\
https://github.com/efabless/openlane

Documentation for the Sky130PDK can be found at:\
https://skywater-pdk.readthedocs.io/en/latest/

## Day 1 - Synthesis

The OpenLane tools comes in two different modes, namely interactive and fully-automated mode.\
As per the name, the fully-automated mode runs the physical design flow on the tool without human intervention. \
To use the fully-automated mode, simply run the following command, in the **bablabl** directory:-\
`./flow.tcl -design <design name>`

The interactive mode lets the user go through the physical step one by one and allows the user to fine tune the specs should the need arise to better meet the desired specs. The command for this is:-\
`./flow.tcl -interactive`

Upon ent \
`package require openlane 0.9` \
`prep -design picorv32a -tag -trial` \

The synthesis can be initiated by using the command below. This command invokes the yosys and abc tool to blablabla as previously explained :- \
`run_synthesis`

What this does is 

## Day 2 - Floorplanning and Placement
One of the interesting things is that a custom designed standard cell can be plugged in to an existing design on 



## Day 3 - Inverter Simulation with NGSpice 

## Day 4 - Static Timing Analysis and CTS

## Day 5 - Routing and SPEF Generation

## Acknowledgements
Thank you to 