# Summary

The step 5 of the OpenNAS wizard allows the user to select the destination folder in which the NAS VHDL files will be generated. In that folder, the NAS top file will be generated according to the parameters set on the previous wizard's steps. Furthermore, others VHDL files dependencies will be copied, and a custom constraints file will be also generated.

![OpenNAS wizard step 5 screen](https://github.com/RTC-research-group/OpenNAS/blob/master/OpenNAS/Wiki_files/Images/Img_OpenNAS_Step5.png)

# Selecting the destination folder

## Create a NAS folder architecture

Although this is not mandatory, it is recommendable to create a folder hierarchy to separate the source files and the project files. And also it is recommendable to create this structure in a place with a short path.

* NAS_PDM_64ch_cas_aer
  * Sources
  * Project

## Select "Sources" folder