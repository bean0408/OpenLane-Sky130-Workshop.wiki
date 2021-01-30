## Advanced Physical Design using OpenLANE/Sky130 Workshop by VSD

The 5 Day Workshop covers The following topics:-
* Inception of open-source EDA, OpenLANE and Sky130 PDK
* importance of good floorplan vs bad floorplan and introduction to library cells
* Design and characterize one library cell using Magic Layout tool and ngspice
* Pre-layout timing analysis and importance of good clock tree
* Final steps for RTL2GDS

The figure below summarizes the OpenLane flow, which is basically a collection of tools to carry out the physical design flow.

[[images/openlane.flow.1.png]]

Tool installation scripts for OpenLane and Sky130 PDK, courtesy of Nickson Jose can be found in the following link:\
https://github.com/nickson-jose/openlane_build_script

Further information on the OpenLane flow can be found at:\
https://github.com/efabless/openlane

Documentation for the Sky130PDK can be found at:\
https://skywater-pdk.readthedocs.io/en/latest/

## Day 1 - Synthesis

The OpenLane tools comes in two different modes, namely interactive and fully-automated mode. As per the name, the fully-automated mode runs the physical design flow on the tool without human intervention. To use the fully-automated mode, simply run the following command, in the OpenLane directory:-\
`./flow.tcl -design <design name>`

The interactive mode lets the user go through the physical step one by one and allows the user to fine tune the specs should the need arise to better meet the desired specs. The command for this is:-\
`./flow.tcl -interactive` 

[[images/openlane_shell.png]]\
\
[[images/mergedlef_prep.png]]

Upon entering the shell, enter the following commands to prep the design and initiate the synthesis process:-\
`package require openlane 0.9` \
`prep -design picorv32a -tag -trial` \
`run_synthesis`

[[images/synthesis.png]]

The tools involved in the synthesis stage and their respective functions are :- 
1. yosys - Performs RTL synthesis
2. abc - Performs technology mapping
3. OpenSTA - Pefroms static timing analysis on the resulting netlist to generate timing reports

The config file contains all the switches used for and takes the following order of precedence:-
1. sky130A_sky130_fd_sc_hd_config.tcl 
2. config.tcl

## Day 2 - Floorplanning and Placement

The floorplan and placement stages can be run using the commands below:-\
`run_floorplan`\
`run_placement` 

[[images/floorplan_comp.png]]

[[images/placement_completed.png]]

[[images/placement.png]]

Below are some the switch examples for the floorplanning stage and their respective functions:- \
`FP_CORE_UTIL - The core utilization percentage. ` \
`FP_ASPECT_RATIO - The core's aspect ratio (height / width).` \
`FP_IO_HMETAL - The metal layer on which to place the io pins horizontally` \
`FP_IO_VMETAL - The metal layer on which to place the io pins vertically` 

The rest can be found at:-\
https://github.com/efabless/openlane/tree/master/configuration

Should the need arise, the switches can be changed on the fly without needing to overwrite the runs and starting from scratch. For example, the command below can be entered to be change the clock period.\
`set ::env(CLOCK_PERIOD) 10`

The command below can be used to view the layout of the design which has already gone through the synthesis, floorplan and placement stage.\
`magic -T <tech file directory> lef read <merged.lef directory> def read <current def directory>`

## Day 3 - Inverter Simulation with NGSpice 
The Workshop comes with a pre-designed inverter layout, courtesy of Nickson Jose, which can be used obtained by using the following command:-\
`git clone https://github.com/nickson-jose/vsdstdcelldesign.git` 

To view the layout of the inverter, use the following command:-\
`magic -T techfile magicfile`

[[images/what_and_nmos.png]]

In magic, to extract the in the spice form, run the following commands:-\
`extract all` \
`ext2spice cthresh 0 rthresh 0` \
`ext2spice` 

[[images/ext2spice.png]]

The spice deck can be edited to include the stimulus for the simulation as shown in the figure above. Basically the components of a spice deck include
the transistor model files, stimulus (ie Input Voltage Sources, Power, GND), transistor connections and transistor sizes. In the spice deck, the ngspice simulation can be run using the the command below. After running the command, a window with a simulation waveform will pop up. Measurements can then be done for delay and slew of a standard cell by zooming in and clicking on specific points on the waveform. \
`ngspice <.spice_file_directory>`\
`plot y vs time a` 

[[images/spice_deck.png]]

[[images/ngspicesim.png]]

One of the interesting things is that a custom designed standard cell can be plugged in to a design. Just include the lef of the designed standard cell and rerun the synthesis stage as follows:-\
`set ::env(EXTRA_LEFS) [glob $::env(OPENLANE_ROOT)/designs/$::env(DESIGN_NAME)/src/*.lef]`\
`set lefs [glob $::env(DESIGN_DIR)/src/*.lef]`\
`add_lefs -src $lefs`\
`run_synthesis`

In the following figures, it can be seen that the designed inverter cell has been included in the updated layout.

[[images/inv_inserted.png]]

*Note: Some useful Magic Keys include:-\
S- Select\
V- Zoom

## Day 4 - Static Timing Analysis and CTS
After the placement stage, the CTS is run to generate a clock tree so as to minimize clock skew. The command for this is:- \
`run_cts`

[[images/tritonCTS.png]]

As can be seen, there is a violation in the report for the setup time as it has a negative slack. This can be fixed by upsizing the buffers that are driving a particular node. This cane be done by executing the command below:- 

`replace_cell <net name> <upsized buffer name>`

[[images/change_buff.png]]

To generate the power distribution network, the following command is used:\
`gen_pdn`

[[images/gen_pdn.png]]

## Day 5 - Routing and SPEF Generation


FastRoute is the tool responsible for global routing while TritonRoute executes the detailed routing. The routing stage is initiated by the following command:-\
`run_routing`

[[images/routing.png]] 

The figure below shows the final def layout which has completed all the steps in the flow.

[[images/final_def.png]]

As of the time of the workshop, the SPEFExtractor has not been integrated with the OpenLane flow so the the extraction is run outside the flow.
The command for that is given by the following:-\
`python.3 main.py <lef directory> <routing.def directory>`

The spef can be found in the following directory:-

[[images/spef2.png]]


## Acknowledgements
Thank you to Kunal Gnosh from VSD and Nickson Jose for conducting this workshop.