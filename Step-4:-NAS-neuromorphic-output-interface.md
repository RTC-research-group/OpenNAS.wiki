# Summary

To finish the NAS configuration, the output interface can be selected in step 4. This selection is conditioned by your project application, since depending on that you will need to interface the NAS to a computer, to another FPGA or to a neuromorphic platform as SpiNNaker.

![OpenNAS wizard step 4 screen](https://github.com/RTC-research-group/OpenNAS/blob/master/OpenNAS/Wiki_files/Images/Img_OpenNAS_Step4.png)

# Neuromorphic Output Interface

1. AER Interface
2. SpiNNaker-AER Interface v1
3. SpiNNaker-AER Interface v2
4. SpiNNaker-AER Interface v1 + AER Interface
5. USB Interface

## AER Interface

By default, the AER interface is selected. This is because the AER protocol is supported by most of the neuromorphic software and hardware platforms. Therefore, if the user needs to visualize the NAS' output in real-time or sends the NAS' output events to another hardware platform, this option must be selected. It has some parameters:

### Spikes Distributed Monitor

* Spikes to monitor: 
* Spikes FIFO Bits: 
* AER FIFO Bits: 
* Total Bits:  


To visualize the NAS' output in real-time, or to perform some recordings, it will need to select as NAS output the AER interface along with a specific software tool which allows us to get the output AER events from the NAS and plot them in a specific format. The most popular software tool for that purpose is [jAER](https://github.com/RTC-research-group/jaer). After recordings, the user can use the [NAVIS tool](https://github.com/RTC-research-group/NAVIS-Tool) to analyze the samples files obtained from the NAS output, due to that software has been specifically developed for this purpose.



## SpiNNaker-AER Interface v1

## SpiNNaker-AER Interface v2

## SpiNNaker-AER Interface v1 + AER Interface

## USB Interface

