## Thresholding Process Description:

This process applies manual or automatic thresholding to every frame of the input movie and then writes the resulting mask as a binary .tif file.

### Parameter Descriptions:

#### Input Channels:

This allows you to select which channels you want to perform thresholding on. By default, all channels will be segmented. Select the channels by clicking on them in the "Available Input Channels" box and then clicking "Select->" to move them to the "Selected Channels" box. You can unselect a channel by clicking the "Delete" button.

#### Standard deviation of Gaussian filtering:

This allows you to pre-filter each image with a low-pass Gaussian filter before thresholding. If the value is set to zero, no pre-filtering is applied. Otherwise, the value specifies the standard deviation of the Gaussian kernel (in pixels).

#### Use automatic thresholding:

If this box is checked, the process automatically computes the threshold value based on the image intensity histogram using a given thresholding algorithm.

#### Select pixels less than threshold:

Normally, the mask will be applied to an image when the pixels are larger than the selected threshold pixels. If this box is checked, inverting the threshold will be applied, i.e., the mask will be applied to an image when the pixels are less than the selected threshold pixels.

### Automatic thresholding

#### Thresholding methods:

This dropdown menu allows the user to select a method from a list of popular thresholding algorithms. Algorithms currently available for selection include:
-	MinMax: This algorithm first fits a spline to the intensity histogram and then determines the position of the intensity minimum immediately after the first intensity maximum.
-	Otsu: This method uses the Matlab implementation of the Otsu algorithm.
N. Otsu. A threshold selection method from gray-level histograms. IEEE Transactions on Systems, Man, and Cybernetics, 1979. 9 (1): p. 62–66.
-	Rosin: This method implements Rosin’s unimodal thresholding algorithm.
P.L. Rosin. Unimodal thresholding. Pattern recognition, 2001. 34(11): p. 2083-2096.
-	Gradient-based: This function selects a threshold, which corresponds to a strong spatial gradient in intensities between background and foreground.

<img src="https://github.com/DanuserLab/u-probe/raw/master/img/Minmax_vs_Otsu_vs_Rosin_based_thresholding.jpg" alt="Minmax_vs_Otsu_vs_Rosin_based_thresholding" width="850">

#### Maximum threshold jump:

The thresholds are calculated for each frame individually. This check box option allows you to suppress unrealistically large changes between frames. If the maximum threshold jump is non-zero, any changes in the automatically selected threshold value greater than the value specified will be suppressed by using the most recent good threshold. That is, if the value is set to 2.0 and the threshold changes by a factor of 2.2 between two consecutive frames, the new threshold will be ignored and the previous threshold will continue to be used until the automatic threshold is less than 2.0 times different. This option is ignored if the user specifies a threshold.

#### Exclude outliners that are more than [   ] sigma away from mean:

If this box is checked, outliners more than specified (default is 3) sigma away from the mean will be excluded before performing automatic thresholding.

#### Exclude zeros:

If this box is checked, value zeros will be removed from the data before performing automatic thresholding.

#### Apply a fixed threshold from below first:

If this box is checked, before applying automatic thresholding, apply a fixed threshold to the data. Only values that are strictly greater than the fixed threshold will then be passed to the automatic thresholding method. This is useful if you already know that only certain values are valid. For example, after a processing step such as non-maximum suppression, you may only want to consider the nonzero positive pixels.

### Fixed threshold

#### Threshold value:

This allows you to select a manual value for the thresholding step.

#### Set->:

This allows you to add the threshold value to the list of thresholds. If the list contains only one value, this value is used for all channels. If several values are entered, each element specifies the value to use for a specific channel.

#### Percentile:

If this box is checked, it allows you to interpret “Threshold Value” as a percentile rather than an absolute intensity value.

#### Preview thresholded image:

If this box is checked, the result of the thresholding (after image pre-filtering if applicable) for the selected channel and the specified frame will be displayed in a separate figure.
