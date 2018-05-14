# _ndtractography_ pseudocode

1. Read raw TIF image
2. Binarization: 
* Take (intensity, counts) of the TIF image and provide it to *Gaussian Mixture Model (GMM)* clustering algorithm with k=4
* Only keep the voxels whose intensity most likely belongs to the Gaussian cluster with the highest mean value
3. Binary opening (erosion followed by dilation)
4. Skeletonize
5. Find Connected Components
6. Quantify & save

## Flow diagram

![](https://github.com/neurodata-cobalt/ndtractography/blob/master/doc/ndtractography_pipeline.PNG)