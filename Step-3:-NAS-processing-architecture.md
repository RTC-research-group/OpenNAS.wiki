# Summary

Step 3 is the most important OpenNAS wizard step because the user has to select the NAS architecture. This is, the filters' architecture to perform the audio signal decomposition into specific frequency signals. Filters' connection can be established either in cascade or in parallel. By default, cascade architecture is selected since it is biologically inspired on how the cochlea works. But new architectures, as the parallel one, are rising up on the new designs.

# Select NAS architecture

The user can choose between three options:

1. Cascade SLPF Architecture
2. Parallel SLPF Architecture
3. Parallel SBPF Architecture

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

* 1 Hz to ...

### Stop Freq. (Hz)

The stop frequency in which the audio input signal is going to decompose. This parameter establishes the middle frequency of the last SBPF. **By default, this parameter is set to 22 KHz**, where human audible sound range ends approximately, although it could finish as higher as you need. However, **you must consider the Start Freq. value to set the Stop Freq value.**

* 1 Hz to ...

### SBPF Output Att. (dB)

By changing this parameter, the number of output spikes from the spike-based band-pass filter can be controlled. Note that this attenuation value is shared by the filters bank. Then, each SBPF will have the same output attenuation. **By default, the output attenuation value is -12 (in dB)**. 
For speech recognition, we recommend to decrease the gain by setting this parameter to -36.

* -12.

### Target Mid Frequencies(Hz) table

### SLPF Cut-off Frequencies(Hz) table

### SBPF Attenuation(dB) table

***

## Parallel SLPF Architecture features

### SLPF Filter order

1. Order 2

### Number of Channels

* From 0 to 1024

### Start Freq. (Hz)

### Stop Freq. (Hz)

### SBPF Output Att. (dB)

### Target Mid Frequencies(Hz) table

### SLPF Cut-off Frequencies(Hz) table

### SBPF Attenuation(dB) table

***

## Parallel SBPF Architecture features

### SLPF Filter order

1. Order 2

### Number of Channels

* From 0 to 1024

### Start Freq. (Hz)

### Stop Freq. (Hz)

### SBPF Q factor

### SBPF Output Att. (dB)

### Target Mid Frequencies(Hz) table

### SBPF Q Factor table

### SBPF Attenuation(dB) table