# Summary

Step 3 is the most important OpenNAS wizard step because the user has to select the NAS architecture. This is, the filters' architecture to perform the audio signal decomposition into specific frequency signals. Filters' connection can be established either in cascade or in parallel. By default, cascade architecture is selected since it is biologically inspired on how the cochlea works. But new architectures, as the parallel one, are rising up on the new designs.

![OpenNAS wizard step 3 screen](https://github.com/RTC-research-group/OpenNAS/blob/master/OpenNAS/Wiki_files/Images/Img_OpenNAS_Step3.png)

# Select NAS architecture

The user can choose between three options:

1. [Cascade SLPF Architecture](https://github.com/RTC-research-group/OpenNAS/wiki/Step-3:-NAS-processing-architecture#cascade-slpf-architecture-features)
2. [Parallel SLPF Architecture](https://github.com/RTC-research-group/OpenNAS/wiki/Step-3:-NAS-processing-architecture#parallel-slpf-architecture-features)
3. [Parallel SBPF Architecture](https://github.com/RTC-research-group/OpenNAS/wiki/Step-3:-NAS-processing-architecture#parallel-sbpf-architecture-features)

Next, each architecture's features are listed and explained in detail.

***

## Cascade SLPF Architecture features

### SLPF Filter order

Order of the Spiking Low-Pass Filter.

1. Order 2.

### Number of Channels

This parameter can not be changed by the user. Its value is shown just to remember to the user the number of frequency channels selected in step 2.

* From 2 to 1024.

### Start Freq. (Hz)

The start frequency in which the audio input signal is going to decompose. This parameter establishes the middle frequency of the first SBPF. **By default, this parameter is set to 20 Hz**, where human audible sounds range starts approximately. But it could start at 1 Hz.

* 20 Hz.

### Stop Freq. (Hz)

The stop frequency in which the audio input signal is going to decompose. This parameter establishes the middle frequency of the last SBPF. **By default, this parameter is set to 22 KHz**, where human audible sound range ends approximately, although it could finish as higher as you need. However, **you must consider the Start Freq. value to set the Stop Freq value.**

* 22 KHz.

### SBPF Output Att. (dB)

By changing this parameter, the number of output spikes from the spike-based band-pass filter can be controlled. Note that this attenuation value is shared by the filters bank. Then, each SBPF will have the same output attenuation. **By default, the output attenuation value is -12 (in dB)**. 
For speech recognition, we recommend to decrease the gain by setting this parameter to -36.

* -12.

### Target Mid Frequencies(Hz) table

On this table, a summary of the middle frequency of each SBPF filter is shown. Each middle frequency has been calculated by taking into account the Start frequency, the Stop frequency and the number of frequency channels.

### SLPF Cut-off Frequencies(Hz) table

On this table, a summary of the cut-off frequency of each SLPF filter is shown. Each cut-off frequency has been calculated by taking into account the Start frequency, the Stop frequency and the number of frequency channels, such that those frequencies make possible to obtain the desired band-pass filter's middle frequency.

### SBPF Attenuation(dB) table

On this table, a summary of the output attenuation of each SBPF filter is shown. Each middle frequency has been calculated by taking into account the Start frequency, the Stop frequency and the number of frequency channels.

***

## Parallel SLPF Architecture features

### SLPF Filter order

Order of the Spiking Low-Pass Filter.

1. Order 2.

### Number of Channels

This parameter can not be changed by the user. Its value is shown just to remember to the user the number of frequency channels selected in step 2.

* From 2 to 1024.

### Start Freq. (Hz)

The start frequency in which the audio input signal is going to decompose. This parameter establishes the middle frequency of the first SBPF. **By default, this parameter is set to 20 Hz**, where human audible sounds range starts approximately. But it could start at 1 Hz.

* 20 Hz.

### Stop Freq. (Hz)

The stop frequency in which the audio input signal is going to decompose. This parameter establishes the middle frequency of the last SBPF. **By default, this parameter is set to 22 KHz**, where human audible sound range ends approximately, although it could finish as higher as you need. However, **you must consider the Start Freq. value to set the Stop Freq value.**

* 22 KHz.

### SBPF Output Att. (dB)

By changing this parameter, the number of output spikes from the spike-based band-pass filter can be controlled. Note that this attenuation value is shared by the filters bank. Then, each SBPF will have the same output attenuation. **By default, the output attenuation value is -12 (in dB)**. 
For speech recognition, we recommend to decrease the gain by setting this parameter to -36.

* -12.

### Target Mid Frequencies(Hz) table

On this table, a summary of the middle frequency of each SBPF filter is shown. Each middle frequency has been calculated by taking into account the Start frequency, the Stop frequency and the number of frequency channels.

### SLPF Cut-off Frequencies(Hz) table

On this table, a summary of the cut-off frequency of each SLPF filter is shown. Each cut-off frequency has been calculated by taking into account the Start frequency, the Stop frequency and the number of frequency channels, such that those frequencies make possible to obtain the desired band-pass filter's middle frequency.

### SBPF Attenuation(dB) table

On this table, a summary of the output attenuation of each SBPF filter is shown. Each middle frequency has been calculated by taking into account the Start frequency, the Stop frequency and the number of frequency channels.

***

## Parallel SBPF Architecture features

### SLPF Filter order

1. Order 2

### Number of Channels

This parameter can not be changed by the user. Its value is shown just to remember to the user the number of frequency channels selected in step 2.

* From 2 to 1024.
### Start Freq. (Hz)

The start frequency in which the audio input signal is going to decompose. This parameter establishes the middle frequency of the first SBPF. **By default, this parameter is set to 20 Hz**, where human audible sounds range starts approximately. But it could start at 1 Hz.

* 20 Hz.

### Stop Freq. (Hz)

The stop frequency in which the audio input signal is going to decompose. This parameter establishes the middle frequency of the last SBPF. **By default, this parameter is set to 22 KHz**, where human audible sound range ends approximately, although it could finish as higher as you need. However, **you must consider the Start Freq. value to set the Stop Freq value.**

* 22 KHz.

### SBPF Q factor

Filter Q factor.

* 1.

### SBPF Output Att. (dB)

By changing this parameter, the number of output spikes from the spike-based band-pass filter can be controlled. Note that this attenuation value is shared by the filters bank. Then, each SBPF will have the same output attenuation. **By default, the output attenuation value is -12 (in dB)**. 
For speech recognition, we recommend to decrease the gain by setting this parameter to -36.

* -12.

### Target Mid Frequencies(Hz) table

On this table, a summary of the middle frequency of each SBPF filter is shown. Each middle frequency has been calculated by taking into account the Start frequency, the Stop frequency and the number of frequency channels.

### SBPF Q Factor table

On this table, a summary of the filters' Q factor is shown.

### SBPF Attenuation(dB) table

On this table, a summary of the output attenuation of each SBPF filter is shown. Each middle frequency has been calculated by taking into account the Start frequency, the Stop frequency and the number of frequency channels.