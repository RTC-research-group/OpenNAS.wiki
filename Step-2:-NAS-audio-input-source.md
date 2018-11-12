# Summary

In the second step of the OpenNAS wizard, the user can select the audio input source interface. For each audio input source, a set of parameters related to the input interface can be set by the user. Some audio acknowledgments could be required to set the parameters according to the user's needs.

![OpenNAS wizard step 2 screen](https://github.com/RTC-research-group/OpenNAS/blob/master/OpenNAS/Wiki_files/Images/Img_OpenNAS_Step2.png)

# Select Audio Input

The NAS offers three different audio input interfaces and a combination between two of them. Here we show a list with the NAS audio input interface options:

1. AC'97 Codec
2. I2S Audio ADC
3. PDM microphones
4. I2S Audio ADC + PDM microphones

## AC'97 Codec

The AC'97 codec is mounted on a Virtex5-based board which was used at the beginning to deploy the first NAS implementation. This board offers two input interfaces: a stereo line-in connector and a stereo microphone connector. Since the audio codec is the same in both cases, there is only one spiking signal processor block which converts the audio signal information from digital audio to spikes.

### Audio input

1. **Line-in**: to select the stereo line-in connector.
2. **Mic-in**: to select the stereo microphone connector. Then, you can use two microphones as ears.

### Select Spikes Generator Settings

* **Spikes Gen bits**: the number of bits of the Synthetic Spike Generator block output signal.
* **Spikes Gen Clock Div**: the clock divisor to generate a new clock which governs the output spikes from the Synthetic Spike Generator.
* **KspikesGen (GSpk./S)**: 
* **Max Spike Rate: (KSpk./s)**: 

## I2S Audio ADC

Inter-IC Sound (I2S) is a serial bus interface standard used for connecting digital audio devices. The NAS supports this bus interface, allowing the user to design its own audio input board by using an ADC that implements the I2S bus. 

### Select Spikes Generator Settings

* **Spikes Gen bits**: the number of bits of the Synthetic Spike Generator block output signal.
* **Spikes Gen Clock Div**: the clock divisor to generate a new clock which governs the output spikes from the Synthetic Spike Generator.
* **KspikesGen (GSpk./S)**:
* **Max Spike Rate: (KSpk./s)**:

## PDM microphones

### PDM settings

* **System Clock (MHz)**:
* **PDM Clock Div**:
* **PDM Clock (MHz)**:

### Anti-Offset SHPF Settings

* **Cutt-off Freq. (Hz)**:

### Anti-Aliasing SLPF Settings

* **Cut-off Freq. (Hz)**:
* **Gain (dB)**:

## I2S Audio ADC + PDM microphones

In our case, we designed an [audio interface board](http://www.t-cober.es/pdf/neuromorphicproducts.pdf), which mounts a pair of PDM microphones and an audio ADC with I2S interface along with a stereo line-in connector. The user can select the audio input interface in real-time between either the audio ADC or the PDM microphones by mean of a jumper placed on the board. This option is an advantage, due to the user does not need to work with two different versions of the NAS to have two differents audion input interface. This way, the user spends less time.
This option contains all the parameters listed before in 2 and 3. 