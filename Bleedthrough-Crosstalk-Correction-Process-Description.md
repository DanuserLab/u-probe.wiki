## Bleedthrough/Crosstalk Correction Process Description:

"Bleedthrough" occurs when the fluorophore from one channel contributes to the intensity in another channel, due to spectral overlap or imperfect filtering. With single-chain (intramolecular) biosensors, the localization of the fluorophores in each channel is always identical. Therefore, the bleedthrough contribution is automatically canceled out during the ratioing step. However, with dual-chain (intermolecular) biosensors, the localization is almost always at least slightly different for the two fluorophores, which means that bleedthrough must be corrected. This is achieved by determining the bleedthrough coefficients in a separate experiment where each half of the sensor is imaged independently. These coefficients are then used to correct the actual fluorophore images. The coefficients can be calculated from these bleedthrough experiments using the Bleedthrough coefficient calculation tool in the “Tools” menu on the “Control Panel – Biosensors” (see [the user's manual](https://github.com/DanuserLab/Biosensor/wiki/Bleedthrough-Coefficient-Calculation-Description) for more details).

<img src="https://github.com/DanuserLab/Biosensor/raw/master/img/CFP_YFP_emissionSepctra.jpg" alt="CFP_YFP_overlapping_emissionSepctra" style="width: 20%; height: auto;">
<img src="https://github.com/DanuserLab/Biosensor/raw/master/img/CFP_YFP_excitationSepctra.jpg" alt="CFP_YFP_overlapping_excitationSepctra" style="width: 20%; height: auto;">

Figure 1. Top: due to overlapping emission spectra, CFP fluorophore emission is collected by the YFP filter set (bleedthrough). Bottom: due to overlapping excitation spectra, YFP fluorophore is partially excited by the CFP excitation (crosstalk).

### Parameter Descriptions:

#### Input Channel:

This allows you to select the channel for bleedthrough correction. This should be the activity channel (usually FRET), which will be the numerator in the ratio.

#### Coefficients:

This table allows you to input the correction coefficients determined previously. The first column specifies the coefficients to use for bleedthrough correction, and the second column specifies the coefficients to apply for crosstalk correction. You can specify a coefficient for each valid channel e.g., for CFP/YFP FRET, you would use CFP for bleedthrough correction and YFP for crosstalk correction. Note that the same channel cannot be used for both bleedthrough and crosstalk correction.
