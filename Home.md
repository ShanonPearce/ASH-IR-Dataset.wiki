**ASH** (**Audio Spatialisation for Headphones**) is an impulse response dataset that can be used for binaural synthesis of spatial audio systems on headphones. It includes binaural room impulse responses (BRIRs), headphone compensation filters (HPCFs) and configuration files for Equalizer APO.

The dataset features:
* A comprehensive set of colouration-free [BRIRs](https://github.com/ShanonPearce/ASH-BRIRs/wiki/BRIRs) for 12 different rooms that have been compensated for circumaural headphones
* Individual [compensation filters](https://github.com/ShanonPearce/ASH-BRIRs/wiki/HPCFs) for over 35 headphones that can be used to equalise the listener's headphones to the diffuse-field target frequency response
* A filter to provide compatibility with in ear headphones
* [Configuration files](https://github.com/ShanonPearce/ASH-BRIRs/wiki/Equalizer-APO-Configuration) that can be used to convolve BRIRs and HPCFs in Equalizer APO
* Configuration files for common speaker configurations (Stereo, 5.1 surround, 7.1 surround) and support for more configurations

The dataset can be used to create virtual surround sound on headphones through BRIR convolution.