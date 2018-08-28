
The dataset can be used with Equalizer APO, an Audio Processing Object (APO) for Windows featuring convolution capabilities. 
BRIR convolution configuration files have been provided for each room in the dataset and for a range of speaker configurations. Configurations for HPCF convolution have also been provided. Simply include any of these in your ‘config.txt’ configuration file.

## Installation steps
* Download [Equalizer APO](http://sourceforge.net/projects/equalizerapo). 
* Follow the Equalizer APO [installation tutorial](https://sourceforge.net/p/equalizerapo/wiki/Documentation/#installation-tutorial).
* Download the latest release of the [ASH Impulse Response Dataset](https://github.com/ShanonPearce/ASH-IR-Dataset/releases/latest).
* Extract the `ASH_IR_Dataset` folder to the following location: `C:\Program Files\EqualizerAPO`.

## Configuration steps
* In the configuration editor, add a `Preamp` to your `config.txt` file to reduce any clipping that may result from the convolution. The dB value required varies depending on the speaker configuration and HpCF selected.
* Add a new `Include` control to your `config.txt` file then navigate to the `E-APO_Configs` folder and select the desired BRIR configuration file.
* Add an additional convolution command to your `config.txt` file and select the desired HpCF WAV file for headphone correction. Alternatively, include the HpCF convolution template and modify it by selecting the desired HpCF WAV file. Note that the order of the convolution is not important.
* Set your sound device's default format to 44100Hz under the properties of your playback device. In Windows 10 this setting can be found in `Settings -> System -> Sound -> Sound control panel` or `Settings -> System -> Sound -> Device properties`.

Example config.txt in the configuration editor:
![Example config.txt in the configuration editor](https://github.com/ShanonPearce/ASH-BRIRs/blob/master/Images/E-APO%20Example.PNG)


## Troubleshooting
The BRIRs and HpCFs have been sampled at 44100Hz so the sample rate of the playback device must be set to 44100Hz. The sample rate of the device must match the sample rate of the file.

If your audio device does not support a 7.1 surround channel configuration, a virtual audio device such as [VB-Audio Virtual Cable](https://www.vb-audio.com/Cable/index.htm) or [Voicemeeter](https://www.vb-audio.com/Voicemeeter/index.htm) can be used for audio processing in place of your regular audio playback device. Equalizer APO can be installed on the virtual audio device which can be configured for 7.1 audio and the output can be sent to your regular audio playback device.

The provided configuration files must be located within the `C:\Program Files\EqualizerAPO` directory for the files to be read by the configuration editor. Ensure that the impulse responses are at the correct relative path.