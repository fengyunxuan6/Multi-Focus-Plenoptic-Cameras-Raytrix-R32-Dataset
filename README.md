# Raytrix R32 Multi-Focus Plenoptic Dataset

## Overview

This dataset was acquired using a Raytrix R32 multi-focus plenoptic camera. It provides raw light-field images, camera calibration files, and LiDAR reference point clouds.

The dataset is intended to support experimental evaluation and reproducibility studies of depth estimation methods for multi-focus plenoptic cameras.

## Dataset Contents

- **Camera Calibration:** Camera calibration files and related parameters.
- **Raw Light-Field Images:** Original light-field images captured by the Raytrix R32 camera.
- **LiDAR Reference Data:** Point clouds acquired using a LiDAR system, which can be used as reference data for depth evaluation.

## Download

The complete dataset is available in the Releases section of this repository.

Download all archive parts from the corresponding release and follow the instructions below to reconstruct the dataset.

## Data Reconstruction

After downloading all archive parts, run:

```bash
cat R32_Dataset.tar.part-* > R32_Dataset.tar
sha256sum -c SHA256SUMS.txt
tar -xf R32_Dataset.tar
```

## Citation

If you use this dataset in your research, please cite the dataset and acknowledge its source.

## License

Please refer to the license specified in this repository.
