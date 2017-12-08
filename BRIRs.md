## Background
BRIRs are measurements that capture the spectral filtering properties of the head and ears of the listener as well as any room reverberation present in the measurement. Measurements are typically made in reverberant rooms using dummy heads that are rotated above their torso to capture multiple head orientations for a number of source locations. BRIRs can be used to synthesise spatial audio over headphones. Convolution of an audio signal with a BRIR converts the audio to that which would be heard by the listener if it had been played at the source location. 

## ASH BRIRs
This dataset contains BRIRs derived from a range of freely available datasets. The BRIRs were measured using dummy heads and Head and Torso Simulators (HATS) in a wide variety of rooms each containing unique acoustical properties. A wide range of rooms have been included in the dataset. The frequency response of each BRIR has been compensated to remove undesired spectral distortions and allow for accurate binaural synthesis of acoustic environments.

## Frequency response compensation
Spectral distortions caused by imperfect transfer functions of the loudspeakers, microphones and rooms were removed from the measurements. This was achieved by equalising the BRIRs with compensation filters that were derived from the sets of measurements. The dummy heads were equalised to a flat diffuse-field frequency response making the BRIRs compatible with diffuse-field equalised headphones. The rooms have also been corrected to compensate for low frequency room acoustics.

The transfer function from the listener's headphone to the listener's ear canal has been compensated while taking into consideration the type of headphone used for reproduction of acoustic environments. Circumaural and in ear headphones were both considered. It was assumed that circumaural headphones will be used more frequently for reproduction. Taking this into account, the BRIRs were equalised for circumaural headphones. However, a separate compensation filter has been included for in ear headphones to provide compatibility with both headphone types.

The frequency response compensation described above was used to minimise spectral distortions, improve externalisation and improve localisation of sounds within the acoustic environments reconstructed by the BRIRs.

The effectiveness of binaural synthesis will depend on how closely the frequency response of the headphones matches the diffuse-field target. Although diffuse-field calibrated headphones are common, differences in frequency responses of different headphones is considerably large. As a result, individual headphone compensation filters have been included for some commonly used headphones. The filters can be used to equalise the listener’s headphones to the diffuse-field target and compensate for differences in frequency responses.

## Audio format
The BRIRs are provided as 2 channel WAV files that are sampled at a rate of 44100Hz and a bit depth of 24 bits per sample.

## Usage
The BRIRs can be used to create virtual surround sound on headphones through BRIR convolution. This requires IR Convolution software that supports true stereo processing such as Equalizer APO. [Configurations for Equalizer APO](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Equalizer-APO-Configuration) are provided for a range of speaker configurations and for each room in the dataset. 

## Accessing the BRIRs
BRIRs have been included in the dataset for a variety of rooms and a range of source directions around the head on the horizontal plane. The following information can be used to locate the desired WAV files within the dataset. 

The file names follow the name coding below. 

`ASH_BRIR_room_elevation_azimuth.WAV`	

Possible options for each field are listed in the table below.

Field  | Options
------------- | -------------
Room  | R1 to R17: Room ID sorted by reverb time in ascending order
Elevation  | E0: Elevation angle between source and listener in degrees
Azimuth | A-180 to A180: Azimuth angle between the source and listener in degrees

The room names are listed in the table below.

Room ID  | Name | Notes
------------- | ------------- | -------------
R1  | Listening Room A
R2  | Control Room A
R3  | Listening Room B
R4  | Control Room B
R5A-B  | Listening Room C |with and without absorbers
R6A-C  | Seminar Room A | multiple source positions
R7A-C  | Conference Room A | multiple source positions
R8  | Conference Room B
R9A-C  | Apartment | multiple source positions
R10  | Seminar Room B
R11  | Studio A
R12  | Stairway
R13  | Office
R14  | Classroom
R15  | Seminar Room C
R16  | Studio B
R17  | Seminar Room D

Azimuth angles between the source and the listener’s head can be found using the diagram below.

![Azimuths](https://github.com/ShanonPearce/ASH-BRIRs/blob/master/Images/Azimuths.PNG)