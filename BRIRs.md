# Background
BRIRs are measurements that capture the spectral filtering properties of the head and ears of the listener as well as any room reverberation present in the measurement. Measurements are typically made in reverberant rooms using dummy heads that are rotated above their torso to capture multiple head orientations for a number of source locations. BRIRs can be used to synthesise spatial audio over headphones. Convolution of an audio signal with a BRIR converts the audio to that which would be heard by the listener if it had been played at the source location. 

# ASH BRIRs
This dataset contains BRIRs derived from a range of freely available datasets. The BRIRs were measured using dummy heads and Head and Torso Simulators (HATS) in a wide variety of rooms each containing unique acoustical properties. So far over 16 different rooms have been included in the dataset. The frequency response of each BRIR has been compensated to remove sources of colouration and allow for accurate binaural synthesis of acoustic environments.

# Frequency response compensation
Sources of colouration present in the uncompensated BRIRs such as loudspeakers, microphones, room modes and ear canal resonances have been removed from the compensated BRIRs. This was achieved by equalising the BRIRs with compensation filters that were derived from the measurements. As a result the HATS were equalised to a flat diffuse-field frequency response making the BRIRs compatible with diffuse-field equalised headphones.

Colouration that would be introduced by the listener’s pinna while wearing headphones has also been compensated for while taking into consideration the type of headphone used. The BRIRs have been compensated for circumaural headphones and a separate compensation filter has been included for in ear headphones making the dataset compatible with both headphone types.

The frequency response compensation technique described above was used to minimise colouration, improve externalisation and improve localisation of sounds within the acoustic environments reconstructed by the BRIRs.

It is assumed the listener’s headphones are correctly diffuse-field calibrated and the effectiveness of the BRIRs will depend on how closely the headphones match the diffuse-field target frequency response. Individual headphone compensation filters have been included for some commonly used headphones. The filters can be used to equalise the listener’s headphones to the diffuse-field target.

# Audio format
The BRIRs are provided as 2 channel WAV files that are sampled at a rate of 44100Hz and a bit depth of 24 bits per sample.

# Accessing the BRIRs
Over 600 BRIRs have been included in the dataset for a variety of rooms and a range of source directions around the head on the horizontal plane. The following information can be used to locate the desired WAV files within the dataset. 

The file names follow the name coding below. 

`ASH_BRIR_room_elevation_azimuth.WAV`	

Possible options for each field are listed in the table below.

Field  | Options
------------- | -------------
Room  | R1 to R12: Room ID sorted by reverb time in ascending order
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
R6A-B  | Seminar Room A | multiple source positions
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