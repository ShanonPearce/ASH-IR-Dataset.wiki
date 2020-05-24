
This impulse response dataset can be used with Equalizer APO, an Audio Processing Object (APO) for Windows featuring convolution capabilities. Instructions on how to configure Equalizer APO to use the impulse responses for headphone correction and room simulation are provided below. 

## Installation steps
1. Download [Equalizer APO](http://sourceforge.net/projects/equalizerapo). 
2. Follow the Equalizer APO [installation tutorial](https://sourceforge.net/p/equalizerapo/wiki/Documentation/#installation-tutorial).
3. Download the latest release of the [ASH-IR Dataset](https://github.com/ShanonPearce/ASH-IR-Dataset/releases/latest) and extract the `ASH-IR-Dataset` folder to the location of your choice. Alternatively, clone the GitHub repository to your computer.

  

## Configuration steps
1. In the configuration editor, add a `Preamp` to your `config.txt` file to reduce any clipping that may result from the convolution. The dB value required varies depending on the speaker configuration and filters selected. The analysis panel may be used to identify potential clipping. Alternatively, the [Peace interface](https://sourceforge.net/projects/peace-equalizer-apo-extension/) may be used to adjust pre-amplification as it offers automatic clipping prevention. 
2. Add a new `Include` control to your `config.txt` file, then navigate to the `E-APO_Configs` folder and select a BRIR convolution configuration file for binaural room simulation. For convenience, a set of BRIR convolution configuration files have been included in the dataset for each room and for a range of speaker configurations.
3. Add a new `convolution` command to your `config.txt` file, then navigate to the `HpCFs` folder and select the desired HpCF WAV file for headphone correction. Refer to the [HpCF page](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Headphone-Compensation-Filters) for more information. 
4. A compatibility filter will also be required if you are using in-ear or on-ear headphones. In this case, add a new convolution command, then navigate to the `Compatibility_Filters` folder and select the WAV file for your headphone type. Note that a compatibility filter is not required for circumaural (over-ear) headphones, however the on-ear headphones compatibility filter may be preferred in some cases. 
5. Alternatively for steps 3 and 4, include a HpCF convolution template and modify it by selecting the desired HpCF WAV file. 
6. Set your sound device's default format to 44100Hz under the properties of your playback device. In Windows 10 this setting can be found in `Settings -> System -> Sound -> Sound control panel` or `Settings -> System -> Sound -> Device properties`.

Example config.txt in the configuration editor:
![Example config.txt in the configuration editor](https://github.com/ShanonPearce/ASH-BRIRs/blob/master/Images/E-APO%20Example.PNG)


## Troubleshooting
* The BRIRs and HpCFs have been sampled at 44100Hz so the sample rate of the playback device must be set to 44100Hz. The sample rate of the device must match the sample rate of the file.

* If your audio device does not support a 7.1 surround channel configuration, a virtual audio device such as [VB-Audio Virtual Cable](https://www.vb-audio.com/Cable/index.htm) or [Voicemeeter](https://www.vb-audio.com/Voicemeeter/index.htm) can be used for audio processing in place of your regular audio playback device. Equalizer APO can be installed on the virtual audio device which can be configured for 7.1 audio, and the output of the virtual audio device can be sent to your regular audio playback device.

* The 'E-APO_Configs' folder and the 'BRIRs' folder should be located within the same folder to ensure that the BRIRs are at the correct relative path for the files to be read by the E-APO configurations.

* The convolution, pre-amplification, and include commands can be placed in any order.

* To assist with pre-amplification, the table below lists the approximate gains that the various IRs in the dataset apply to the low frequencies, which is the region where clipping is most likely to occur.

IR | Approximate gain
------------- | -------------
BRIRs (2.0 configuration) | +18dB
BRIRs (5.1 configuration) | +27dB
BRIRs (7.1 configuration with 2.0 audio stream) | +18dB
BRIRs (7.1 configuration with 7.1 audio stream) | +31dB
HpCFs | -6dB
In-ear headphones compatibility filter | -4dB
On-ear headphones compatibility filter | -2dB
Improved Diffuse-Field EQ filter | 0dB