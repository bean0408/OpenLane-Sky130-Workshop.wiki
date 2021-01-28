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

Config file precedence

## Day 2 - Floorplanning and Placement
One of the interesting things is that a custom designed standard cell can be plugged in to an existing design on 

`run_floorplan`

`FP_CORE_UTIL`
`FP_ASPECT_RATIO`
`IO_HMETAL`
`IO_VMETAL`

`set ::env(CLOCK_PERIOD) 10`



`magic -T <tech file directory> lef read <merged.lef directory> def read <current def directory>`

## Day 3 - Inverter Simulation with NGSpice 


`set ::env(FP_IO_MODE)`

In magic, 

`extract all` \
`ext2spice cthresh 0 rthresh 0` \
`ext2spice`

-In the spice deck, the 
`ngspice <.spice_file_directory>`
`plot y vs time a`
`magic -T techfile magicfile`

*Note: Some useful Magic Keys include:-

## Day 4 - Static Timing Analysis and CTS
` write_db pico_cts.db` \
`% read_db pico_cts.db` \
`% read_lef <Location_of_LEF_file> //Location of LEF file - /designs/picorv32a/runs/<tag_name>/tmp/merged.lef` \
`% read_def <Location_of_DEF_file> //Location of DEF file - /designs/picorv32a/runs/<tag_name>/results/cts/picorv23a.cts.def` \
`% read_verilog <Location_of_verilog_file> //Verilog file - /designs/picorv32a/runs/<tag_name>/results/synthesis/picorv32a.synthesis_cts.v` \
`% read_liberty $::env(LIB_SYNTH_COMPLETE)` \
`% link_design <design_name> //design name = picorv32a` \
`% read_sdc <Location_of_sdc_file> //sdc file - /designs/picorv32a/runs/<tag_name>/src/my_base.sdc` \
`% set_propagated_clock [all_clocks]` \
`% report_checks -path_delay min_max -fields {slew trans net cap input_pin} -format full_clock_expanded -digits 4` \

## Day 5 - Routing and SPEF Generation

run_routing

## Acknowledgements
Thank you to 