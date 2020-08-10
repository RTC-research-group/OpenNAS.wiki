# Welcome to the OpenNAS wiki!

![OpenNAS logo](https://github.com/RTC-research-group/OpenNAS/blob/master/OpenNAS/Wiki_files/Images/Img_OpenNAS_logo.png)

## What is OpenNAS?
OpenNAS is an open source VHDL-based Neuromorphic Auditory Sensor (NAS) code generator capable of automatically generating the necessary files to create a VHDL project for FPGA. OpenNAS guides designers with a friendly interface and allows NAS specification using a five-steps wizard for later code generation. It includes several audio input interfaces (AC'97 audio codec, I2S ADC and PDM microphones), different processing architectures (cascade and parallel filter banks), and a set of neuromorphic output interfaces (parallel AER and Spinnaker). After NAS generation, designers have everything prepared for building and synthesizing the VHDL project for a target FPGA using manufacturer's tools. 




## Supported IDE/Simulators/devices

<!--Add supported devices and IDEs-->
<p align="justify">
OpenNAS generated files are currently compatible from VHDL93 in advance, also support Verilog 95 and Verilog 2001. 
</p>

<p align="justify">
OpenNAS has been tested with Xilinx ISE 14.1, Xilinx Vivado 2020.1 in several editions (WebPack, Systems Edition, HLS...), and Intel Quartus Prime is also supported. OpenNAS can be simulated using ModelSim PE 9.2b.
</p>

<p align="justify">
As OpenNAS is concieved to be synthetised in any FPGA, has been tested in our labs with the next FPGAs:
	<li>Xilinx Spartan 3</li>
	<li>Xilinx Virtex 5</li>
	<li>Xilinx Spartan 6</li>
	<li>Xilinx Artix 7</li>
	<li>Xilinx Kintex 7</li>
	<li>Xilinx Zynq-7000 SoC</li>
	<li>Intel Cyclone IV</li>
	<li>Intel Cyclone V</li>
	<li>Intel Arria 10</li>
</p>


## Meet the team!
* [Angel Jimenez-Fernandez](https://scholar.google.es/citations?user=LshMmjIAAAAJ&hl=es)
* [Juan Pedro Dominguez-Morales](https://scholar.google.es/citations?user=ZOgB__gAAAAJ&hl=es)
* [Daniel Gutierrez-Galan](https://scholar.google.es/citations?user=cCn1rQUAAAAJ&hl=es)
* [Alejandro Linares-Barranco](https://scholar.google.es/citations?user=oihgDkoAAAAJ&hl=es)