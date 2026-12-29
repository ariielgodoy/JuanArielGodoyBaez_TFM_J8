# 1. Datasheet HDL (LiDAR)
Range: 100m
Accuracy: +-2cm

Vertical FOV: 10.67º to -30.67º
Vertical angular resolution: 1.33º

Horizontal FOV: 360º
Horizontal angular resolution: 0.1º - 0.4º

Rotation rate: 5Hz - 20Hz

Point cloud: 695000 points per second


# 2. NEGS-UGV Dataset - UMA
- There is no public dataset with tagged data in varied natural settings, so they are force to build it themselves.

- The dataset is public and make sure to cite it in the memory.

- The different modeled scenarios are shown.

- There are topics which can be used, but they could be different in the J8 robot due to the use of the husky robot.

# 3. Supervised Learning of Natural-Terrain Traversability with Synthetic 3D Laser Scans
- This is a paper to obtain the traversability of a terrain with 3D scanners with the robot Andabata.
- A NN is trained to detect the ground instead of programming fixed metrics.
- Vector support machine is used to detect rural roads with stereo vision.
- There is no repo to tag point by point 3D data in this scenario, so it is used "learning from demonstration with 3D point clouds" to train a Positive Naive Bayes classifier, a gaussian process or a support vector machine.
- Gazebo to generate synthetic data.

---
- In the paper is used synthetic data with gazebo; it is evaluated the performance of some models to complete the goal and they are tested with real data.
- The points of 3 scans are used to differentiate in 2 labels: Traversable path (ground, pavement and low grass) and non-traversable.
- The non-traversable includes points with slope of more then 20º.

## Feature extraction
- The spatial features are extracted from a group of points included in a radius of 0.3 m from its neighbours.
- Cartesian points with less than 5 neighbours are discarded.

## Combination of features used
1. Minimum height coordinate among all the neighbours.
2. The vertical orientation, which is obtained from an eigenvector of the lowest eigenvalue of the principal components analysis.
3. Scatterness, which is related with the value of the smallest eigenvalue from PCA.

Eigenvectors are used to know the direction of the "length, width and height", the 3 principal directions of the reduced point cloud.
Eigenvalues are used to know how long are those principal directions of the reduced point cloud.

## Supervised learning techniques
- Decision trees
- Gaussian Naive Bayes
- KNN
- Linear support vector machine
- Bagged Decision trees
- Random forest
- Gradient boosted trees



# 4. Reinforcement and Curriculum Learning for Off-Road Navigation of an UGV with a 3D LiDAR.

