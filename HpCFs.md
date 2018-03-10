## Individual headphone equalisation
The accuracy of the binaural synthesis depends, among others, on how closely the frequency response of the listener's headphones matches the diffuse-field target. Although diffuse-field calibrated headphones are common, differences in frequency responses of different headphones are considerably large due to imperfect equalisation of headphones. Listening tests have shown that spectral distortions from imperfect equalisation have the largest impact on the plausibility of binaural simulations [1][2]. Individual headphone equalisation is therefore recommended to equalise the listener’s headphones to the diffuse field target response and minimise spectral distortions.


## ASH HpCFs
A set of headphone compensation filters (HpCFs) are provided for a wide range of commonly used headphones. The filters can be used to: 
* Compensate individual headphones
* Equalise the listener’s headphones to the diffuse field target response
* Minimise spectral distortions from the listener’s headphones

### Headphones
Headphone manufacturers supported include AKG, Audeze, Audio-Technica, Beyerdynamic, HiFiMAN and Sennheiser, among others.

### Format
The HpCFs are provided as single channel WAV files that are sampled at a rate of 44100Hz and a bit depth of 24 bits per sample. The filters are minimum phase FIRs.

### Usage
The HpCFs can be used to correct the frequency response of headphones through HpCF convolution. This requires IR Convolution software such as Equalizer APO. 

An example Equalizer APO configuration is provided below.

```
Channel: all

Convolution: ..\HpCFs\ASH_HpCF_<selected_headphone>.wav
```


An Equalizer APO configuration template labelled `ASH_HpCF_Convolution_Template.txt` is also provided.

The HpCF file names follow the name coding below. 

`ASH_HpCF_<manufacturer>_<headphone>_<dataset_ID>.WAV`	

As multiple datasets were used to create the HpCFs, alternative HpCFs are included for some headphones that were measured in multiple datasets. Alternative HpCFs are indicated by a letter from A to Z in the `dataset_ID` field and averaged HpCFs are indicated by `Avg` in the `dataset_ID` field. The averaged HpCFs were calculated by averaging the log-amplitude spectra of all HpCFs for each applicable headphone. 



### Other filters
A filter for in-ear headphones is also provided. The filter labelled `ASH_HpCF_In_Ear_Compatibility` should be used with in-ear headphones to provide compatibility with the BRIRs.

### Sources of measurements
The HpCFs in this dataset above were created using headphone impulse responses and frequency response plots from multiple sources including:
* The [FABIAN head-related transfer function database](http://dx.doi.org/10.14279/depositonce-5718)
* The [Spherical Far-Field HRIR Compilation of the Neumann KU100](http://audiogroup.web.th-koeln.de/ku100hrir.html)
* Online headphone measurement databases
* Personal measurements

### References
[1] C. Moldrzyk, T. Lentz, S. Weinzierl "Perzeptive Evaluation binauraler Auralisationen“ DAGA München, In: Fortschritte der Akustik, pp. 545-546 (2005)

[2] A. Lindau and S. Weinzierl "FABIAN. Schnelle Erfassung binauraler Raumimpulsantworten in mehreren Freiheitsgraden“ DAGA Stuttgart, In: Fortschritte der Akustik, pp. 633-534 (2007) 