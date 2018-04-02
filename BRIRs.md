BRIRs are measurements that capture the spectral filtering properties of the head and ears, as well as the loudspeakers and any room reverberation present. Measurements are typically made in reverberant rooms using dummy heads that are rotated above their torso to capture multiple head orientations for a number of source locations. BRIRs can be used to synthesise spatial audio over headphones. Convolution of an audio signal with a BRIR converts the audio to that which would be heard by the listener if it had been played at the source location. 

## ASH BRIRs
This dataset contains BRIRs derived from a range of freely available datasets. The BRIRs were measured using dummy heads and Head and Torso Simulators (HATS) in a variety of reverberant rooms, each containing unique acoustical properties. A comprehensive set of rooms has been compiled containing control rooms, listening rooms, and studios, among other types of rooms. The frequency response of each measurement has been compensated to allow for accurate binaural synthesis of the acoustic environments.

### Measurements
Details of the measurements that were sourced for this dataset can be found on the [measurements page.](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Measurements)

### Frequency response compensation
The frequency responses of the BRIRs were compensated to minimise spectral distortions and to improve externalisation and localisation of sounds within the acoustic environments reconstructed by the BRIRs. This was achieved by equalising the BRIRs with a number of compensation filters that were derived from a range of measurements including BRIRs, Room Impulse Responses (RIRs) and Headphone Impulse Responses (HpIRs). A summary of the equalisation process is provided below:

* Spectral distortions introduced by imperfect transfer functions of the loudspeakers and microphones were compensated. 
* The dummy heads were equalised to a flat diffuse-field frequency response to make the BRIRs compatible with diffuse-field equalised headphones. 
* Room correction was applied to compensate for low frequency room acoustics. 
* Subwoofer RIRs from [1] were included in the BRIRs to extend the frequency range and allow for reproduction of low frequencies within the rooms.

Additionally, the transfer function from the listener's headphone to the listener's ear canal has been compensated while taking into consideration the type of headphone used for reproduction of acoustic environments. Circumaural and in-ear headphones were both considered. As circumaural headphones were expected to be used more frequently for binaural reproduction, the BRIRs were equalised for circumaural headphones. A separate filter for in-ear headphones is also provided. The filter can be used to make the BRIRs compatible with in-ear headphones. 

In addition to the equalised BRIRs, Headphone Compensation Filters (HpCFs) are also provided for a range of headphones. The filters can be used to equalise the listener’s headphones to the diffuse field target response. Refer to the [HpCF page](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/HpCFs) for more information.


### Format
The BRIRs are provided as 2 channel WAV files that are sampled at a rate of 44100Hz and a bit depth of 24 bits per sample.

### Usage
The BRIRs can be used to create virtual surround sound on headphones through BRIR convolution. This requires IR Convolution software that supports true stereo processing such as Equalizer APO. [Configurations for Equalizer APO](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Equalizer-APO-Configuration) are provided for a range of speaker configurations and for each room in the dataset. 

### Accessing the BRIRs
The following information can be used to locate the desired WAV files within the dataset. 

The file names follow the name coding below. 

`ASH_BRIR_<room_ID>_<source_position_ID>_<elevation>_<azimuth>.WAV`	

Field  | Range | Information
------------- | ------------- | -------------
Room_ID  | From R01 to R18 | Room ID sorted by date added
Source_position_ID  | From P1 to P9 | Source position ID for rooms where multiple source positions are included
Elevation | E0 | Elevation angle between source and listener in degrees. 0 corresponds to a point at the same level as the listener
Azimuth | From A-180 to A180 | Azimuth angle between the source and listener in degrees. Refer to the diagram below

The room names are listed in the table below.

Room ID  | Name | Notes
------------- | ------------- | -------------
R01  | Listening Room A
R02  | Control Room A
R03  | Listening Room B
R04  | Control Room B
R05A-B  | Listening Room C | with and without absorbers, multiple source positions
R06  | Seminar Room A | multiple source positions
R07  | Conference Room A | multiple source positions
R08  | Conference Room B
R09  | Apartment | multiple source positions
R10  | Lecture Room
R11  | Studio A | multiple source positions
R12  | Stairway
R13  | Office
R14  | Classroom
R15  | Seminar Room B
R16  | Studio B
R17  | Seminar Room C
R18  | Rehabilitation Room

Azimuth angles between the source and the listener’s head can be found using the diagram below. 

![Azimuths](https://github.com/ShanonPearce/ASH-BRIRs/blob/master/Images/Azimuths.PNG)

### References
[1] G. Vairetti, N. Kaplanis, E. De Sena, S. H. Jensen, S. Bech, M. Moonen, and T. van Waterschoot, “The subwoofer room impulse response database (SUBRIR),” KU Leuven, Tech. Rep., 2016.