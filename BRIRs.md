# Overview
BRIRs are measurements that capture the spectral filtering properties of the head and ears of the listener as well as any room reverberation present in the measurement. Measurements are typically made in reverberant rooms using dummy heads that are rotated above their torso to capture multiple head orientations for a number of source locations. 

BRIRs can be used to synthesise spatial audio over headphones. Convolution of an audio signal with a BRIR converts the audio to that which would be heard by the listener if it had been played at the source location. 

This dataset contains BRIRs derived from a range of freely available datasets. The BRIRs were measured in a wide variety of rooms each containing unique acoustical properties. So far 13 rooms have been included in the dataset. The frequency response of each BRIR has been compensated to remove sources of colouration and allow for accurate binaural synthesis of acoustic environments. Further details of the BRIRs can be found in the sections below.

# Frequency Response Compensation
Sources of colouration present in the uncompensated BRIRs such as loudspeakers, microphones, room modes and ear canal resonances have been removed from the compensated BRIRs. This was achieved by equalising the BRIRs with compensation filters. 

Colouration that would be introduced from the listener’s headphone to their ear canal has also been removed from the BRIRs while taking into consideration the type of headphone used. Although the BRIRs have been compensated for circumaural headphones, a separate filter has been included for in ear headphones making the dataset compatible with both headphone types.

The frequency response compensation technique described above was used to minimise colouration, improve externalisation and improve localisation of sounds within the acoustic environments reconstructed by the BRIRs.

It is important to note that it is assumed the listener’s headphones are diffuse field calibrated and the effectiveness of the BRIRs depends on how closely the headphones match the diffuse field target frequency response. Individual headphone compensation filters have been included for some commonly used headphones. The filters can be used to equalise the listener’s headphones to the diffuse field target.

# Accessing the BRIRs
The BRIRs are provided as 24 bit stereo wav files at a sampling rate of 44100Hz. The following information can be used to locate the desired wav files within the dataset. The file names follow the coding below. Possible options for each field are listed in the table.

ASH_BRIR_room_elevation_azimuth.WAV	

Field  | Options
------------- | -------------
Room  | R1 to R13
Elevation  | E0: Elevation angle between source and listener in degrees
Azimuth | A-180 to A180: Azimuth angle between the source and listener in degrees

Azimuth angles between the source and the listener’s head can be found using the diagram below.

![Azimuths](https://github.com/ShanonPearce/ASH-BRIRs/blob/master/Documentation/Images/Azimuths.PNG)