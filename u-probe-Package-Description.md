# u-probe Package Description:

This package is for processing raw data from fluorescent biosensors into "ratio maps" or "ratio images", which are images that show where and when the protein of interest is active. 

These ratio images rely on the comparison of two images: an activity image, whose intensity is proportional to the activation of the protein of interest, and a localization channel, whose intensity is independent of activity but which gives the location of the protein. This allows variation in the concentration of the protein and the thickness of the cell to be separated from the protein’s activation. This is accomplished by dividing the activation image by the localization image. 

Before the images can be divided, we need to be sure that the only difference between the two images is the activation of the protein. This requires that both images undergo several corrections prior to the ratioing, and a photobleach correction after the ratioing. For more information on these steps, click the help icon next to each step.

📺 Tutorial video: [How to Run u-probe (YouTube)](https://youtu.be/O9bch5v-ml8?si=sms1eE1TX0bbVMcy)

**IMPORTANT NOTE:**

If multiple movies are processed, it is important that their channels be in THE SAME ORDER. That is, if movie one has Channel 1 = CFP, channel 2 = FRET, then movie two must also have Channel 1 = CFP, channel 2 = FRET, NOT the other way around.

Before running FRET, control experiments are required to determine bleedthrough coefficients, which will be applied in [Step 9 Bleedthrough Correction Process](https://github.com/DanuserLab/u-probe/wiki/Bleedthrough-Correction-Process-Description). For certain imaging systems, [Step 8 Transformation](https://github.com/DanuserLab/u-probe/wiki/Transformation-Process-Description) may also be necessary to correct spatial misalignment between image channels. A control experiment should be conducted before using the Alignment/Registration Transform Creation tool in the software.