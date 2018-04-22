Binaural room impulse responses (BRIRs) are measurements that capture the spectral filtering properties of the head and ears, as well as the loudspeakers and any room reverberation present. Measurements are typically made in reverberant rooms using dummy heads that are rotated above their torso to capture multiple head orientations for a number of source locations. BRIRs can be used to synthesise spatial audio over headphones. Convolution of an audio signal with a BRIR converts the audio to that which would be heard by the listener if it had been played at the source location. 

This dataset contains BRIRs derived from a range of freely available [datasets](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Datasets). The BRIRs were measured using dummy heads and Head and Torso Simulators (HATS) in a variety of reverberant rooms, each containing unique acoustical properties. A comprehensive set of [rooms](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Room-Information) has been compiled, including control rooms, listening rooms, and studios, among other types of rooms. Furthermore, equalisation has been applied to improve the frequency responses of the BRIRs as described further below.

### Format
The BRIRs are provided as 2 channel WAV files with a sampling rate of 44100Hz and a bit depth of 24 bits per sample.

### Usage
The BRIRs can be used to create virtual surround sound on headphones through BRIR convolution. This requires IR Convolution software that supports true stereo processing such as Equalizer APO. [Configurations for Equalizer APO](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Equalizer-APO-Configuration) are provided for a range of speaker configurations and for each room in the dataset. 

### Name Coding
The file names follow the name coding described below:

`ASH_BRIR_<Room_ID>_<Position_ID>_<Elevation>_<Azimuth>.WAV`	

Field  | Range | Description
------------- | ------------- | -------------
Room_ID  | From R01 to R18 | Room ID number sorted by date added to the dataset. Refer to the [Room Information page](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Room-Information) for room names and room IDs.
Position_ID  | From P1 to P9 | ID number of each pair of source and listener positions. Some rooms include include multiple positional configurations. Refer to the [Measurement Setups page](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Measurement-Setups) for more information.
Elevation | E0 | Elevation angle between source and listener in degrees. 0 corresponds to a point at the same level as the listener.
Azimuth | From A-180 to A180 | Azimuth angle between the source and listener in degrees. Refer to the coordinate system below.


### Coordinate System
Azimuth angles between the source and the listener’s head follow the coordinate system below: 

![Azimuths](https://github.com/ShanonPearce/ASH-BRIRs/blob/master/Images/Azimuths.PNG)

### Frequency Response Compensation
The frequency responses of the BRIRs were compensated to minimise spectral distortions, extend the frequency range, and improve the externalisation and localisation of sounds within the acoustic environments reconstructed by the BRIRs. This was achieved by equalising the BRIRs with compensation filters that were derived from a range of measurements including BRIRs, Room Impulse Responses (RIRs) and Headphone Impulse Responses (HpIRs). A brief summary of the equalisation process is provided below:

* Spectral distortions introduced by imperfect transfer functions of the loudspeakers and microphones were compensated.
* The dummy heads were equalised to a flat diffuse-field frequency response to provide compatibility with diffuse-field equalised headphones. 
* Room correction was applied to compensate for low frequency room acoustics. 
* Subwoofer RIRs from [1] were included in the BRIRs to extend the frequency range and allow for reproduction of low frequencies within the rooms.
* The transfer function from the listener's headphone to the listener's ear canal has been compensated while taking into consideration the type of headphone used for reproduction of acoustic environments. Circumaural and in-ear headphones were both considered. As circumaural headphones were expected to be used more frequently for binaural reproduction, the BRIRs were equalised for circumaural headphones. 

In addition to the equalised BRIRs, Headphone Compensation Filters (HpCFs) are provided for a range of headphones. The filters can be used to equalise the listener’s headphones to the diffuse field target response. Also included is a filter that can be used to provide compatibility with in-ear headphones. Refer to the [HpCF page](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Headphone-Compensation-Filters) for more information.

### References
[1] G. Vairetti, N. Kaplanis, E. De Sena, S. H. Jensen, S. Bech, M. Moonen, and T. van Waterschoot, “The subwoofer room impulse response database (SUBRIR),” KU Leuven, Tech. Rep., 2016.