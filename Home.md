# _ndtractography_ pseudocode

1. Download 3d volume from BOSS or read 3d tif image from disk
2. Binarization: 
* Use *Gaussian Mixture Model (GMM)* clustering algorithm with k=4 for finding the best threshold for binarizing tracts
* Only keep the voxels whose intensity most likely belongs to the Gaussian cluster with the highest mean value
3. Binary opening (erosion followed by dilation)
4. Skeletonize
5. Find Connected Components
6. Quantify & save

## Flow diagram

![](https://github.com/neurodata-cobalt/ndtractography/blob/master/doc/ndtractography_pipeline.PNG)