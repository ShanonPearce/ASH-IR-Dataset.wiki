Binaural room impulse responses (BRIRs) are measurements that capture the spectral filtering properties of the head and ears, as well as the loudspeakers and any room reverberation present. Measurements are typically made in reverberant rooms using dummy heads that are rotated above their torso to capture multiple head orientations for a number of source locations within the room, as shown in the figure below. 

![Listening Room, University of Salford](https://github.com/ShanonPearce/ASH-IR-Dataset/blob/master/Images/Rooms/Listening_Room_University_of_Salford.jpg)

Figure 1: BRIR measurements taken at the University of Salford’s ITU-R BS.1116-1 compliant listening room [1]

One key application of BRIRs is the synthesis of spatial audio over headphones: convolution of an audio signal with a BRIR converts the audio to that which would be heard by the listener if it had been played at the source location. This process can be repeated for all channels in the audio signal and their respective source locations in the room to create spatial surround sound on headphones.

### Audio Spatialisation for Headphones - BRIRs

This dataset includes a set of BRIRs that were derived from a range of publicly available [datasets](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Datasets). The BRIRs were measured using dummy heads and Head and Torso Simulators (HATS) in a variety of reverberant rooms, each containing unique acoustical properties. A comprehensive set of [rooms](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Room-Information) has been compiled including control rooms, listening rooms, and studios, among other types of rooms. For each room, a set of BRIRs are provided for a range of source directions around the head on the horizontal plane. Additionally, equalisation has been applied to the BRIRs in an effort to improve the plausibility of the binaural simulations on headphones, as described below.



### Frequency Response Compensation
One of the main features of this dataset is that the BRIRs have been equalised with compensation filters to compensate for undesired spectral colouration in the binaural signal transmission chain and to improve the externalisation and localisation of sounds within the acoustic environments reconstructed by the BRIRs. The main sources of colouration in the binaural signal chain include the loudspeakers, microphones, dummy heads, and low frequency room acoustics during binaural measurement; and the listener's headphones and ears during binaural reproduction. Each of these sources of colouration were taken into consideration during equalisation, as described in the steps below. 

Firstly, spectral colouration introduced by the loudspeakers, microphones, and dummy heads during binaural measurement was compensated. The dummy heads were equalised to a flat diffuse-field frequency response to provide compatibility with diffuse-field equalised headphones. 

Secondly, spectral colouration introduced by the pinna during binaural reproduction on headphones was compensated. The types of headphones used for binaural reproduction were taken into consideration to ensure compatibility with different headphone types. Circumaural (over-ear), Supra-aural (on-ear), and in-ear headphones were all considered. As circumaural headphones were expected to be used more frequently for binaural reproduction, the BRIRs were equalised for circumaural headphones. Separate filters are required to provide compatibility with in-ear and on-ear headphones due to differences in pinna interaction. Filters for compatibility with in-ear and on-ear headphones can be found in the `Compatibility_Filters` folder.

Thirdly, room correction was applied to compensate for poor room acoustics. The rooms were equalised to a smooth room target curve resulting in a downward slope of approximately 11dB from 20Hz-20kHz. In some rooms containing excessive reverberation, reverberation times have also been reduced through windowing and filtering methods in an effort to improve the acoustics of the rooms. Frequencies containing strong group delays have also been compensated through equalisation. 

Finally, as the frequency ranges of the source BRIRs were limited by the loudspeakers used during measurement, subwoofer room impulse responses (RIRs) from the SUBRIR database [2] were combined with sets of BRIRs to create generalised low frequency BRIRs which were integrated back into the BRIRs to extend the frequency ranges and allow for high quality reproduction of low frequencies within the rooms. 

A brief summary of the frequency response compensation process is provided below:

1.  Spectral colouration introduced by the loudspeakers and microphones was compensated.
2.  The dummy heads were equalised to a flat diffuse-field frequency response to provide compatibility with diffuse-field equalised headphones. 
3.  Spectral colouration introduced by the pinna during binaural reproduction on headphones was compensated.
4.  Room correction was applied to compensate for low frequency room acoustics. 
5.  Reverberation times have been reduced in some rooms containing excessive reverberation.
6.  Low frequency BRIRs were integrated into the frequency-limited BRIRs to extend the frequency ranges and allow for high quality reproduction of low frequencies within the rooms.






In addition to the compensated BRIRs, Headphone Compensation Filters (HpCFs) are provided for a wide range of headphones. The filters can be used to equalise the listener’s headphones to the diffuse-field target response. Refer to the [HpCF page](https://github.com/ShanonPearce/ASH-IR-Dataset/wiki/Headphone-Compensation-Filters) for more information.

### References
[1] F. Melchior, D. Marston, C. Pike, D. Satongar and Y. Lam, “The Salford BBC Spatially-sampled Binaural Room Impulse Response dataset“. University of Salford, 26 Feb 2014.

[2] G. Vairetti, N. Kaplanis, E. De Sena, S. H. Jensen, S. Bech, M. Moonen, and T. van Waterschoot, “The subwoofer room impulse response database (SUBRIR),” KU Leuven, Tech. Rep., 2016.