# Running the generated NAS model on an FPGA

For running the .tcl script to generate the .bit file automatically, please follow next steps:

1. Open "ISE Design Suite 32/64 Bit Command Prompt".
2. Change the directory to the folder in which you have the .tcl file.
3. Then, type: `xtclsh file_name.tcl`
4. Wait until the message "Programming File was generated successfully" appears.

Then, follow this tutorial to load the NAS bitfile in an FPGA:

[Running NAS in the AER Node board.](https://github.com/RTC-research-group/AERtools/blob/master/AERNode/NAS/NAS_user_manual/Neuromorphic%20Auditory%20Sensor%20User%20Manual.pdf)